+++
title = 'Import into AXIOM'
weight = 360
description = "Connect SIPHON with AXIOM and import findings, numbers and scenarios into a report."
+++

With a plugin [AXIOM](https://github.com/SECURITY-BUFFOR/AXIOM) imports the results of campaigns from SIPHON.
Somebody opens a project there, chooses *SIPHON*, reads what the findings would say and imports those that
belong in the report, together with the numbers of the campaigns and how their scenarios went. The [tutorial](/docs/axiom/tutorial/) goes through all of it once,
with both programs on one computer.

## Set up

You need an administrator of SIPHON and access to the server of AXIOM. Update AXIOM first, with its
`deploy/update.sh`: older ones do not read the key that is in the plugin.

1. In SIPHON, open **AXIOM** in the menu for administrators and choose **Download the plugin**.
2. Copy the file to the server of AXIOM and unpack it in the folder of AXIOM:

   ```sh
   unzip siphon-for-axiom.zip -d plugins
   ```

   Now there is `plugins/siphon/plugin.toml`. If the server has no `unzip`: `apt install unzip`.
3. Name the plugin in `deploy/app.env` there. The line holds every plugin that is to run and replaces the list on the
   settings page of AXIOM, so keep the others that you use:

   ```sh
   ENABLED_PLUGINS=scanimport,mdexport,siphon
   ```

4. Start AXIOM again:

   ```sh
   cd deploy && docker compose up -d
   ```

That is all. As soon as somebody opens *SIPHON* in a project, the page in SIPHON says when AXIOM called.

For a report with the numbers of the campaigns, also choose **Download the design** on that page, and import the file in AXIOM under
**Designs**. It is a [finished report for phishing campaigns](https://axiom.securitybuffor.com/designs/#social-engineering), in English, with
the flow graph of each scenario and places for screenshots. You can use a design of your own as well,
[with fields for the numbers and scenarios](/docs/axiom/numbers/) or without.

AXIOM asks SIPHON, never the other way round. So the machine of AXIOM has to reach SIPHON at the address that the page
shows, which is `PUBLIC_URL` in `deploy/app.env` of SIPHON.

### What is in the file

`plugin.toml` holds three things that you otherwise had to set up by hand:

- **The address of SIPHON**, `url`. If the server of AXIOM reaches SIPHON at another one, change it. SIPHON must know the
  name in it: add it to `ALLOWED_HOSTS` in SIPHON's `deploy/app.env`, then run `docker compose up -d` in that folder.
- **A key**, `secret`. AXIOM signs with it what it asks. Whoever has it can ask SIPHON the same, so give the file to nobody
  else. SIPHON makes the key at the first download; later files have the same one, also for a second AXIOM.
- **The fingerprint of SIPHON's certificate**, `pin`, unless the certificate comes from a public authority. With it AXIOM
  trusts an example certificate, one from ADCS and [local certificates](/docs/setup/https/#local-certificates). It belongs to
  the key of the certificate: after a renewal with a new key, download the plugin again.

After a change in the file, run `docker compose restart axiom axiom-worker` in the folder `deploy` of AXIOM.

**If somebody else got the file**, choose **Remove key** on the page **AXIOM** in SIPHON. From then on the old file is
worth nothing. Download the plugin again and unpack it over the old one.

**A key of your own** goes into `deploy/app.env` of SIPHON, as `AXIOM_PLUGIN_SECRET`: 64 digits and letters from a to f, for
example from `openssl rand -hex 32`. Run `docker compose up -d` there before you download the plugin.

### After an update of SIPHON

Download the plugin again and unpack it over the old one (`unzip -o`). If you changed `url`, change it again. Then run
`docker compose restart axiom axiom-worker` in the folder `deploy` of AXIOM. The key stays the same.

If you use the design from SIPHON, download and import it again as well. AXIOM adds it beside the old one. Projects keep the
design that they have; you can choose the new one in the settings of a project.

### If you set it up in an earlier way

An earlier version of this page had you write `deploy/docker-compose.override.yml` for AXIOM, with a folder
`deploy/plugins`. That goes on working. To change to the way above:

1. Delete the file, or only the parts `environment` and `volumes` in it if it also has `networks` or `extra_hosts` that you
   need. As long as they are there, AXIOM reads the old folder and not the new one.
2. Delete `deploy/plugins` of AXIOM, unless you keep other plugins there: move those to `plugins`.
3. Follow the steps from the top. The key in SIPHON can stay as it is; the plugin brings it along.

### Both on one machine, behind the proxy

The [proxy of SIPHON](/docs/setup/https/#the-proxy-that-comes-with-siphon) can serve AXIOM, too. AXIOM then finds SIPHON under its usual address, and
the two stay in networks of their own.

1. Install AXIOM as its guide says, with `--host axiom.example.com` and without `--proxy`: only one proxy can have
   the ports 80 and 443. It stays on `127.0.0.1:8000`.
2. In `deploy/proxy/.env` of SIPHON:

   ```sh
   COMPOSE_FILE=docker-compose.yml:axiom.yml
   AXIOM_HOST=axiom.example.com
   ```

3. Put `axiom.pem`, with its chain, and `axiom.key` into `deploy/proxy/certs`, or let `./example-certs.sh` make them. For
   Let's Encrypt set `AXIOM_LETSENCRYPT` instead.
4. Run `docker compose up -d --wait` in `deploy/proxy`.

Then [set the plugin up](/docs/axiom/import/#set-up) as usual.

### Both on one machine, without the proxy

`localhost` in a container is the container itself, so AXIOM has to join the network of SIPHON. There SIPHON is called
`siphon`: add that name to `ALLOWED_HOSTS` of SIPHON, and use `https://siphon:8100/api/axiom` as `url` in `plugin.toml`, or
`http://siphon:8100/api/axiom` when SIPHON runs without local certificates. Joining the network takes a new file
`deploy/docker-compose.override.yml` of AXIOM:

```yaml
services:
  axiom:
    networks: [default, rendering, siphon]
networks:
  siphon:
    name: siphon_default
    external: true
```

### When no DNS server knows the name of SIPHON

As in a trial: tell the container of AXIOM, because the `/etc/hosts` of its machine does not help there. In a new file
`deploy/docker-compose.override.yml` of AXIOM:

```yaml
services:
  axiom:
    extra_hosts: ["siphon.example.com:192.0.2.10"]
```

## Use it

**Connect your account, once.** In SIPHON, open *Security* in your profile and choose *Connect with AXIOM*.
Type the code into the tab *SIPHON* of any project. It is valid for 10 minutes and works once. From then on
you see there the companies in which you have a role, as it is at that moment. As an administrator, too, you
see only those. You end the connection on either side.

**Import.** Choose an engagement and its campaigns, up to 12. SIPHON offers what there is to say:

| Tag | Finding | Offered when |
|---|---|---|
| `siphon:clicked` | Employees opened the link in a forged email | somebody opened it |
| `siphon:attachment` | Employees opened the attachment of a forged email | somebody opened one, or used its link or QR code |
| `siphon:service` | Employees gave their password for a service, one finding for each | somebody typed one; chosen only if one is real, or if nobody knows (yet) |
| `siphon:codes` | One-time codes were given to a forged page | somebody typed one |
| `siphon:reuse` | The same password is used for several services | it was real for two services of one person, and enough people gave a real one ([see below](/docs/axiom/import/#what-axiom-gets)) |
| `siphon:short` | Passwords are short | real ones have fewer than 12 characters, and enough people gave a real one |
| `siphon:data` | Employees gave internal information in a form | somebody sent a form without a password |
| `siphon:reporting` | Forged emails are reported late or not at all | the first password came before the first report, and reports are known |

- A person counts once, however many campaigns they were in. The table in each finding has a line for each
  campaign.
- Reports of a campaign are known when somebody entered one, or when SIPHON read all of the
  [mailbox](/docs/campaigns/reported-emails/) for it after its last password.
- A password is real when a reviewer decided so. While some wait for a decision, the finding says that its
  numbers can change.
- Passwords that were [not collected](/docs/scenarios/fields/#without-collecting-passwords) count like all others, but nobody can tell
  whether two of them are the same, so they are never part of `siphon:reuse`.
- SIPHON gives no rating. CVSS does not fit what people do. Set one in AXIOM, or in your template.
- Findings that are in the project already are marked and left out. SIPHON never changes a finding that
  exists: you may have edited it.
- If the design has [fields for them](/docs/axiom/numbers/), the numbers of the campaigns go into the report,
  too. When you import them again, they replace the ones that are there. All other fields stay as they are.

### The scenarios and their screenshots

If the design has the field [`siphon_scenarios`](/docs/axiom/numbers/), the page offers **Scenarios with their flow graph**.
For each scenario AXIOM gets the sender, the subject, the names of the attachments, the web address, the pages with their fields, and the rules between
them. The design from SIPHON draws the same graph from it as **Ways** in SIPHON, and lists what was stored of each field.
Campaigns that went the same way share one scenario.

Below the graph is a framed place for a screenshot of the email and of every page. SIPHON has no screenshots, so you put them
in: open the section **Course of the Campaign** in AXIOM, go to the scenario, and paste or drop the picture into the field
**Screenshot of the Email**, or **Screenshot** of a page. The text between the square brackets is the caption, for example
`![Sign-in page, version 1.2, approved on 3 March](…)`. To leave a place out, type `-`.

When you import the scenarios again, your pictures stay with the pages that they belong to. If a scenario or a page with a
picture would disappear, the plugin names it, and imports nothing of it until you choose to.

## What AXIOM gets

Whoever runs AXIOM can read everything that the plugin shows, and could ask SIPHON as any connected user. So
there is nothing about a single person in it:

- no names, email addresses, answers or passwords, not even their first and last characters;
- departments that have fewer than 5 people in one of the campaigns are put together;
- nothing about how long or how different passwords are, unless at least 5 people gave a real one, in each of
  the chosen campaigns in which somebody did. Otherwise the numbers with and without one campaign would say
  something about one person. A campaign in which only a few did can be left out.

What it does get: the names of companies, engagements, campaigns, services, larger departments and the
questions of forms, and the numbers. Of each scenario it gets the sender, the subject, the names of the attachments, the web address, the names of the
pages and the rules, with the departments, positions and texts that you wrote into them. What a rule compares a username with
is left out. A finding stays in AXIOM when its engagement is deleted in SIPHON.

The audit log of SIPHON notes who connected an account, and who created which finding in which project.

## When it does not work

The page **AXIOM** in SIPHON shows why the last request was refused, until one succeeds.

| In AXIOM | |
|---|---|
| There is no tab *SIPHON* | `docker compose logs axiom` says "ENABLED_PLUGINS names …" when AXIOM does not find the plugin or may not read it. Otherwise the name is missing in `ENABLED_PLUGINS`, or AXIOM was not started again with `docker compose up -d`. `docker compose restart` does not read `app.env` again. |
| "SIPHON cannot be reached" | AXIOM gets no answer from the address in `plugin.toml`. The log of AXIOM says why: `docker compose logs axiom`. If it is about the certificate, download the plugin again: SIPHON may have a new one. If `plugin.toml` has no line `pin` although the certificate is not from a public authority, SIPHON could not open its own address when you downloaded the file: its log says why. |
| "SIPHON is not set up for this AXIOM yet" | There is no key in SIPHON. Download the plugin again. |
| "SIPHON does not know this AXIOM" | The key is another one. Download the plugin again and unpack it over the old one. If that does not help, update AXIOM: an old one does not read the key in the file. |
| "The clock of AXIOM is …" | Requests are valid for 5 minutes. Let both servers set their clocks by themselves (NTP). |
| "This AXIOM is too old" | Update AXIOM. |
