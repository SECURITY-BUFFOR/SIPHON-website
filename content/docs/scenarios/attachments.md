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

In the editor of the email, under **Attachments**: **Add an attachment**. Choose the kind of file, write its heading and text, and
say what its link is called and whether it shows a QR code and the logo of the company. An email can have up to five.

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

These can stand in the name, the heading and the text: `{{ first_name }}`, `{{ last_name }}`, `{{ company.name }}` and the
[others of the email](/docs/scenarios/emails/). In the text, `{{ link }}` is the address of the pages. A calendar invitation is for a time
that you choose, so many working days after the email, in the time zone of the engagement.

**Download a sample** makes the file as a made-up person gets it. Open it in the program that the client uses before you start a
campaign. To see what really arrives at SIPHON, use **Send me a test** in the campaign: what happens with the file appears there after a
moment.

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

Files of your own and the pictures of the email can have up to 5 MB together.

### What the files do, and what they never do

A file from SIPHON loads one invisible picture from the agent, and opens a link when somebody clicks on it. It changes nothing on the
computer, starts nothing and reads nothing there.

That goes for files of your own, too. SIPHON refuses those that could do more: files with macros (`.docm`, `.xlsm`, `.pptm`), ActiveX
controls or files of other programs in them, workbooks that load data from elsewhere, PDFs and web pages with scripts, and everything that
is protected with a password. The message says what to take out.

## In the results

- **QR code** says how many people scanned one, and **Attachments** how many opened each file and used its link. Both numbers lead to the
  people behind them, and the page of a person says when it was.
- Whoever comes to the pages through a file or a code also counts as **Clicked**.
- Mail servers and security programs open files to check them. What they do is marked and [left out](/docs/results/results/#what-is-left-out), as with
  links.
- The numbers are also in [saved files](/docs/results/save/), and in [AXIOM](/docs/axiom/import/) with a finding of their own.
