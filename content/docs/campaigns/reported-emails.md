+++
title = 'Reported emails'
weight = 260
description = "Let SIPHON count who reported the email, from a mailbox of the client."
+++

Many companies have a mailbox to which staff forward suspicious emails. SIPHON can read it and count by itself who
reported the email of a campaign. **Senders → Mailbox for reported emails → Set up the mailbox**, one for each company.

SIPHON opens the folder for reading only. It marks, moves and deletes nothing, opens no link and loads no picture. It
keeps who reported when, and nothing of any other email. It reads every 2 minutes, and only while an engagement with a
started campaign is running. After the end, enter what is missing [by hand or from files](/docs/results/reports/).

**Agree on this with the client first:**

- SIPHON may read this mailbox during the engagement. It holds emails of people who are not part of the campaign.
- Staff keep the link when they report: forwarding an email is enough, a picture of it is not.
- Nobody empties the folder within minutes. If reported emails are moved to another folder, enter that one.
- If filters or the team for incidents delete the links in reported emails, enter the reports from files or by hand.
- The server on which SIPHON runs must reach the mail server, usually on port 993.

**Check now** signs in and looks at up to 200 emails of the last 7 days. It enters nothing. To try everything out,
send yourself a test email from the campaign, forward it to the mailbox and check: SIPHON says how many test emails it
recognised.

If the mailbox cannot be read, its page says why, the campaign shows since when no reports are counted, and operators
get a notification. Later SIPHON goes on where it was. Only an email that the mail server does not hand over twice,
although it does so with later ones, is left out. The mailbox and the campaign say how many those are: look into the
mailbox and enter by hand what was a report.

## At Microsoft 365

Microsoft 365 takes no passwords for mailboxes. The client's administrator registers SIPHON as an app and gives it
access to this one mailbox:

1. In the **Microsoft Entra admin center**: **App registrations → New registration**. Only accounts of this
   organization, no redirect address.
2. In the new app: **API permissions → Add a permission → APIs my organization uses → Office 365 Exchange Online →
   Application permissions → IMAP.AccessAsApp**. Then **Grant admin consent**.
3. **Certificates & secrets → New client secret**. It can end soon after the engagement. Copy its **Value** at once: it
   is shown only this time.
4. In **Enterprise applications**, open the same app and copy its **Object ID**. The one under *App registrations* is
   another one and does not work here.
5. In **Exchange Online PowerShell**:

   ```powershell
   Connect-ExchangeOnline
   New-ServicePrincipal -AppId <Application (client) ID> -ObjectId <Object ID from step 4> -DisplayName SIPHON
   Add-MailboxPermission -Identity phishing@example.com -User <Object ID from step 4> -AccessRights FullAccess
   Set-CASMailbox -Identity phishing@example.com -ImapEnabled $true
   ```

In SIPHON choose **Microsoft 365** and enter the address of the mailbox, the **Directory (tenant) ID**, the
**Application (client) ID** and the value of the secret. It can take a while until Microsoft lets the app in.

Microsoft asks for full access to the mailbox for this, although SIPHON only reads. The app reaches no other mailbox. After the engagement the administrator deletes the app, and you remove the mailbox in SIPHON.

This was tested against a stand-in and not yet with a real tenant. Try **Check now** some days before the campaign.

National clouds have other addresses: `MICROSOFT_LOGIN_URL` and `MICROSOFT_MAIL_HOST` in `deploy/app.env`.
