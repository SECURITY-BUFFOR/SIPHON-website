+++
title = 'Who reported the email'
weight = 310
description = "Enter reports by hand, from files, or from a mailbox."
+++

**Enter a report** notes that somebody reported the email, for example to the client's IT, and when. Operators enter it,
also after the end, and can take it back.

**From files** does it for many people at once. Choose what the client collected, up to 50 MB at a time:

- **Reported emails** as `.eml` or `.msg`, or a ZIP of them. SIPHON looks for the link in them, which is different for
  everybody, also when a mail program or a filter has changed it. If the link is gone, the address to which the email went
  counts. The report counts for the person who got the email. Who sent it in is shown beside it.
- **A CSV list** with an email address in each line, and the time of the report if you have it. Write times like
  `2026-11-03 14:05`. Without a time zone they count in that of the engagement.

SIPHON first shows whom it found and which files it cannot use, and why. Nothing is entered before you say so. An email
that was saved from the inbox does not say when it was reported, so you enter one time for all of those.

**By itself:** if the client has a [mailbox for reported emails](/docs/campaigns/reported-emails/), SIPHON
reads it while the engagement is running. The time at which the email arrived there counts. If the mailbox cannot be
read, the campaign says since when.

The first report of a person counts. What you entered or took back by hand stays, whatever the files say. The files
themselves are not kept.
