
# Migrating Paperless-ngx v2 to v3 between Proxmox LXCs

This is a record of moving a Paperless-ngx **v2.20.15** instance, installed years ago with the original tteck Proxmox helper script, to a fresh **v3.5.1** LXC created with the current [community-scripts](https://github.com/community-scripts/ProxmoxVE) script. Every command that was run is listed, together with the reason for running it and how the result was checked.

All hostnames, IP addresses, domains and container IDs in this document are examples.

## Why not upgrade in place?

The `update` command inside the old container fails when it reaches the database migration step:

```text
[ERROR] in line 95: exit code 0: while executing command /usr/bin/python3 manage.py migrate &> /dev/null
```

When that happens the installation is left broken. The old container is also a poor base for v3. It runs Debian 12 with Python 3.11, installs packages globally with pip, and runs gunicorn. The current script instead builds Debian 13 with Python 3.13, uses `uv` and runs granian.

The way out was to create a clean v3 container with the current script and move the data into it.

One hard requirement comes from the official [v3 migration guide](https://docs.paperless-ngx.com/migration-v3/): **v3 can only be upgraded from v2.20.15**, because the v3 database migrations are squashed. The old instance was already on 2.20.15, so its database could be upgraded directly.

## Environment

|                   | Old (`paperless-old`, 10.0.0.10, CT 101) | New (`paperless-new`, 10.0.0.20, CT 102) |
|-------------------|------------------------------------------|------------------------------------------|
| Paperless-ngx     | 2.20.15                                  | 3.5.1 (fresh install)                    |
| OS                | Debian 12 (bookworm)                     | Debian 13 (trixie)                       |
| Python            | 3.11, system pip                         | 3.13, `uv` virtualenv                    |
| PostgreSQL        | 15                                       | 18                                       |
| Web server        | gunicorn                                 | granian                                  |
| Config file       | `/opt/paperless/paperless.conf`          | `/opt/paperless/paperless.conf`          |
| Media             | `/opt/paperless/media`                   | `/opt/paperless_data/media`              |
| Data (index etc.) | `/opt/paperless/data`                    | `/opt/paperless_data/data`               |
| Consume           | `/opt/paperless/consume`                 | `/opt/paperless_data/consume`            |

Both containers run the same four systemd units: `paperless-webserver`, `paperless-scheduler`, `paperless-task-queue` and `paperless-consumer`. Both also run Redis and a local PostgreSQL database called `paperlessdb`, owned by the role `paperless`.

Every command below runs from a workstation that has key-based root SSH to both containers. The containers do not need to reach each other.

## Approach: database dump + media copy + `migrate`

Two approaches were considered.

1. **`document_exporter` on v2, then `document_importer` on v3.** This is the officially documented way to move data between instances. However, the importer warns about a *version mismatch* when it loads an export from 2.20.15 into 3.5.1. It also depends on serialized v2 model data fitting the v3 schema. That makes it fragile across a major version.
2. **Restore the v2 PostgreSQL database into v3, copy the media files, then run `manage.py migrate`.** This is the same thing an in-place upgrade does, but it runs inside a clean v3 environment.

**Option 2 was chosen.** It keeps everything that lives in the database: users, passwords, MFA, API tokens, saved views, notes, workflows, permissions and the audit log. It also stays on the supported upgrade path from 2.20.15.

The exporter was still run once, as an extra backup.

---

## Step 0 – Safety net

Create an export as a backup that does not depend on PostgreSQL:

```bash
ssh paperless-old 'cd /opt/paperless/src && python3 manage.py document_exporter /root/export-v2 --zip'
```

**Why:** it gives a self-contained zip with every document and its metadata. That zip could be re-imported later if both containers were lost.

**Note:** the exporter skips documents that are in the trash. In this case 840 of 842 documents were exported. The database dump in step 2 includes the trashed documents.

Take Proxmox snapshots of both containers on the Proxmox host:

```bash
pct snapshot 101 pre_migration_v3
```

```bash
pct snapshot 102 pre_migration_v3
```

**Why:** the snapshots let you undo any step instantly.

Snapshots live on the same storage as the container, so they don't protect against losing that storage. For a copy that does, also back up both containers with `vzdump`. The target can be local storage on the Proxmox host or a Proxmox Backup Server (PBS):

```bash
vzdump 101 102 --mode snapshot --storage local
```

```bash
vzdump 101 102 --mode snapshot --storage pbs
```

Replace `local` or `pbs` with the name of your backup storage, as listed by `pvesm status`. You can also run this from the web UI: select the container, then Backup → Backup now. If something goes wrong, a backup can be restored with `pct restore` or from the UI.

## Step 1 – Freeze the old instance

```bash
ssh paperless-old 'systemctl stop paperless-consumer paperless-task-queue paperless-scheduler paperless-webserver'
```

**Why:** the database and the media folder must not change between the dump and the copy. PostgreSQL and Redis keep running so the database can still be dumped.

**Check:** `systemctl is-active` reports `inactive` for all four units.

## Step 2 – Dump the v2 database and copy it to the new container

```bash
ssh paperless-old 'cd /tmp && su postgres -c "pg_dump -Fc -d paperlessdb" > /root/paperlessdb.dump'
```

```bash
scp -3 paperless-old:/root/paperlessdb.dump paperless-new:/root/
```

**Why:**
- `-Fc` writes PostgreSQL's custom format. It is compressed and `pg_restore` can read it. The `pg_restore` from PostgreSQL 18 reads dumps made by PostgreSQL 15 without problems.
- `scp -3` routes the copy through the workstation. That way the two containers never need SSH keys for each other.
- `cd /tmp` avoids the harmless `could not change directory to "/root"` warning that appears when switching to the `postgres` user.

**Check:** `sha256sum /root/paperlessdb.dump` gives the same hash on both containers.

## Step 3 – Replace the empty v3 database with the v2 dump

Stop the new instance:

```bash
ssh paperless-new 'systemctl stop paperless-consumer paperless-task-queue paperless-scheduler paperless-webserver'
```

Recreate the database and restore the dump into it:

```bash
ssh paperless-new 'install -o postgres -m 600 /root/paperlessdb.dump /tmp/paperlessdb.dump && cd /tmp && su postgres -c "dropdb paperlessdb && createdb -O paperless paperlessdb && pg_restore --no-owner --role=paperless -d paperlessdb /tmp/paperlessdb.dump"; rm -f /tmp/paperlessdb.dump'
```

**Why:**
- The fresh install already ran its own migrations and created its own admin user. Restoring on top of it would conflict, so the database is dropped and recreated empty, owned by `paperless`.
- `--no-owner --role=paperless` makes every restored object belong to the `paperless` role, whatever the ownership was in the source.
- **Gotcha:** the first attempt ran `pg_restore` directly against `/root/paperlessdb.dump` and failed with `Permission denied`. `pg_restore` runs as the `postgres` user, which cannot read files under `/root`. Copying the dump to `/tmp` with `postgres` as its owner (the `install` command) fixes that.

**Check:**

```sql
select count(*) from documents_document;     -- 842, same as v2
select username from auth_user;              -- the same users as on v2
select tableowner, count(*) from pg_tables
 where schemaname = 'public' group by 1;     -- paperless | 72
```

## Step 4 – Copy the media files

```bash
ssh -o ServerAliveInterval=10 -o ServerAliveCountMax=6 paperless-old 'tar -C /opt/paperless/media -cf - .' \
  | ssh -o ServerAliveInterval=10 -o ServerAliveCountMax=6 paperless-new 'tar -C /opt/paperless_data/media -xf -'
```

**Why:**
- The media folder holds the originals, the PDF/A archive files and the thumbnails, about 1.5 GB in this case. Streaming it through a `tar` pipe copies it without needing temporary space on either side and without SSH between the containers. `tar` keeps the directory structure as it is.
- Only `media` is copied. `data/` holds the old Whoosh search index, which is incompatible with v3 (v3 uses Tantivy), and the old classifier model. Both are rebuilt in step 7. The consume folder was empty.

**Gotcha:** the first attempt, without the keepalive options, broke at about 625 MB with `Connection reset by peer`. The second attempt, with `ServerAliveInterval`, finished. `rsync` would have been the resumable alternative. It was not used because it was not installed on the new container and the workstation's agent offered too many keys for an agent-forwarded hop.

**Check:** compare an MD5 checksum of every file on both sides. Sort the lists on the workstation with `LC_ALL=C`, because the two containers use different locales and would otherwise sort file names differently:

```bash
diff \
  <(ssh paperless-old 'cd /opt/paperless/media      && find . -type f -exec md5sum {} +' | LC_ALL=C sort) \
  <(ssh paperless-new 'cd /opt/paperless_data/media && find . -type f -exec md5sum {} +' | LC_ALL=C sort) \
  && echo IDENTICAL
```

## Step 5 – Adjust the v3 configuration

```bash
ssh paperless-new 'cp -p /opt/paperless/paperless.conf /opt/paperless/paperless.conf.bak'
```

The installer's own values for paths, database settings, `PAPERLESS_DBENGINE=postgresql` and `PAPERLESS_SECRET_KEY` were kept. Only these settings were brought over from v2:

```ini
PAPERLESS_URL=https://paperless.example.com
PAPERLESS_OCR_USER_ARGS={"invalidate_digital_signatures": true, "continue_on_soft_render_error": true}
PAPERLESS_OCR_LANGUAGES=spa eng
```

Install the Spanish OCR language, because the new container only had English:

```bash
ssh paperless-new 'apt-get update && apt-get install -y tesseract-ocr-spa && tesseract --list-langs'
```

**Why:**
- **`PAPERLESS_URL` is enough on its own.** Paperless derives `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` and `CORS_ALLOWED_HOSTS` from it. The old config set those three separately and got them wrong (an `httops://` typo and leftover example values), so they were not copied.
- **`PAPERLESS_DBENGINE` is now required for PostgreSQL** in v3. In v2 the engine was inferred from `PAPERLESS_DBHOST`. The new installer already sets it.
- **The OCR language** actually used comes from the application configuration stored in the database (Admin → Configuration), which came over from v2. It only works if the Tesseract language pack is installed on the system.
- **Secret key:** v3 requires `PAPERLESS_SECRET_KEY`. Keeping the new key from the installer is fine; the only consequence is that existing sessions become invalid and users have to log in again. To keep existing sessions, copy the old key instead.
- **Behaviour changes in v3, left at their v3 defaults:**
  - Duplicates are no longer rejected; they are flagged in the UI. Set `PAPERLESS_CONSUMER_DELETE_DUPLICATES=true` to get the v2 behaviour back.
  - The archive file is created only when needed. Set `PAPERLESS_ARCHIVE_FILE_GENERATION=always` to always create a PDF/A as v2 did.

## Step 6 – Migrate the database schema to v3

```bash
ssh paperless-new 'cd /opt/paperless/src && uv run --no-sync -- python manage.py migrate'
```

**Why:** this is the actual upgrade. It runs the squashed v3 migrations on top of the 2.20.15 schema, and the v3 data migrations with them. One of these recomputes SHA-256 checksums for every document from the files copied in step 4. That is why the media copy has to happen *before* `migrate`. Another one converts the stored OCR and archive settings to the new options.

`uv run --no-sync` runs the command inside the project's virtualenv without touching the installed dependencies. The service units use the same invocation.

**Check:** `manage.py showmigrations` lists no unapplied (`[ ]`) migrations.

## Step 7 – Start, rebuild the index, retrain, verify

```bash
ssh paperless-new 'systemctl start paperless-webserver paperless-scheduler paperless-task-queue paperless-consumer'
```

```bash
ssh paperless-new 'mkdir -p /opt/paperless_data/data/index && cd /opt/paperless/src && uv run --no-sync -- python manage.py document_index reindex'
```

```bash
ssh paperless-new 'cd /opt/paperless/src && uv run --no-sync -- python manage.py document_create_classifier'
```

```bash
ssh paperless-new 'cd /opt/paperless/src && uv run --no-sync -- python manage.py document_sanity_checker'
```

```bash
ssh paperless-new 'systemctl restart paperless-webserver paperless-scheduler paperless-task-queue paperless-consumer'
```

**Why:**
- **`reindex`** builds the new Tantivy full-text index. **Gotcha:** it failed the first time with `FileNotFoundError: .../data/index`, because the folder did not exist on the fresh install. Creating it with `mkdir -p` fixed that, and the reindex covered all 840 documents that are not in the trash.
- **`document_create_classifier`** retrains the auto-matching model (tags, correspondents, document types, storage paths) right away instead of waiting for the scheduled task.
- **`document_sanity_checker`** checks that every document's files exist and match their checksums. It reported *No issues detected*.
- **The restart** makes sure the services open the newly built index.

**Note:** requesting `http://10.0.0.20:8000` by IP returns **400 Bad Request**. This is expected: `ALLOWED_HOSTS` is derived from `PAPERLESS_URL`, so Paperless only answers to the real domain. Test it through the reverse proxy.

## Step 8 – Switch traffic

Point the reverse proxy for `paperless.example.com` at `10.0.0.20:8000` instead of `10.0.0.10:8000`. Then check:
- you can log in with your existing v2 credentials;
- documents open, including the original, the archive version and the thumbnail;
- full-text search works;
- tags, correspondents and saved views are there;
- a file dropped into the consume folder gets consumed.

Finally, shut down the old container and disable its start on boot in Proxmox, so two instances never run side by side.

---

## Gotchas summary

| Symptom | Cause | Fix |
|---------|-------|-----|
| `update` on the old LXC fails at `manage.py migrate` | Old tteck-era environment | Fresh v3 LXC, then move the data |
| `pg_restore: could not open input file ... Permission denied` | The `postgres` user cannot read `/root` | Copy the dump to `/tmp` with `postgres` as owner |
| Media stream dies with `Connection reset by peer` | The SSH session drops on a long transfer | `-o ServerAliveInterval=10` (or use rsync) |
| Checksum diff shows every file as different | The two containers sort with different locales | Sort both lists with `LC_ALL=C` |
| `document_index reindex` → `FileNotFoundError .../data/index` | The index folder is missing on a fresh install | `mkdir -p /opt/paperless_data/data/index` |
| HTTP 400 when opening by IP | `ALLOWED_HOSTS` comes from `PAPERLESS_URL` | Access through the configured domain |
| OCR only has `eng` | The new LXC ships without other language packs | `apt-get install tesseract-ocr-<lang>` |

## Rollback

Nothing on the old container was modified, apart from stopping its services. To roll back, point the proxy back to the old container and start its four services again, or restore the Proxmox snapshots.

## Cleanup (once the new instance is trusted)

```bash
ssh paperless-old 'rm -rf /root/export-v2 /root/paperlessdb.dump'
```

```bash
ssh paperless-new 'rm -f /root/paperlessdb.dump /opt/paperless/paperless.conf.bak'
```

Then delete the `pre_migration_v3` snapshots and, eventually, the old container.
