+++
title = 'QR codes and attachments'
weight = 205
description = "Give everybody a QR code or a file of their own, and see who scanned or opened it."
+++

Besides a link, the [email](/docs/scenarios/emails/) of a scenario can have a QR code, and it can bring files. Everybody gets
their own, so SIPHON knows who scanned a code and who opened a file.

The [agent](/docs/agents/updates/) must be version 0.12 or newer. A campaign with a QR code or an attachment does not start with
an older one, and the page of the campaign says so.

## A QR code in the email

In the editor of the email, click **QR code** under **Blocks**. It is a picture: move it and change its size like any other, but
keep it at least 120 pixels wide, so that phones can read it. Any other picture becomes one when you choose **A QR code with the
link** as its **Picture**.

In the HTML it is an `<img>` with the address `{{ qrcode }}`. Without an `<img>`, `{{ qrcode }}` in the text puts a picture there,
180 pixels wide. For programs that show no HTML it becomes the link.

An email can have a link, a QR code or both. The code leads to the same pages as the link.

**People scan with their phones,** which are often in none of the networks of the company. If only certain
[networks or countries](/docs/campaigns/visitors/#from-where-the-pages-can-be-opened) can open the pages, most of them do not
get there. SIPHON warns you before the start.

## Attachments

In the editor of the email, under **Attachments**: **Add an attachment**. Choose the kind of file and what it begins with: a letter, an
invoice, a notice with a QR code, a voucher or an almost empty page. **Add and design** opens it in an editor of its own. An email can have
up to five.

**Not every file can tell that somebody opened it.** That depends on the program, not on SIPHON:

| | Opened | Its link used, its QR code scanned |
|---|---|---|
| Word, Excel | As soon as somebody clicks **Enable Editing**. The protected view, in which Office opens files from emails, loads nothing | Yes |
| PowerPoint | Only after **Enable Editing** and **Enable Content**, so SIPHON sees few of them | Yes |
| Web page (HTML), drawing (SVG) | Right away: they open in the browser. Some mail servers hold such files back | Yes |
| PDF | No | Yes. It needs at least one of the two |
| Calendar invitation (ICS) | No | The link, which is always in it. It has no QR code |

So the number of those who opened a file is a lower limit. Whoever uses the link in a file or scans its code has opened it, and counts
so. Other programs than those of Microsoft can behave differently.

These can stand in the name and in every text: `{{ first_name }}`, `{{ last_name }}`, `{{ company.name }}` and the
[others of the email](/docs/scenarios/emails/). In a text, `{{ link }}` is the address of the pages. A calendar invitation has no design, only
a title, a text and a time that you choose, so many working days after the email, in the time zone of the engagement.

**Download a sample** makes the file as a made-up person gets it. Open it in the program that the client uses before you start a
campaign. To see what really arrives at SIPHON, use **Send me a test** in the campaign: what happens with the file appears there after a
moment.

### Design a file

The editor works like [that of the pages](/docs/scenarios/editor/), with sheets of paper in the middle. SIPHON makes the Word, Excel,
PowerPoint, PDF, HTML or SVG file from them, and you can change the kind of file later. Click a text twice to write in it.

**Blocks** at the left has what a file can have: headings and texts, links and buttons, the QR code, pictures, the logo of the company, tables,
columns, boxes, a new page, and ready-made parts such as a letterhead. Click one to put it behind what is selected, or drag it to its place.
What you want to use again, you keep with **Keep as a block**.

**Place** says where the selected part stands:

| | |
|---|---|
| **In the text** | Between the parts above and below it, at the left, in the middle or at the right |
| **At the left** or **At the right, with text beside it** | The text goes around it |
| **Anywhere on the page** | Where you drag it. It holds on to the margins and the middle of the page; with **Alt** it does not. **From the left** and **From above** take exact millimetres, and the arrow keys move it by one, with **Shift** by five |

**Style** has fonts, sizes, colours, borders and spaces, in points and millimetres. **Page** has the size of the paper, upright or sideways, its
margins and its colour, and the font of the whole file. A link becomes a button with **Looks like a button**, and a picture leads to the
pages with **Lead to the campaign**.

Some things depend on the kind of file:

- **Excel** keeps texts in rows and columns. The QR code and pictures can stand anywhere.
- **PowerPoint** makes a slide of every page.
- The fonts are Arial, Calibri, Times New Roman and Courier New, because every computer with Office has them.
- A table can have up to 26 columns.
- Word can break lines a little differently from the editor. Look at a sample before you start.

**To correct** says what would go wrong. A PDF with neither a link nor a QR code is an example: nobody would know whether it was opened.

### A file of your own

Choose **A file of your own** as the kind of file, and upload a Word, Excel or PowerPoint file, a PDF, a web page or an SVG drawing. SIPHON
makes a copy for everybody:

| | |
|---|---|
| `{{ first_name }}`, `{{ company.name }}` and the others | Type them where they should stand. Not in a PDF |
| `{{ link }}` | As the address of a link: select a text, insert a link and type `{{ link }}` as its address. In a text it becomes the address itself |
| `{{ qrcode }}` | On a line, in a cell or in a text box of its own. The QR code takes its place. Not in a PDF |

SIPHON adds what tells that somebody opened the file, where the program allows it. You need nothing for that. In a PDF it changes only
the links that lead to `{{ link }}`.

Files of your own and the pictures of the email can have up to 5 MB together. The finished email with all its attachments can have up to
10 MB, because many mail servers refuse larger ones. Every attachment has its own copy of the pictures in it. SIPHON checks this when
you save the email, replace a picture or import another email, and once more before a campaign starts.

### What the files do, and what they never do

A file from SIPHON loads one invisible picture from the agent, and opens a link when somebody clicks on it. It changes nothing on the
computer, starts nothing and reads nothing there.

That goes for files of your own, too. SIPHON refuses those that could do more: files with macros (`.docm`, `.xlsm`, `.pptm`), ActiveX
controls or files of other programs in them, workbooks and mail merges that load data from elsewhere, PDFs, web pages and drawings with
scripts, PDFs and web pages that open something by themselves, and everything that is protected with a password. Links, also those of
`HYPERLINK` formulas, may lead to the web, to an email address, to a telephone number or to a place in the file itself, and not to
programs, other files or folders in the network. The message says what to take out.

## In the results

- **QR code** says how many people scanned one, and **Attachments** how many opened each file and used its link. Both numbers lead to the
  people behind them, and the page of a person says when it was.
- Whoever comes to the pages through a file or a code also counts as **Clicked**.
- Mail servers and security programs open files to check them. What they do is marked and [left out](/docs/results/results/#what-is-left-out), as with
  links.
- The numbers are also in [saved files](/docs/results/save/), and in [AXIOM](/docs/axiom/import/) with a finding of their own.
