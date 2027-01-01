+++
title = 'Users and roles'
weight = 90
description = "Accounts, what the roles in a company allow, and administrator mode."
+++

## Accounts

Administrators manage accounts under **Users**. An account can have three permissions for all of SIPHON:

| Permission | |
|---|---|
| Administrator | Accounts, companies, agents, settings and backups |
| Manager | Creates companies and becomes the manager of each. Sees no other company without a role in it |
| Library editor | Changes the [library](/docs/scenarios/library/) of scenarios for all companies |

An administrator works like everybody else until they press **Administrator mode** in the bar at the top. SIPHON asks them to
confirm that it is them. The button is orange while the mode is on; press it again to switch it off.

Whoever signs in with single sign-on can confirm it there, too, if the identity provider asks them again and says so
(`auth_time`). Otherwise SIPHON wants their second factor or their password. Only accounts that have neither in SIPHON can
always confirm it with single sign-on.

When an administrator sets a new password for somebody else, they choose another one when they sign in.

### Second factors

Everybody sets up their own in the menu of their account, under **Security and sign-in**: an authenticator app or a security
key. After that, **Backup codes** gives them ten codes for the day when they do not have it with them. Each works once, and new
codes replace the old ones. Codes alone are no second factor: whoever takes away their last app or key loses the codes, too.

### Single sign-on

Administrators link accounts to what the identity provider sends about somebody, usually the email address. When it says that
an address is not verified (`email_verified`), nobody is signed in with it. Some providers never say it. To let in only addresses that are
verified for certain, add `"require_email_verified": true` to the provider.

**Default sign-in method** under **Settings** names the provider that people are sent to without asking. After signing out, and
when the provider refused somebody, they see SIPHON's own page with all ways to sign in. It is always there under
`/login?local=1`.

## Roles in a company

Everything else depends on the role in each company. Managers of the company and administrators give roles under
**Companies → the company → Members**. One person can have several.

| Role | |
|---|---|
| Manager | Changes the settings of the company and says who has which role. Sees what viewers see |
| Operator | Prepares and runs engagements: people, senders, scenarios and campaigns |
| Reviewer | Sees captured data, passwords too, and [decides which passwords were real](/docs/results/passwords/) |
| Viewer | Sees results with usernames and answers. Of a password only the first and last character and the length |

- Somebody without a role in a company does not see it, not even an administrator.
- Everybody with a role can stop an engagement.
- Managers can give themselves other roles, too, for example **Operator** to run campaigns on their own. The audit log keeps
  every change of roles. They cannot give up the role **Manager** themselves, so that no company is left without one: another
  manager or an administrator takes it from them.
- To add somebody, managers type at least two letters of the name of an account. They see names, no addresses. Only
  administrators create accounts, and only they delete companies and engagements.
- A client's own staff can get accounts as viewers or reviewers for their company.

## Second factor

Everybody can set up a second factor under **Security and sign-in** in the menu with their initials: an app with codes or a
security key. Reviewers need
one before they can open passwords. An administrator can remove the one of somebody who lost it.

## The audit log

**Audit log** keeps who did what and when: sign-ins, changes, starts and stops, saved files and every password that somebody
opened. Its entries are chained, so that a missing or changed one is noticed. `siphon check` checks the chain.
