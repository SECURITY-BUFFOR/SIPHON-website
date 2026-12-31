+++
title = 'Who can see the pages'
weight = 280
description = "What people without a link see, and from which networks and countries the pages open."
+++

Only people with a link see the pages of a campaign. You can also say from where they have to come, and
what everybody else gets to see.

## What everybody without a link sees

In an engagement, at a web address: **Change → Everybody without a link sees**

| | |
|---|---|
| Not found | A plain page that says so, or [the one that you write](/docs/campaigns/visitors/#your-own-page) |
| A page of a scenario | The first page of a [scenario](/docs/scenarios/pages/), if it has no form. Placeholders for a person stay empty |
| Another website | People are led there |
| Custom answer | [The status, headers and content](/docs/campaigns/visitors/#a-custom-answer) that you choose |

The same answer comes for a mistyped link, for one that has ended, and to somebody who may not open the
pages from where they are. Nobody can tell from it which of these it was.

### Your own page

With **Not found** chosen, **Change the page** opens its HTML. The CSS stands in `<style>`, and **Preview** shows the
result. The status stays 404. Pictures have to be in the page as `data:` addresses, because the agent serves no files
to somebody without a link. **Back to the usual page** undoes everything.

### A custom answer

- **Status:** 200 to 599. An answer with 204, 205 or 304 has no content.
- **Headers:** up to 50, and only these are sent. The usual ones are there to begin with. The agent itself writes the date, the
  length and what the connection needs.
- **Content:** up to 256 KB of text, sent as it is. For anything but HTML, change `Content-Type`.

The agent must be [version 0.7 or newer](/docs/agents/updates/). An older one shows "Not found", and the web address says so.

Neither of the two can have fields: nobody without a link should be able to type anything there. Placeholders for a
person stay empty on your own page. In a custom answer they stay as they are.

## From where the pages can be opened

In an engagement: **Who can open the pages → Change visitors**

- **Networks:** addresses such as `192.0.2.0/24` or `2001:db8::/32`, one on each line. Ask your client for
  the addresses their people go online with.
- **Countries**

One match is enough. If both are empty, everybody with a link can open the pages. A visit from anywhere else
is recorded, and what somebody types there is not even read. Your own test links work from everywhere.

**Try an address** says whether people can open the pages from there.

Think of phones and home offices before you set a rule: they are in other networks than the office. Whoever scans a
[QR code](/docs/scenarios/attachments/) does it with a phone, so with such a rule SIPHON warns before a campaign that has one.
Countries are not exact. Some addresses are listed in the wrong country, and a VPN moves people elsewhere.

The agent has to see people's own addresses. Behind a load balancer or another proxy everybody seems to come
from there, so a rule lets in all of them or nobody. The same can happen [in a container](/docs/agents/set-up/#in-a-container).

A change reaches a connected agent within seconds. An agent that cannot check the rule serves nothing at the
address except test links, and the address says why. A stop never waits for any of this.

## Country data

SIPHON looks up countries in a file of its own. No address is sent to anybody, and it works without the
internet. Agents get only the ranges of addresses that are allowed.

SIPHON brings the data of [DB-IP](https://db-ip.com) along, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). New data comes out every month. An
administrator uploads it under **Country data**:

- [IP to Country Lite](https://db-ip.com/db/download/ip-to-country-lite) of DB-IP in the format MMDB, or
- GeoLite2 Country of MaxMind.

An uploaded file is part of the [backups](/docs/setup/backups/). If it lacks a country that an engagement names, nobody
gets in from there, and the web addresses of that engagement say so.

## Wrong links

At every web address SIPHON shows how many links were opened that nobody was given, counted since the
agent was started. After more than ten different ones from one address within a minute, somebody is
probably trying links out. The operators of the company get a hint then, once a day for each address.
Links cannot be guessed: each one contains a random number of 128 bits.

Whoever has no valid link gets 60 answers a minute. People with a link are not slowed down by that, even if
they come from the same address, and what their browsers ask for by themselves does not use up the 60.

## What protects the pages by itself

- What people type goes only to the agent. Neither a form nor a script that you put back can send it to
  another website. A script could still open another website, so read it before you put it back.
- Other websites cannot show the pages in a frame.
- One address can hold at most half of the agent's connections, so there is room for others. When all places
  are taken, connections on which nobody asks for anything make room for new visitors.
- Search engines are told not to list the pages, and other websites do not learn the link.
