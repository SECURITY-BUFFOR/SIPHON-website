+++
title = 'Your first campaign'
weight = 20
description = "The whole way once, from an empty SIPHON to the results, with yourself as the only recipient."
+++

This goes the whole way once, with yourself as the only recipient. You need a SIPHON that is
[installed](/docs/setup/installation/), an administrator's account, and an account for sending email.

## 1. Set up an agent

1. Open the menu with your initials and choose **Switch on administrator mode**.
2. Open **Agents → New agent**. SIPHON shows a command.
3. Run it on the machine that is to serve the pages, then start the agent there with `sudo siphon-agent run`.

The agent is shown as online. [Set up an agent](/docs/agents/set-up/) explains what it needs.

## 2. Add the company

1. Open **Companies → New company** and enter its name.
2. On the tab **Members**, add yourself and choose **Operator** and **Reviewer**. Administrators have no access to a
   company by themselves. As a reviewer you need a second factor: set it up under **Security and sign-in** in the menu with your
   initials.
3. On the tab **Settings**, add the logo and the colour, if you want them on the pages and in the emails.
4. On the tab **Services**, add what the sign-in page imitates, such as the VPN.
5. On the tab **People**, make a list and add your own address.
6. On the tab **Senders**, add the mail server and the address that people see. **Check the sign-in** tries it.

## 3. Write down the authorization

Open the tab **Engagements** and create one. Until these five things are there, no campaign can start:

- the **domains** to which emails may go;
- the **first and last day**;
- the **approver** at the client, with role and contact;
- the **signed authorization**, as a file;
- an **emergency contact**.

[Companies and engagements](/docs/campaigns/engagements/) says more about them.

## 4. Choose where the pages are

In the engagement, under **Web addresses**, choose **Add address**: the agent, a host name that leads to it, a port, and the
[certificate](/docs/agents/certificates/). **Test page** opens it.

## 5. Make the campaign

1. In the engagement choose **New campaign** and take the example from the library: a questionnaire, a sign-in page and an
   explanation, with the email that leads there.
2. Choose people, sender, web address and schedule. **Before it can start** lists what is missing.
3. **Send me a test** sends the email to yourself. Open its link and walk through the pages. Nothing of that is counted.

## 6. Start it and look at the results

Choose **Start**. Open the email, answer the questions and type an invented password. The page of the campaign shows each
step a moment later.

Under **Review** you decide whether the password was real. After that, save the results as an
[Excel file](/docs/results/save/) or [import them into AXIOM](/docs/axiom/import/).

At the end choose **Finish campaign**. Its links then show what everybody without a link sees, and the results stay.
