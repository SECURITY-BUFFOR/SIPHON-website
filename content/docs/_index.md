+++
title = 'SIPHON documentation'
weight = 10
linkTitle = 'Introduction'
description = "How to install SIPHON, run an authorized social engineering campaign with it and report the results."
+++

SIPHON runs authorized social engineering campaigns against a company's own staff and shows the company who gave
away what. You host it yourself, and all data stays on your server.

> [!IMPORTANT]
> Use SIPHON only for tests that the company has approved in writing. SIPHON asks for the signed authorization, the allowed
> email domains and the dates, and sends nothing outside of them.

## Where to start

| You want to | Read |
|---|---|
| Set SIPHON up on a server | [Installation](/docs/setup/installation/) |
| Try the whole way once | [Your first campaign](/docs/first-campaign/) |
| Serve pages from another machine | [Set up an agent](/docs/agents/set-up/) |
| Change what people see | [Scenarios and pages](/docs/scenarios/pages/) and [Emails](/docs/scenarios/emails/) |
| Read and save the results | [Results](/docs/results/results/) |
| Write the report | [Import into AXIOM](/docs/axiom/import/) |

## How the parts work together

- **The server** is the program with the web interface. It holds all data and sends the emails. Put it where only your team
  reaches it.
- **An agent** serves the pages of a campaign to the people who open a link. It runs on another machine, connects to the
  server by itself and hands over what people type. Then it deletes it.
- **AXIOM**, if you use it for your reports, imports the numbers and the findings of a campaign.

## The words used here

| Word | Meaning |
|---|---|
| Company | The client whose staff is tested |
| Engagement | One authorized test for a company, with its domains, dates and signed authorization |
| Scenario | An email and the pages behind its link |
| Campaign | A scenario that is sent to people, within an engagement |
| Service | What a sign-in page imitates, such as the VPN of the company |
| Agent | The program that serves the pages |
