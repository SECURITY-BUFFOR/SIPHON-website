+++
title = 'Remove an agent'
weight = 140
description = "Take an agent off its machine when the work is done."
+++

An agent installs no service and starts nothing by itself.

1. In SIPHON: **Agents → the agent → Remove agent**. If it is online, it stops serving and hands over what it
   still holds.
2. On its machine, end the agent with Ctrl+C and remove it:

   ```sh
   sudo siphon-agent uninstall
   ```

This removes everything that the setup made: the program in `/usr/local/bin`, the folder
`/var/lib/siphon-agent` with all data, and the user `siphon-agent`. What SIPHON has already stays in SIPHON.

It refuses while the agent runs, and while results wait that SIPHON does not have yet. Then start the agent
once more and let it deliver them. If SIPHON is gone for good, `sudo siphon-agent uninstall --discard-results`
removes the agent and loses them.

Version 0.4 and older do not know the command. Update the agent first, or look whether
`sudo siphon-agent status` says `Waiting: 0 results`, end it and remove the three by hand:

```sh
sudo rm -r /var/lib/siphon-agent
sudo userdel siphon-agent
sudo rm /usr/local/bin/siphon-agent
```

A container has no use for the command. Remove the container and its volume:
`docker rm -f agent && docker volume rm siphon-agent`.

To move to another machine, set up a new agent there, choose it for the web addresses in SIPHON, and
remove the old one.
