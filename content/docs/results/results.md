+++
title = 'Results'
weight = 300
description = "How far people went, how fast, and what is left out."
+++

As soon as a [campaign](/docs/campaigns/campaigns/) has started, its page shows how far people went. The numbers follow by
themselves. Nothing here is deleted, neither when the campaign ends nor later.

## How far people went

Every step counts people, not clicks: somebody who opens a page ten times is one person. Click the name of a
step to see who they are.

| Step | Who is in it |
|---|---|
| **Sent** | The mail server took their email |
| **Opened** | Their mail program loaded the invisible picture. Unreliable: many programs block pictures, others load them by themselves. Without the picture this step is missing. |
| **Clicked** | They opened a page |
| **Answered “…”** | They sent the form of this page. There is one step for each form without a password. |
| **Gave a password** | They sent a password, whatever it was |
| **Password was real** | A reviewer [decided so](/docs/results/passwords/) |

Whoever did something on a page also counts as clicked, opened and sent, even if the mail server or the picture says
something else.
**Departments** shows the same for each department, those with the highest share of given passwords first.

If the email had a QR code or [attachments](/docs/scenarios/attachments/), the page also says how many people scanned the code, opened each
file and used its link. Files cannot always tell that somebody opened them, so these numbers are
[lower limits](/docs/scenarios/attachments/#attachments).

## How fast

SIPHON can say how long it took:

| Number | Counts from |
|---|---|
| Until the first click, the first password, the first report | The first email of the campaign |
| Until half of the clicks | The own email of each person. When an email was sent again, the last one before the click counts. |

Beside the first report stands how many people had clicked and given a password by then: that is what a quick warning
could have prevented.

- **After the email** shows how many people had done something how long after their own email. The first minutes get as
  much room as the days after them.
- **Day by day** shows the same over the days of the campaign, in the time zone of the engagement.

Point at a chart, or use the arrow keys, to read the numbers. **Show the numbers as a table** has all of them.
If it is not known when somebody's email left, they are missing in “After the email”, and the page says so.

## What people chose

Questions with answers to choose from (lists, options, boxes to tick, buttons) are counted here if the scenario keeps
the answer. The last form that a person sent counts. If somebody changed the page meanwhile, each choice counts by the
text that was there then. **Something else** was not among the answers of the page. What people write themselves is on
their own page only.

## One person

**People** lists everybody who takes part, by step and department. A person's page shows what happened, when and from
where, and what they answered. A password appears there only as the number of attempts and the verdict.

## What is left out

Mail servers and security programs open links to check them, often seconds after the email arrived. They open
attachments, too. SIPHON shows them the same page as everybody, marks what they did, and does not count it as a person. **Left out** says how much
that was. Whoever sends a form, types or moves the mouse on a page is a person, whatever their program says.

| Mark | Why |
|---|---|
| Automatic: *name of a program* | It says itself that it is a program, or is known as one |
| Automatic: … seconds after the email | A page or an attachment opened within 30 seconds, or the picture in the email within 5, without any sign of a person. It does not matter whether the clock of the agent is right. |
| Automatic: several pages in one moment | Nobody reads that fast |
| Automatic: asked only whether the page is there | Browsers of people do not do that |
| Maybe passed on | Another browser in another network than the first one. It can be the phone of the same person, so it counts for them. A phone that scanned a QR code is never marked so. |

**Not let in** are people who came from where the engagement [lets nobody in](/docs/campaigns/visitors/). They do not count as
clicked.

## Not everything can be counted

This notice appears above the results when something is wrong with some of them.

| | |
|---|---|
| The key of its engagement cannot be read | `ENCRYPTION_KEYS` in `app.env` is not the one from before. Put it back and restart SIPHON: the results are counted then. |
| It names a campaign, person or page that SIPHON does not know | Mostly after a restore: it belongs to something that was made after the [backup](/docs/setup/backups/) |
| It is damaged | It changed on the way or on the disk. Nobody can repair it. It stays where it is. |
| It has more answers than a page can ask for | No browser sends that, and an agent cuts it off. Find out what happened to the agent. |
| Came from an agent that did not get this campaign | After a restore this can be right. Otherwise find out what the agent is. |

## Pictures for a report

**Picture** saves a chart as a PNG, black on white and 1,800 pixels wide, whatever your screen looks like.
