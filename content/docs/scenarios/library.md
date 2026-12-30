+++
title = 'The library'
weight = 210
description = "Scenarios for all companies: find one by its tags, use it, save one, exchange them as files."
+++

The library holds scenarios for all companies. Whoever uses one works on a copy: what you change for a client
does not touch the library, and a later change in the library reaches no company and no campaign.

**Library** in the menu is there for operators of any company and for library editors. Reviewers and viewers do
not see it, because they can be a client's own staff. Only library editors change it. An administrator makes
somebody one under **Users**, and can change the library in administrator mode.

It begins with one example: a questionnaire, a sign-in page, an explanation, and the email that leads there. You can
change or delete it like any other entry. It does not come back.

## Tags

Tags sort scenarios, in the library and in each company. Choose them when you make a scenario, or later under
**··· → Edit details**. SIPHON offers common ones, such as Awareness, Phishing, Spear phishing and Survey, and those that
are already in use. For one of your own, type it and press Enter. Upper and lower case make no difference, so *phishing* does
not become a second tag beside *Phishing*. A scenario can have 20 tags with up to 40 characters each.

Above both lists you can filter by tags. With more than one, a scenario has to have all of them. A click on a tag in the
list does the same, and a second click takes it back.

Copies, campaigns and files keep the tags of their scenario. A company sees only tags of its own scenarios, and the library
only its own.

## Use a scenario

Press **Use**, choose the company, and choose what each page imitates. In the library a page with a password only
says for what kind of service it asks, such as a VPN. SIPHON suggests the company's service when there is exactly
one of that kind. You can choose it later, but no campaign starts without it.

A campaign can begin with an entry right away: **New campaign** lists the scenarios of the company and those of the
library.

## Save something for others

A campaign that worked well can be kept, from the menu beside its name:

- **Save as a scenario** keeps the pages and the email for the same company. Every operator can do that.
- **Save to the library** keeps them for all companies. That takes a library editor who is also an operator of the
  company. The menu of a scenario has it, too.

Before anything leaves a company, SIPHON lists where it still names the client:

- its name, with or without the legal form;
- the domains of its engagements, and the part of them that is its short name, such as `acme` in `it.acme.com.pl`;
- its web addresses and support address, the addresses its emails come from, and the names of its services;
- the names and contacts of the people who approve its tests or help in an emergency.

It looks in the email, the pages, their styles and files, in rules, in tags and in the names of fields. It does not look for other
people: read the texts for names of staff.

On request, `{{ company.name }}` takes the place of the name in the copy. Everything else on the list is yours to
change: the names in the list open the page. SIPHON cannot read pictures
and some other files, so it names those that you should look at.
If somebody changes the scenario meanwhile, nothing is saved and you get the list again.

People, answers, senders, web addresses, dates and import reports are never copied. The names of services are left out,
and so is the address after the last page when it names the client. Rules about
[departments and positions](/docs/scenarios/pages/#departments-and-positions) stay with the company, too. SIPHON lists them
before you save.

## Files

**Save as a file** makes a ZIP with the email, the pages and their files. It is not encrypted, so for a scenario of a
company you see the same list first. **New scenario → From a file** reads such a file back in, in the library or for a
company.

A file from somebody else is treated like any page from a stranger: scripts are taken out, for example. After the import
SIPHON lists the pages in which it changed something. Later you find the same under **Import report** in the menu of the
page.

All [limits of pages](/docs/scenarios/pages/#limits) apply, and the whole file can have up to 100 MB unpacked. Read the texts before
you use it. A file that a newer SIPHON made is refused; update first.

The library is part of every [backup](/docs/setup/backups/).
