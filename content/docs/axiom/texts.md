+++
title = 'Your own finding texts'
weight = 380
description = "Templates in AXIOM that replace the texts of SIPHON."
+++

SIPHON brings its texts in English and in Polish. A project whose language is Polish gets the Polish ones, also
in the tables and times; all others get the English ones. To use your own, make a template in AXIOM and give it [the tag of a finding](/docs/axiom/import/#use-it),
for example `siphon:service`. A template in the language of the project comes first, then the one that is used
most. In the tab you can choose another one, or the text of SIPHON.

In every field of a template, SIPHON puts in what stands between two percent signs:

| Placeholder | |
|---|---|
| `%company%` | Name of the company |
| `%engagement%` | Name of the engagement |
| `%campaigns%` | Names of the campaigns, each with its first day |
| `%people%` | How many people the finding is about |
| `%of%` | Of how many people that is |
| `%share%` | The same in percent |
| `%sent%` | People who were sent an email |
| `%clicked%` | People who opened the link |
| `%gave%` | People who gave a password. In a finding about a service, for that service |
| `%real%` | People whose password was real. In a finding about a service, for that service |
| `%unsure%` | People of whom reviewers could not find out whether their password was real |
| `%to_decide%` | Passwords that no reviewer has decided on yet |
| `%reported%` | People who reported an email, if that is known |
| `%table%` | The numbers of the finding as a table |
| `%departments%` | The numbers by department as a table. Small departments are put together |

Some are only in one kind of finding:

| Placeholder | |
|---|---|
| `%attachments%` | Names of the files that came with the emails |
| `%service%` | Name of the service |
| `%services%` | Names of the services with the same password |
| `%questions%` | What the forms asked |
| `%first_password%` | Time from the first email to the first password |
| `%first_report%` | Time from the first email to the first report |
| `%before_report%` | People who gave a password before the first report |

`%attachments%` belongs to `siphon:attachment`, `%service%` to `siphon:service`, `%services%` to `siphon:reuse`, `%questions%` to `siphon:data`, and
the last three to `siphon:reporting`.

`%table%` and `%departments%` are tables, `%attachments%`, `%services%` and `%questions%` are lists. In a field for longer text
they need an empty line before them. In a field of one line a list becomes "one, two, three", and a table has
no room. A placeholder that SIPHON does not know stays in the text, and the tab says so before anything is
created. For a title or affected components that you leave empty, SIPHON's own are used. Into other empty
fields AXIOM puts what the design says there, usually a "TODO". The tab names these fields.

An example with the tag `siphon:service`:

```markdown
Title             Passwords for %service% can be stolen with a forged page
CVSS              CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N
Summary           %gave% of %sent% employees of %company% (%share%) typed their password for
                  %service% into a forged page. %real% of these passwords were real.
Description       We sent forged emails to %sent% employees in these campaigns: %campaigns%.

                  %table%

                  By department:

                  %departments%
Recommendation    Protect %service% with passkeys or security keys (FIDO2).
```

If the design of the project has no field for something, such as the impact, it goes under a heading in the
description.
