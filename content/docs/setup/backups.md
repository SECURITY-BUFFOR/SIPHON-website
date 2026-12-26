+++
title = 'Backups and moving'
weight = 80
description = "What to keep, how to make backups, and how to restore SIPHON on a new server."
+++

A backup contains everything: the database and all uploaded files, also the passwords people entered
during campaigns. SIPHON never deletes evidence by itself, and neither do its backups leave any out.

## What you need to keep

| What | Where | Why |
|---|---|---|
| `deploy/app.env` | in a safe place, **not** with the backups | Its `ENCRYPTION_KEYS` and `BACKUP_KEY` open the backups. Without them nobody can, including you. |
| `deploy/backups/` | on another machine | A disk that breaks takes the backups on it along. |
| `deploy/proxy/certs/`, `authority/` and `.env` there | in a safe place, if you use the [HTTPS proxy](/docs/setup/https/#the-proxy-that-comes-with-siphon) | [Agents](/docs/agents/updates/#when-siphon-gets-another-certificate) may know SIPHON by the key in `certs`. |

The keys are never part of a backup. Someone who has only the backups can read nothing.

## Making backups

SIPHON writes one every night to `deploy/backups/` and keeps the newest 30 (`BACKUP_KEEP` in
`app.env`). Administrators get a notification when there was none for two days.

One more, now:

```sh
cd deploy
docker compose exec siphon siphon backup
```

Files that end with `.siphonbak` are complete. The folder belongs to user 1000, the user in the
container, so copying may need `sudo`. To write a backup somewhere else directly:

```sh
docker compose exec -T siphon siphon backup --output - > /mnt/safe/siphon.siphonbak
```

An administrator can also download one: `POST /api/v1/utils/backup` with the `BACKUP_KEY`.

## While a campaign runs

SIPHON makes one more backup when a [campaign](/docs/campaigns/campaigns/) starts. It knows whose links the emails contain.
Results that arrive later are only in the next backup: agents delete what SIPHON has. If the server is lost before
that, these results are lost too. So make more backups while people are answering, on another disk or machine. For
example every hour, in the crontab of an account that may use Docker:

```sh
0 * * * * cd /path/to/siphon/deploy && docker compose exec -T siphon siphon backup --output - > /mnt/safe/new.part && mv /mnt/safe/new.part /mnt/safe/siphon-$(date +\%H).siphonbak
```

This keeps the last 24, and a backup that fails replaces none of them. Do not write them to `deploy/backups/`:
SIPHON keeps the newest 30 there and would remove those of the last weeks.

## Restoring on a new server

This **replaces everything** in the installation where you do it.

1. Install SIPHON on the new server as usual ([Installing](/docs/setup/installation/)). Use the same version as the
   old server or a newer one. The account you create now disappears in step 4. If you have copies from
   `deploy/proxy`, put them there before you run the script: then the proxy keeps its certificate and its key.
2. In the new `deploy/app.env`, replace these three lines by those of the old `app.env`:
   `ENCRYPTION_KEYS`, `DEFAULT_ENCRYPTION_KEY_ID`, `BACKUP_KEY`.
3. Stop the server:

   ```sh
   cd deploy
   docker compose stop siphon
   ```

4. Restore, and start again:

   ```sh
   docker compose run --rm -T siphon restore --input - --yes < /path/to/the/backup.siphonbak
   docker compose up -d
   docker compose exec siphon siphon check
   ```

Everybody has to sign in again, with the accounts and passwords of the old server.

SIPHON checks the whole file, the keys and the version before it changes anything. When it refuses,
the data that was there is untouched, and the message says what to do.

**A backup from an older version** can only be restored in a new installation that has no companies
yet. It is brought up to date on the way. **A backup from a newer version** needs that version.

### What happens to campaigns

- **Agents** connect to the new server by themselves if it has the same address as the old one, and a certificate
  with the same key or from a public authority. With [local certificates](/docs/setup/https/#local-certificates) the key is
  in the backup. Behind a proxy it is with the proxy, so keep a copy of it. If the key is lost, the agents need
  [one command](/docs/agents/updates/#when-siphon-gets-another-certificate). Until then they go on serving the pages, and keep
  what people type.
- **Results** that no server had yet arrive now. What an agent delivered after the backup was made is lost, because
  agents delete results that SIPHON has.
- **Links** in emails that people have already still work, and belong to the same people.
- **Emails** wait: every campaign that was running is paused. SIPHON does not know which emails went out after the
  backup was made, so some people could get one twice. Press **Continue** when that is all right.
- **Verdicts** and closed reviews are as in the backup. When a password arrives that a closed review does not
  have, the review opens again.

[Results](/docs/results/results/#not-everything-can-be-counted) says when something does not fit together after a restore.

## When stored files are missing

Files such as signed authorizations are kept outside the database, in the Docker volume `app-data`.
When one of them is gone, for example after a disk error, administrators get a notification with
every new backup, the backup page shows it, and `siphon check` lists the missing files. New backups
cannot contain them, so **SIPHON removes no old backup until this is solved**. Watch the free space.

1. Restore a backup from before the loss into a second installation on another machine (see above).
2. There, for each file that `siphon check` listed, for example `4f/4f0c…`:

   ```sh
   docker compose exec -T siphon cat /data/4f/4f0c… > file
   ```

3. Copy it to the first server and put it back:

   ```sh
   docker compose exec -T siphon sh -c 'mkdir -p /data/4f && cat > /data/4f/4f0c…' < file
   docker compose exec siphon siphon check
   ```

The files stay encrypted on the way. The second installation is not needed afterwards.

## Undoing something on the same server

A backup replaces everything, not single engagements. To look something up, or to get one thing back,
restore the backup into a second installation on another machine and copy it by hand.
