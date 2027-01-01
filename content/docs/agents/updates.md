+++
title = 'Update an agent'
weight = 130
description = "Update agents, and what to do when SIPHON gets another certificate."
+++

SIPHON says when an agent is older than the server, and shows the command. It replaces the program and
keeps everything else. End the agent and start it again afterwards. There is no way back to an older version:
it may refuse the folder of the newer one.

An agent in a container gets the new version by a new container with the same volume. Address, code and key are not needed again. Add
the other options of its first start:

```sh
docker rm -f agent
docker run --name agent -v siphon-agent:/var/lib/siphon-agent --network host --user root \
  ghcr.io/security-buffor/siphon-agent:<version>
```

An older agent stays connected, so a stop reaches it. It serves only what it can handle:

| Version of the agent | |
|---|---|
| 0.1 | Serves nothing |
| 0.2 | Serves the pages, but not where only some people can [open them](/docs/campaigns/visitors/), and it shows "Not found" to everybody without a link |
| 0.3 to 0.5 | As 0.6. Where a page [does not collect passwords](/docs/scenarios/fields/#without-collecting-passwords), it keeps nothing of them, not even the length |
| 0.6 | As 0.7, but shows "Not found" where everybody without a link gets a [custom answer](/docs/campaigns/visitors/#a-custom-answer) |
| 0.7 and 0.8 | Serve everything, except campaigns with rules about [departments and positions](/docs/scenarios/pages/#departments-and-positions). Those cannot start, and a running campaign gets no such rule |
| 0.9 to 0.11 | Serve everything, except campaigns whose email has a [QR code or attachments](/docs/scenarios/attachments/). Those cannot start |

## When SIPHON gets another certificate

There is nothing to do

- if the new certificate has the same key as the old one;
- if both come from a public authority such as Let's Encrypt. Then the agent accepts every certificate that its
  machine trusts.

Otherwise the agent knows SIPHON by the key of its certificate, and does not connect when that is another one.
`sudo siphon-agent status` says so. Meanwhile it serves its pages and keeps the results. On each agent:

1. In SIPHON, open the agent. As it is offline, SIPHON shows the command for an update, with the new key in it. Run
   that command on the agent's machine.
2. End the agent and start it again.

In a container, with the key that stands after `--pin` in that command:

```sh
docker exec agent siphon-agent trust https://siphon.example.com --pin 'sha256//…'
docker restart agent
```

If there is no `--pin` in the command, leave it out here, too.
