+++
title = 'Run a campaign'
weight = 270
description = "Set a campaign up, start it, pause it and finish it."
+++

A campaign belongs to an engagement, the authorized test for one client. It sends the email of a
[scenario](/docs/scenarios/pages/) to people of that client and serves the pages behind its link. Every member of the company
can look at campaigns, operators run them.

## Set one up

Open the engagement: **Campaigns → New campaign**, and choose a scenario of the company or of the
[library](/docs/scenarios/library/). The campaign gets its own copy of the email and the pages. What you change in it does not touch
the library, and the other way round. A campaign that worked well can be
[kept as a scenario](/docs/scenarios/library/#save-something-for-others).

**Before it can start** says what is missing, with a button that leads there. SIPHON signs in at the mail server
and opens the web address by itself, and looks again when you change something. "Advice" does not stop you.

| | |
|---|---|
| **People** | One or more [lists](/docs/campaigns/people/). Whoever is on several gets one email. Nobody outside of the domains of the engagement can take part: leave them out, or correct the list. |
| **Sent from** | One of the [senders](/docs/campaigns/senders/) of the company |
| **Web address** | Where an [agent](/docs/agents/set-up/) serves the pages. It needs HTTPS as soon as a page asks for answers. Without it all fields must be “Only record that it was filled in”. |
| **Schedule** | The day and time of the first email, and over how many days they all go out. They leave in random order, so that colleagues do not get it one after the other. On request only in working hours, Monday to Friday, in the time zone of the engagement. |
| **Links** | What a link shows after the last page: only that page, or everything again. And whether an invisible picture counts who opens the email. That number is unreliable: many mail programs block pictures, others load them by themselves. |

**Send me a test** sends the email to the address of your own account. Its link opens the pages on the agent, and
SIPHON shows what happened with it. What you type there is not kept.

## Start it

**Start** checks everything once more. From then on it is fixed who takes part, when and where. SIPHON makes a
[backup](/docs/setup/backups/) at that moment: without one, nobody could tell after a loss of the server whose links these are.

An email leaves only while the engagement is running and the agent is connected and has the pages. This is checked
again right before each email. If something is in the way, **Sending** says what, and the emails go out when it is
solved.

## While it runs

- **See how far people went:** the page of the campaign shows it, see [Results and review](/docs/results/results/).
- **Correct something:** *Pages and email → Edit*. People get what you save right away, also those who have the
  link already. What they saw before stays under **Earlier versions**, with its dates.
- **Pause sending** stops the emails. The pages stay open. **Continue** sends the rest at the same pace.
- If the engagement gets other days, the emails that have not left get new times by themselves.
- **Stop everything** on the page of the engagement stops the emails and closes the pages of all its campaigns.
  Every member can do that. After it was resumed, each campaign waits until somebody continues it.
- **Finish campaign** closes a campaign for good. Its links then show what everybody without a link sees, and its results
  stay. It works for a paused campaign, too, and after **Stop everything** without resuming the engagement: the button is
  also in the list of campaigns there. A campaign ends by itself with the last day of its engagement. If you extend the
  engagement later, it goes on, unless you deleted its sender, or deleted or moved its web address in the meantime.

## Emails that do not arrive

**Not delivered** names the people and what the mail server said.

| | |
|---|---|
| It is tried again | The server asked to wait. SIPHON tries up to eight times, first after a minute, then with longer pauses. |
| Refused | The server does not take it, for example because the mailbox does not exist. |
| Unclear | The connection broke before the server answered. SIPHON does not send it again by itself, so that nobody gets it twice. **Send again** does. |

A campaign pauses by itself, and its operators get a notification, when the mail server refuses the sign-in or
cannot be reached for 15 minutes, or when five emails in a row do not go out. Solve it, then **Continue**.

"Sent" means that the mail server took the email. It can still end in a spam filter: agree with the client on
[what they allow](/docs/campaigns/senders/).

After SIPHON was restored from a backup, all campaigns are paused. It does not know which emails went out after that
backup was made, so some people could get one twice. Continue when that is all right.

## Limits

| | |
|---|---|
| Lists of a campaign | 100 |
| Days for all emails | 60 |
| People under "Not delivered" | The first 500 are shown |
