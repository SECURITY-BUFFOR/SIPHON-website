+++
title = 'Fields and passwords'
weight = 190
description = "What SIPHON stores of each answer, and how to test without collecting passwords."
+++

For each field you decide what happens with what people type:

| | |
|---|---|
| **Keep the answer** | It is stored. |
| **Only record that it was filled in** | The agent forgets the value at once. It reaches neither its disk nor SIPHON. |
| **Username** | It is stored, and names the account that a password belongs to. |
| **Password** | It is stored encrypted, for the review. |
| **Masked password** | Only its first and last character and its length are stored: see [below](/docs/scenarios/fields/#without-collecting-passwords). |
| **One-time code, only recorded** | As "Only record": the value is gone at once. |

A page that asks for a password needs a service, so that the report can say which access was at risk:
**··· → Edit details**.

## Without collecting passwords

Some companies do not want anybody to have their passwords, not even for a test. Open the page with the password and tick
**Do not collect passwords** under "Fields on this page". It counts for all passwords of this page. Of `Summer2024!` only
`S***!***11` is left: the first character, the last one, and how many there are. A password with fewer than 4 characters
becomes `******3`.

1. **In the browser** the script `js/form.js` shortens the password when the form is sent. The whole one never leaves the
   computer of the person.
2. **On the agent** everything that still arrives whole is shortened before the agent stores it or passes it on, for
   example from a browser without JavaScript.

The script is a file of the page like any other. Open it in **Code** and change what you like: its text, its name, or put
it into another script of the page. SIPHON changes nothing in it by itself. Two things to keep in mind:

- It has to send exactly this form: first character, `***`, last character, `***`, number of characters. The agent takes
  everything else for a whole password and shortens it again, and then the last character and the length are wrong.
- When the script does not work, nobody notices on the page, because the agent does its part. So walk through the page in
  **Preview** after each change: it says when a password left the browser whole.

Turn it on **before the campaign starts**. What people typed before stays as it came. The campaign says under "Ready to
start" whether whole passwords are collected, and names pages that still do. The agent has to be
[version 0.6 or newer](/docs/agents/updates/). If you turn it off, the script stays among the files, and the page no longer
uses it.

When you import a page or a scenario, its scripts are taken out, this one too. Tick the option again, or choose
**Use the script**. If the page brought its own `js/form.js`, SIPHON uses that one and tells you to look at it.
