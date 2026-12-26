+++
title = 'Updates'
weight = 70
description = "Update SIPHON to a new version."
+++

One script does the whole update. Run it on the server, in the folder of SIPHON:

```sh
deploy/update.sh                                              # installed from source
deploy/update.sh --image registry.example.com/siphon:1.1.0    # installed from an image
```

The script makes a backup first and checks SIPHON afterwards. From source, it gets the new version with `git pull`; when
the branch has no remote, it builds the source as it is in the folder. There is no way back to an older version
except [restoring](/docs/setup/backups/) that backup into a new installation of the older version.

After an update:

- SIPHON says which [agents](/docs/agents/updates/) are older than the server.
- If you use AXIOM, [install its plugin again](/docs/axiom/import/#after-an-update-of-siphon).
