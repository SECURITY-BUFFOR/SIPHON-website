+++
title = 'Users and roles'
weight = 90
description = "Accounts, what the roles in a company allow, and administrator mode."
+++

## Accounts

Administrators manage accounts under **Users**. An account has two permissions for all of SIPHON:

| Permission | |
|---|---|
| Administrator | Accounts, companies, agents, settings and backups |
| Library editor | Changes the [library](/docs/scenarios/library/) of scenarios for all companies |

An administrator works like everybody else until they choose **Switch on administrator mode** in the menu with their initials.
SIPHON asks them to confirm that it is them.

## Roles in a company

Everything else depends on the role in each company. An administrator gives roles under **Companies → the company →
Members**. One person can have several.

| Role | |
|---|---|
| Operator | Prepares and runs engagements: people, senders, scenarios and campaigns |
| Reviewer | Sees captured data, passwords too, and [decides which passwords were real](/docs/results/passwords/) |
| Viewer | Sees results with usernames and answers. Of a password only the first and last character and the length |

- Somebody without a role in a company does not see it, not even an administrator.
- Everybody with a role can stop an engagement.
- A client's own staff can get accounts as viewers or reviewers for their company.

## Second factor

Everybody can set up a second factor under **Security and sign-in** in the menu with their initials: an app with codes or a
security key. Reviewers need
one before they can open passwords. An administrator can remove the one of somebody who lost it.

## The audit log

**Audit log** keeps who did what and when: sign-ins, changes, starts and stops, saved files and every password that somebody
opened. Its entries are chained, so that a missing or changed one is noticed. `siphon check` checks the chain.
