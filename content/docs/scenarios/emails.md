+++
title = 'Emails'
weight = 200
description = "Write or import the email of a scenario and send yourself a test."
+++

The email of a scenario stands above its [pages](/docs/scenarios/pages/). Write one, or import one: save it in your mail program as a file
that ends with `.eml`. HTML files, `.mhtml` files and a ZIP with a page and its pictures work, too.

The import takes out what does not work in emails or tells others who opens them: scripts, forms, and pictures
that only count readers. The report names all of it. Pictures from other servers stay out until you upload them.

The editor is the one of the [pages](/docs/scenarios/pages/), with these differences:

- **Links** shows where every link leads. **Point all links at the campaign** lets them lead to its first page.
  An email needs at least one link like that, or a QR code; in the HTML it is `{{ link }}`.
- **QR code**, among the blocks, shows everybody [a code with their own link](/docs/scenarios/attachments/).
- **Attachments** are [files that tell whether somebody opened them](/docs/scenarios/attachments/#attachments).
- **Without HTML** is the text for programs that show no HTML. SIPHON makes it from the HTML, or you write your
  own.
- **Preview** shows the email with its pictures, without them, as many programs do at first, and as text.

These can stand in the subject, the HTML and the text:

| | |
|---|---|
| `{{ link }}` | The link of this person, in text or as the whole address of a link. Not in the subject. |
| `{{ qrcode }}` | The same link as a QR code: the address of a picture, or a picture in the text. Not in the subject. |
| `{{ first_name }}`, `{{ last_name }}`, `{{ full_name }}` | |
| `{{ email }}`, `{{ department }}`, `{{ position }}` | |
| `{{ extra.office }}` | Another column of the list, here "Office". |
| `{{ company.name }}`, `{{ company.support_address }}` | From the company. |
| `{{ company.logo }}`, `{{ company.colour }}` | From the company, only in the HTML. |

An email with its pictures and the files that you attached yourself can have up to 5 MB. The pictures travel inside it, so no program has to load them from
a server.

## Send yourself a test

In the engagement, at a web address that has a scenario for its test page: **Test page → Send me a test**.
SIPHON sends the email of that scenario to the address in your own profile and to nobody else. Its link is the test
link of the address, so nothing typed behind it is kept.

This works as soon as nothing is missing in the engagement, also before its first day, and ends with it. You can
send up to 20 in an hour. The audit log says who sent one, and to which address.

Do not enter somebody else's mailbox in your profile for a test: whoever reads it can reset your password.
