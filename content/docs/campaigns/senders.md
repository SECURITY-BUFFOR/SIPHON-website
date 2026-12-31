+++
title = 'Senders and headers'
weight = 250
description = "The mail server of a campaign, the engagement header and headers of your own."
+++

A **sender** is a mail server with the name and the address that people see. Ask the client for one: their own
relay, or an account at a provider that delivers to them.

| | |
|---|---|
| **Encryption** | STARTTLS, usually on port 587, or TLS from the start, usually on port 465. If the server does not offer what you chose, nothing is sent. |
| **Certificate of an authority** | Only if the client's own authority made the certificate of the mail server. |
| **Emails per minute** | As fast as a campaign may send. Ask the client what their server and filters bear. |

**··· → Check the sign-in** connects and signs in without sending anything. The password is stored encrypted
and never shown again. When you change the server, its port or the certificate of the authority, or switch the encryption off,
type it once more: otherwise somebody else could have it sent to a server of their own.

Emails often end in a spam filter. Agree with the client on what they allow: the address of the mail server, the
domain of the sender, or the [engagement header](/docs/campaigns/senders/#headers).

## Headers

Operators choose which extra headers the emails carry. A change counts from the next email on, also while a campaign
runs. **Send me a test** shows what really arrives.

**The engagement header** is how the client recognises the emails of an engagement, in a rule of their mail filter or when
somebody reports one. At first it is `X-Engagement` with a random value. On the page of the engagement, **Change header**
gives it another name or value, for example the one for which the client has a rule already, or takes it off.

- Tell the client before you change it, if a rule of theirs uses it.
- Without it, SIPHON recognises a reported email only while its link is still in it.
- Reports of emails that left before a change are still recognised by the header they had.

**Headers of a sender** are in every email from there, such as `Reply-To`, `X-Mailer` or `Importance`: **Senders → ··· →
Change → Add header**. A sender can have up to 30. Their values are the same for everybody, so placeholders such as
`{{ first_name }}` do not work in them. If the engagement header has the same name, it takes the place of the one here.

These are not in the list:

| | |
|---|---|
| `From` | The name and the address of the sender |
| `Subject` | In the email of the scenario |
| `To`, `Cc`, `Bcc` | Everybody gets an email of their own |
| `Date`, `Message-ID`, `MIME-Version`, `Content-…` | SIPHON writes them, different for each email |
| `Received`, `Return-Path`, `DKIM-Signature` and the like | Mail servers write them on the way |
