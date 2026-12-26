+++
title = 'Companies and engagements'
weight = 230
description = "The client, the authorization and the scope that SIPHON enforces."
+++

## The company

A company is the client whose staff is tested. Its tabs hold everything that belongs to it:

| Tab | |
|---|---|
| Engagements | The authorized tests and their campaigns |
| Results | [Several campaigns side by side](/docs/results/compare/) |
| Scenarios | [Pages and emails](/docs/scenarios/pages/) for this client |
| People | [Lists of recipients](/docs/campaigns/people/) |
| Senders | [Mail servers](/docs/campaigns/senders/) and the [mailbox for reported emails](/docs/campaigns/reported-emails/) |
| Services | What sign-in pages imitate, with the pattern of usernames and the shortest password. That helps to tell real passwords from invented ones |
| Members | [Who may do what](/docs/setup/users/#roles-in-a-company) |
| Settings | Name, logo, colour, time zone, and the address to which staff report emails |

**Members** and **Settings** are for administrators.

## The engagement

An engagement is one authorized test. It is **not ready** until it has

- the email domains that the client allows;
- the first and the last day;
- who at the client approved it, with role and contact;
- the file with the signed authorization;
- an emergency contact.

SIPHON enforces the scope when people are chosen, when a campaign starts and again right before each email. Outside of the
dates nothing is sent and no agent serves a page. Subdomains are domains of their own: enter `it.example.com` as well if its
people take part.

**Change scope** adds domains or days only together with a new signed authorization. Narrowing it needs none.

## Stop everything

The button at the top of the engagement stops all its emails and closes all its pages. Everybody with a role in the company
can press it. The page says when an agent has not confirmed the stop yet, and how to stop it by hand. Only an operator can
**resume**, with a reason, and each campaign then waits until somebody continues it.
