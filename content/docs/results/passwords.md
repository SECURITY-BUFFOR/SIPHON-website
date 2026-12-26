+++
title = 'Which passwords were real'
weight = 320
description = "The review of passwords, and who may see them."
+++

**Review** is there for reviewers. It needs a second factor (**Account menu → Security and sign-in**).

Each entry is one person and one [service](/docs/scenarios/pages/), with all attempts. Without showing the password SIPHON says how
long it is, what it is made of, whether it is too short for the service, whether they typed it more than once, and
whether the username fits this person. That is often enough for *Not real*.

- **Show** opens one password for 30 seconds. The last sign-in with the second factor may be 15 minutes old, otherwise
  SIPHON asks for it. The audit log keeps who, whose and when.
- **Real**, **Not real** or **Unsure** is the verdict for this person and service. It is **Real** if one of the
  attempts was. SIPHON does not try passwords out: agree with the client how to check them.
  Press the chosen one again to take it back.
- **Add a note** says how you found out. Never write the password into it: every reviewer sees the note all the time.
- When somebody types a new password after a verdict other than *Real*, the entry has to be decided again. A verdict is
  only about the passwords that you had in front of you: if another one arrives at that moment, SIPHON says so and
  shows it.

Passwords among the answers mean that a field is not marked as a password. Correct it on the
[page of the campaign](/docs/scenarios/pages/): what people typed there before is locked as well, and appears in the review.

**Close review** fixes the verdicts. Reviewers can still show every password, at any time. When another password
arrives later, the review opens again by itself, the new entry is marked, and reviewers get a notification. To correct
something, **Open again** and say why.

If the page [does not collect passwords](/docs/scenarios/fields/#without-collecting-passwords), the review shows what there is, such as
`S***!***11`, to every reviewer, and there is nothing more to show. The username, the length and the client's own check
still help to decide. "Looks the same as another one" only means that both have the same first and last character and
length.

No list, notification or log contains a password. Of the files only the one that a reviewer asked for
[with whole passwords](/docs/results/save/) does.

## Who sees what

| Role in the company | Results, answers, usernames | Passwords |
|---|---|---|
| Viewer | yes | only the first and last character and the length, in saved files |
| Operator | yes, and enters reports | only the first and last character and the length, in saved files |
| Reviewer | yes | yes: one at a time here, or all in an Excel file |

One account can have several roles. Administrators have none by themselves.
