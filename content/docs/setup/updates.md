+++
title = 'Updates'
weight = 70
description = "Update SIPHON to a new version."
+++

One script does the whole update. Run it on the server, in the folder of SIPHON:

```sh
deploy/update.sh                                                 # installed from source
deploy/update.sh --image ghcr.io/security-buffor/siphon:0.12.0    # installed from an image
```

The script makes a backup first and checks SIPHON afterwards. From source, it gets the new version with `git pull`; when
the branch has no remote, it builds the source as it is in the folder. An installation from an image needs the name of the new
one, as above: without it, the script fetches the same version again. It also brings the files in `deploy` of that version; for
an unpacked archive it prints the command that gets them.

Every run also gets the newest packages of the system in the image, such as OpenSSL, and the newest PostgreSQL 16 and proxy. So it
is worth running now and then without a new version, too.

## When an update fails

The script says what went wrong and prints the steps that go back to the version before, with the backup that it has just made.
What was entered after that backup is lost, also results that agents have sent since then, and campaigns are paused. Agents that
were updated already stay at their version.

Otherwise there is no way back to an older version.

## What is new

The [changelog](https://github.com/SECURITY-BUFFOR/SIPHON/blob/main/CHANGELOG.md) says what is new.

After an update:

- SIPHON says which [agents](/docs/agents/updates/) are older than the server.
- If you use AXIOM, [install its plugin again](/docs/axiom/import/#after-an-update-of-siphon).

## When a new version is out

Administrators see an alert above every page: the new version, the one that runs, and the command. It goes away with the
update. The cross hides it in this browser until the next version.

SIPHON asks once a day, by reading the version in the source on GitHub. The request contains nothing about your server or
your data; GitHub sees the address it comes from, as with `git pull`. **Run now** beside **Check updates** under **Tasks**
asks at once.

To switch it off, for example on a server without internet access, put this line into `deploy/app.env` and run
`docker compose up -d` in `deploy`:

```sh
UPDATE_CHECK=false
```
