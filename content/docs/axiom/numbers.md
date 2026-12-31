+++
title = 'Numbers and scenarios in your design'
weight = 390
description = "Report fields that take the numbers and the scenarios of campaigns."
+++

A design can have fields for the numbers of the campaigns and for their scenarios, and show them as tables, charts or graphs. The design on the page **AXIOM** in
SIPHON has all of them: [see the report](https://axiom.securitybuffor.com/designs/#social-engineering), and change it to suit you. For a design of
your own: SIPHON fills every report field with one of these ids:

| Field | Type | |
|---|---|---|
| `siphon_people` | object | People in all chosen campaigns together, each of them once |
| `siphon_campaigns` | list of objects | A line for each campaign, the first one first |
| `siphon_services` | list of objects | The services for which somebody gave a password |
| `siphon_departments` | list of objects | The departments. Small ones are put together, and it is empty when that says nothing |
| `siphon_scenarios` | list of objects | The email, the pages and the rules of each scenario, for a graph and for screenshots |

Give it the fields that you need from the tables below. SIPHON leaves out what the design does not have. Require only
those that always have a value: `ended`, `scanned`, `attachment`, `reported`, `first_password`, `first_report` and `before_report` can be empty,
and so can `siphon_services` and `siphon_departments`.

`siphon_people`:

| Field in it | Type | |
|---|---|---|
| `sent` | number | People who were sent an email |
| `clicked` | number | People who opened the link |
| `scanned` | number | People who scanned a QR code. Empty if there was none |
| `attachment` | number | People who opened an attachment. Empty if there was none |
| `answered` | number | People who sent a form without a password |
| `codes` | number | People who gave a one-time code |
| `gave` | number | People who gave a password |
| `real` | number | People whose password was real |
| `unsure` | number | People of whom reviewers could not find out whether their password was real |
| `to_decide` | number | Passwords that no reviewer has decided on yet |
| `reported` | number | People who reported an email. Empty if nobody knows |

`siphon_campaigns`:

| Field in it | Type | |
|---|---|---|
| `name` | string | Name of the campaign |
| `started` | date | Its first day |
| `ended` | date | Its last day. Empty while it is running |
| `sent` | number | People who were sent an email |
| `clicked` | number | People who opened the link |
| `scanned` | number | People who scanned a QR code. Empty if there was none |
| `attachment` | number | People who opened an attachment. Empty if there was none |
| `answered` | number | People who sent a form without a password |
| `codes` | number | People who gave a one-time code |
| `gave` | number | People who gave a password |
| `real` | number | People whose password was real |
| `reported` | number | People who reported an email. Empty if nobody knows |
| `first_password` | string | Time from the first email to the first password |
| `first_report` | string | Time from the first email to the first report |
| `before_report` | number | People who gave a password before the first report |

`siphon_services`:

| Field in it | Type | |
|---|---|---|
| `name` | string | Name of the service |
| `gave` | number | People who gave a password |
| `real` | number | People whose password was real |

`siphon_departments`:

| Field in it | Type | |
|---|---|---|
| `name` | string | Name of the department |
| `sent` | number | People who were sent an email |
| `clicked` | number | People who opened the link |
| `gave` | number | People who gave a password |

`siphon_scenarios`:

| Field in it | Type | |
|---|---|---|
| `name` | string | Names of the campaigns that went like this |
| `sender` | string | Name and address from which the email came |
| `subject` | string | Subject of the email. What was different for each person stands in brackets |
| `attachments` | string | Names of the files that came with the email |
| `address` | string | Web address of the pages |
| `email_screenshot` | markdown | Place for a picture of the email. An import leaves it as it is |
| `pages` | list | The pages that people could get to, in their order |
| `pages.name` | string | Name of the page |
| `pages.asks` | string | What it asks for, in a few words |
| `pages.fields` | list | Its fields |
| `pages.fields.label` | string | Name of the field |
| `pages.fields.kept` | string | What SIPHON stored of it |
| `pages.ways` | list | Its rules, in their order |
| `pages.ways.rule` | string | When the rule fits |
| `pages.ways.to` | number | Number of the page that follows then. 0: the same page asks again. One more than there are pages: the end |
| `pages.goes_on` | boolean | Whether the next page, or the end, follows when no rule fits |
| `pages.screenshot` | markdown | Place for a picture of the page. An import leaves it as it is |
| `end` | string | Where people were at the end |

A name with dots is a field within a list: `pages.ways.rule` is the field `rule` of each object in `ways`, which is a list in
each object of `pages`. The email always leads to page 1.

SIPHON has no screenshots. `email_screenshot` and `pages.screenshot` are for the people who write the report, and an import
keeps them. The same goes for every other field that you add to a scenario or to a page, for example the date on which a
picture was approved. Scenarios are recognised by the names of their campaigns, and pages by their names.

A `number` can also be a `string` in your design. In a template of AXIOM this makes one line for each campaign:

```html
<tr v-for="c in report.siphon_campaigns">
  <td>{{ c.name }}</td><td>{{ c.sent }}</td><td>{{ c.clicked }}</td><td>{{ c.gave }}</td><td>{{ c.real }}</td>
</tr>
```

And this lists where people went. The design from SIPHON has a template that draws it as a graph:

```html
<template v-for="s in report.siphon_scenarios">
  <h2>{{ s.name }}</h2>
  <div v-for="(page, i) in s.pages">
    {{ i + 1 }} {{ page.name }}
    <div v-for="way in page.ways">{{ way.rule }}: {{ way.to ? s.pages[way.to - 1]?.name ?? s.end : 'asks again' }}</div>
    <markdown :text="page.screenshot" />
  </div>
</template>
```
