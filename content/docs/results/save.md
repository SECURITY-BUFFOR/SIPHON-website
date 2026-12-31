+++
title = 'Save the results'
weight = 340
description = "Excel and CSV files, with or without names, and proof that nothing was changed."
+++

**Save results** makes a file of the whole campaign. Everybody with a role in the company can do this, and the audit log
keeps who saved what.

- **Excel** has everything in one file, with a sheet for each table below.
- **CSV** has one of these tables, for other programs. A `'` stands before everything that a spreadsheet could run as a
  formula.
- **Without names** leaves only numbers, for a client who does not want to know who it was. The tables about single
  people stay out, and departments with fewer than 5 people are put together.
- Of a password the file shows the first and the last character and how long it is, such as `S•••••••••1` with the length
  11. A password with fewer than 4 characters is only dots.
- **Full data, with whole passwords** is there for reviewers, in the Excel file only. Choose it each time. SIPHON asks
  for the second factor if your last sign-in with it is older than 15 minutes, and the audit log keeps how many passwords
  were in the file. Passwords that were [not collected](/docs/scenarios/fields/#without-collecting-passwords) look the same in this file
  as in all others.

| Table | What is in it |
|---|---|
| Summary | The campaign, its numbers and how fast people were |
| Departments, Services, Pages, Choices | How many people did what. **Pages** also has how often each was opened and its form sent |
| Automatic visits | Which programs opened links, why they do not count, how often and when |
| People | A row for each person: the email, each step with its time, the furthest page, how many forms they sent. If the email had them, also who scanned a QR code and which attachments they opened |
| Forms | A row for each form that somebody sent, with a column for each question, and from where it came: IP address, country, program and the whole user agent |
| Answers | A row for each answer |
| Passwords | A row for each password: service, username, first and last character, length, verdict |
| Events | Everything that happened, in its order, and from where |

In **Forms** the same question on two pages has one column; **Page** says which one it was. A question that is called like
another column, such as "Email", has "(typed)" behind it. **Other fields** has what no page asked for: somebody changed
the page in their browser.

Nothing protects a file once it is saved: keep it where you keep other findings, and delete it when nobody needs it.
Times are those of the engagement's time zone. A cell of Excel has room for 32,767 characters; longer answers are cut
there and say so. Notes and hints of reviewers are in no file.

## Show that nothing was changed

```sh
cd deploy
docker compose exec siphon siphon check
```

compares every answer with what the agent delivered, and says `Answers: 1204, all as they arrived`. Answers that it
cannot compare, because the key of their engagement cannot be read, are counted apart. It also checks that nobody
changed the audit log.
