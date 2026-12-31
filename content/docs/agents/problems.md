+++
title = 'Problems with agents'
weight = 150
description = "What the messages of an agent mean and what to do."
+++

The agent writes to its terminal what is wrong, and SIPHON shows most of it at the agent, too.

| | |
|---|---|
| Port … is used by another program | End that program, or choose another port in SIPHON. The agent takes the port as soon as it is free. |
| The agent may not open port … | It was started without `sudo`. |
| The reverse proxy … does not pass on WebSockets | See the part for `/api/agent/` in [Your own reverse proxy](/docs/setup/https/#your-own-reverse-proxy). |
| The reverse proxy … refuses the agent | It asks for a sign-in of its own or blocks the address of the agent. Let `/api/agent/` through. |
| … uses another key than the one this agent accepts | SIPHON has another certificate now. See [When SIPHON gets another certificate](/docs/agents/updates/#when-siphon-gets-another-certificate). |
| This machine does not trust the certificate | The same. |
| Pages, results or instructions cannot be stored | The disk is full, or the agent's folder cannot be written. Make room; the agent goes on by itself. |
| Results that SIPHON has cannot be deleted here yet | The same. SIPHON has them, and the agent does not send them again. |
| … cannot be read by this version of siphon-agent | A newer version stored these results. They stay on the agent: [update it](/docs/agents/updates/), and it delivers them. |
| This machine is an agent … already | Remove the old one with `sudo siphon-agent uninstall`, then run the command from SIPHON again. Or run that command with `--again` at its end: results that wait are kept and delivered. Either way SIPHON sees another agent: choose it for the web addresses, and remove the old one. |
