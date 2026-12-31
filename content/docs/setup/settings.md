+++
title = 'Settings and commands'
weight = 60
description = "The settings in app.env and the commands of the siphon program."
+++

`deploy/app.env` holds the settings; `deploy/app.env.example` explains them. After a change:

```sh
cd deploy && docker compose up -d
```

Most installations need to change nothing. These are the settings:

| Setting | |
|---|---|
| `ALLOWED_HOSTS` | The names under which people and agents reach SIPHON, separated by commas |
| `PUBLIC_URL` | The address of SIPHON, with the port unless it is 443. Agents and links in emails to accounts use it |
| `SECURE_SSL_REDIRECT` | `true` behind a reverse proxy with HTTPS: cookies go over HTTPS only |
| `USE_X_FORWARDED_FOR` | `true` behind a reverse proxy: the limits for wrong and forgotten passwords count the address that the proxy reports. Without it, everybody counts as one, and one person can use them up for all |
| `LOCAL_TLS` | `true`: SIPHON answers HTTPS itself, see [Local certificates](/docs/setup/https/#local-certificates) |
| `DATABASE_URL` | Where PostgreSQL is |
| `BACKUP_KEEP` | How many [backups](/docs/setup/backups/) are kept, 30 if nothing is set |
| `UPDATE_CHECK` | `false`: SIPHON does not ask GitHub for [new versions](/docs/setup/updates/#when-a-new-version-is-out) |
| `UPDATE_CHECK_URL` | Where it reads the newest version, if you update from a copy of the source of your own: the address of the `Cargo.toml` there |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `DEFAULT_FROM_EMAIL` | The mail server for resetting passwords of accounts. Campaigns have [senders of their own](/docs/campaigns/senders/) |
| `MICROSOFT_LOGIN_URL`, `MICROSOFT_MAIL_HOST` | Only for [mailboxes](/docs/campaigns/reported-emails/) in the national clouds of Microsoft |
| `SECRET_KEY`, `ENCRYPTION_KEYS`, `DEFAULT_ENCRYPTION_KEY_ID`, `BACKUP_KEY` | Secrets. The installation makes them. Without them nobody can read the data or a backup |

Other settings, such as sign-in with single sign-on, are in the web interface under **Settings**.

## Commands

Run them as `docker compose exec siphon siphon <command>` in the folder `deploy`.

| Command | |
|---|---|
| `check` | Checks database, settings and audit log, and shows when the newest backup was made |
| `backup` | Makes a backup now |
| `restore` | Replaces all data by a backup, see [Backups](/docs/setup/backups/) |
| `user create --username NAME [--superuser]` | Creates an account |
| `user set-password --username NAME` | Sets a new password |
| `keygen` | Prints new secrets for `app.env` |
| `local-ca` | Prints the certificate of SIPHON's own authority |
