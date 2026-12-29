+++
title = 'Scenarios and pages'
weight = 170
description = "Import pages, put them in order and try them out."
+++

A scenario is a row of pages, for example a questionnaire, a sign-in page and an explanation. It belongs to
a company: **Companies → the company → Scenarios**. Every member of the company can look at it and walk
through it. Operators change it.

**New scenario** takes one from the [library](/docs/scenarios/library/), begins an empty one or reads a file. The library has an
example with all three of these pages. A scenario also has the email that a campaign sends: see [Emails](/docs/scenarios/emails/).

## Import a page

1. Open the page in your browser and save it as "Web page, single file" (`.mhtml`).
2. In the scenario: **Add page → Import a page**.

A browser that cannot do that saves the page as "Web page, complete": an HTML file and a folder. Put both into
one ZIP and import that. For a page without pictures and styles the HTML file is enough. SIPHON loads nothing
from the internet itself.

The report after the import says

- which **fields** the page has and what SIPHON takes them for. Check this first;
- what was **changed so that the page works here**: the form sends its answers to the agent, not to the
  address it had. Inputs without a name got one. A button that needed its script sends the form;
- which **files are missing**. Upload them there;
- what the page **loads from other servers**. Their owners see who opens the page, so better save these files
  and add them to the page. The editor shows this list as well;
- which **scripts were taken out**. Those that were in the page itself can be put back one by one. Scripts
  from other servers cannot. The files of scripts stay with the page, and **Code** shows them.

If a page stays white, it probably hides itself until its script has run. The report names the place.

**··· → Import it again** replaces the content of a page and keeps its name, service, rules, and what you
decided about its fields.

## Rules

Without rules the next page follows when a form is sent. After the last page people stay there, or go to an
address of your choice.

A rule compares one field: it is empty, is filled in, is or contains a text, or matches a pattern. Then people
go to another page, are asked again with a message, or are finished. The first rule that fits counts. Passwords
and one-time codes can only be empty or filled in.

### Departments and positions

In a scenario of a company, a rule can also ask who somebody is. Under **Add rule**, choose **Department** or **Position**
instead of a field:

| Test | |
|---|---|
| **is** | One or more names from the lists of [people](/docs/campaigns/people/) of this company, such as "HR" and "IT" |
| **contains** | A word that stands somewhere in it: "Director" also fits "HR Director" and "Deputy Director" |
| **is empty**, **is filled in** | Whether the list says anything about it |

For **is**, press **Choose departments** or **Choose positions**. A company can have thousands of them, so the list has a
filter: it finds every word that you type, wherever it stands and also without accents, so "ksiegowy" finds "Księgowy".
**Select all** takes everything that the filter shows. A rule can have up to 100 names. For more, use **contains**. You can
also add a name that nobody has yet.

Capital letters and extra spaces make no difference. Below the rule stands how many people of the company it fits. A
campaign says before the start when a rule fits nobody.

The [library](/docs/scenarios/library/) has no such rules, because there is no company whose people they could be about. When
you save a scenario to the library or as a file, these rules stay with the company, and SIPHON shows you which ones.

The rule counts when somebody **sends the form** of the page, like every other rule. So the first page is the same for
everybody. In **Preview** you choose the department and the position of the person who walks through the pages.

The agent has to be [version 0.9 or newer](/docs/agents/updates/). SIPHON tells it only the department or the position, and
only when a rule or a page of the campaign needs it.

### The message

The message appears in the element with the attribute `data-message`, which is hidden otherwise:

```html
<p data-message></p>
```

Or put `{{ message }}` where you want it. Without either it stands at the beginning of the form.

**Ways** beside **List** draws the pages with everything that leads from one to another. A page that nobody gets to is
marked there and in the list. It stops no campaign. Click a page or a rule to open it. The order and the rules
change in the list and on the page. With the [design for AXIOM](/docs/axiom/import/) the same graph is drawn in the report.

## Placeholders

| | |
|---|---|
| `{{ first_name }}` `{{ last_name }}` `{{ full_name }}` | The person |
| `{{ email }}` `{{ department }}` `{{ position }}` | What is known about them |
| `{{ company.name }}` `{{ company.support_address }}` | The company |
| `{{ company.logo }}` | Its logo, as the address of a picture: `<img src="{{ company.logo }}">` |
| `{{ company.colour }}` | Its colour, for styles |

They can stand in texts, and in the values of attributes if those have quotation marks: `title="{{ first_name }}"`.
What they put in is always text, never HTML.

## Try it on an agent

In an engagement, choose the scenario at a web address: **Change → The test link shows**. The test link then opens
the real pages on the [agent](/docs/agents/set-up/). SIPHON shows that something was sent; what was typed is not kept.

New pages reach the agent within seconds. If a scenario cannot be shown, for example because a file is damaged, the
link shows the plain test page, and the web address says why.

What everybody without a link sees, and from where people can open the pages:
[Who can see the pages](/docs/campaigns/visitors/).

## Limits

| | |
|---|---|
| Pages in a scenario | 20 |
| HTML of a page | 1 MB |
| Files of a page | 200, up to 2 MB each and 10 MB together |
| A page with everything in it | 10 MB |
| Fields and rules on a page | 100 and 20 |
| ZIP | 20 MB, 40 MB unpacked |

A page is delivered in one piece, with its styles and pictures in it. A picture that is used twice counts twice.
