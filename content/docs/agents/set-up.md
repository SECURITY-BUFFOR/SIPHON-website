+++
title = 'Set up an agent'
weight = 110
description = "Install the agent that serves the pages of campaigns, and run it."
+++

An agent serves the pages of campaigns. It is one program on a machine of its own. It opens one
connection to SIPHON and gets everything over it: pages, ports, certificates. SIPHON never connects to
the agent.

You need

- a Linux machine with an x86_64 or aarch64 processor, and `curl` and `sudo` for the setup;
- a way from there to the address of SIPHON;
- a way from the people of your client to the ports that you choose in SIPHON, usually 443;
- a DNS name for each web address that leads to this machine.

Everything the agent stores is in `/var/lib/siphon-agent`, which only its own user can read. Results are
encrypted with a key that only SIPHON has. The agent deletes them as soon as SIPHON has them. When a
campaign is over, its pages and the names of its people go, too.

## Install it

1. In SIPHON: **Agents → New agent**. SIPHON shows a command that works once, for 15 minutes.
2. Run it on the agent's machine. It puts the program into `/usr/local/bin`, adds the user
   `siphon-agent` and makes the folder. It starts nothing.
3. Start the agent:

   ```sh
   sudo siphon-agent run
   ```

It goes on as the user `siphon-agent` and keeps one right of root: to open ports below 1024.

**Nothing starts the agent for you**, neither after a crash nor after a restart of the machine. SIPHON
shows an agent that is not connected as offline. Start it again by hand; it goes on where it was.

The agent ends with Ctrl+C or with its terminal. To keep it when you log out, start it inside `tmux` or
`screen`.

## Commands

| Command | |
|---|---|
| `sudo siphon-agent run` | Runs the agent until you end it |
| `sudo siphon-agent status` | Connection, ports, problems, and how many results SIPHON does not have yet |
| `sudo siphon-agent stop` | Serves nothing on this machine any more, also after a new start and whatever SIPHON says |
| `sudo siphon-agent resume` | Ends `stop` |
| `sudo siphon-agent uninstall` | Removes the agent from this machine, see [When the work is done](/docs/agents/remove/) |

## When SIPHON cannot be reached

The agent goes on serving what it knows until the last day of the engagement, keeps the results, and
tries again at least once a minute. That also means that a stop in SIPHON does not reach it. SIPHON then
says "Stop not confirmed". Run `sudo siphon-agent stop` on the machine if it cannot wait.

## In a container

```sh
docker run --name agent -v siphon-agent:/var/lib/siphon-agent --network host --user root \
  -e SIPHON_SERVER=https://siphon.example.com -e SIPHON_CODE=<code> -e SIPHON_PIN=<key> \
  ghcr.io/security-buffor/siphon-agent:0.12.0
```

Take the version that your server has. To build the image yourself, run `docker build --target agent -t siphon-agent .` in the
folder of SIPHON's source, and write `siphon-agent` in the last line.

The values are in the command that SIPHON shows: address, code and, if there is one, the key after
`--pin`. Only the first start needs them.

As without a container, the agent goes on as its own user and keeps one right of root: to open ports below
1024. `--network host` lets it see the addresses that people come from. With `-p 443:443` instead, everybody
who comes over IPv6 seems to have the address of Docker, and a rule about
[who can open the pages](/docs/campaigns/visitors/) decides wrongly.
