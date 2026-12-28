+++
title = 'People'
weight = 240
description = "Lists of recipients, by hand or from a CSV file."
+++

**People** holds the lists of people that campaigns write to. Add them one by one, or import a CSV file with
the names of the columns in its first line. Excel makes one with **Save as → CSV**.

SIPHON guesses what the columns are; correct it where it is wrong. Only the email address is needed. First
name, last name, department and position can be used in emails and on pages, and so can every other column:
"Office" becomes `{{ extra.office }}`.

Departments and positions also decide [which page somebody gets to](/docs/scenarios/pages/#departments-and-positions).

An import updates the people who are on the list already. It can also take off those who are no longer in the
file. Names, addresses and everything else about people are stored encrypted.
