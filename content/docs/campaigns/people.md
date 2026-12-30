+++
title = 'People'
weight = 240
description = "Lists of recipients, by hand or from a CSV file."
+++

**People** holds the lists of people that campaigns write to. Add them one by one, or import a CSV file with
the names of the columns in its first line. Excel makes one with **Save as → CSV**. Under **Import**,
**Download an example** saves a file with the right columns that you can fill in.

SIPHON guesses what the columns are; correct it where it is wrong. Only the email address is needed. First
name, last name, department and position can be used in emails and on pages, and so can every other column:
"Office" becomes `{{ extra.office }}`.

Departments and positions also decide [which page somebody gets to](/docs/scenarios/pages/#departments-and-positions).

An import updates the people who are on the list already. It can also take off those who are no longer in the
file. Names, addresses and everything else about people are stored encrypted.

**Export** saves the whole list as a CSV file with everything known of the people on it. Everybody with a role in the company
can export a list, and the audit log keeps who did. An operator can change the file and import it again, or import it into
another company.

Some texts begin with a sign like `=` or `+`, a phone number for example. In the file they have an apostrophe in front, so that
Excel does not calculate with them. An import takes it away again.
