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
the branch has no remote, it builds the source as it is in the folder. There is no way back to an older version
except [restoring](/docs/setup/backups/) that backup into a new installation of the older version.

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
