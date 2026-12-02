# Paperless-ngx v2 → v3 migration (Proxmox LXC)

Step-by-step guide to migrating a Paperless-ngx **v2.20.15** instance, installed in a Proxmox LXC with the old tteck helper script, to a fresh **v3.5.1** LXC created with the current [community-scripts](https://github.com/community-scripts/ProxmoxVE) script.

Use this guide if the in-place `update` fails with:

```text
[ERROR] in line 95: exit code 0: while executing command /usr/bin/python3 manage.py migrate &> /dev/null
```

**Read the guide:** [satienza.github.io/paperless-ngx-migration-v2-to-v3](https://satienza.github.io/paperless-ngx-migration-v2-to-v3/) (source: [`index.md`](index.md))

## What it covers

- Why the guide copies the PostgreSQL database and the media files and then runs `manage.py migrate`, instead of using `document_exporter`/`document_importer`.
- Every command, why it is needed and how to check it worked: backups, dump and restore from PostgreSQL 15 to 18, media copy, config changes, schema migration, index rebuild.
- The problems hit along the way and how they were fixed.
- How to roll back and what to clean up afterwards.

All IPs, hostnames and domains in the guide are examples.
