+++
title = 'Import into AXIOM'
weight = 360
description = "Connect SIPHON with AXIOM and import findings and numbers into a report."
+++

With a plugin [AXIOM](https://github.com/SECURITY-BUFFOR/AXIOM) imports the results of campaigns from SIPHON.
Somebody opens a project there, chooses *SIPHON*, reads what the findings would say and imports those that
belong in the report, together with the numbers of the campaigns. The [tutorial](/docs/axiom/tutorial/) goes through all of it once,
with both programs on one computer.

## Set up

You need an administrator of SIPHON and access to the server of AXIOM. AXIOM must be newer than 1.0.0:
that version signs only a part of each request, and SIPHON refuses it.

1. In SIPHON, open **AXIOM** in the menu for administrators and download the plugin.
2. Unpack it on the server of AXIOM. For an AXIOM that `deploy/install.sh` set up:

   ```sh
   cd axiom/deploy && mkdir -p plugins && unzip siphon-for-axiom.zip -d plugins
   ```

   Then tell AXIOM about this folder, in a new file `deploy/docker-compose.override.yml`:

   ```yaml
   services:
     axiom:
       environment:
         PLUGIN_DIRS: /app/plugins,/plugins
       volumes:
         - ./plugins:/plugins:ro
     axiom-worker:
       environment:
         PLUGIN_DIRS: /app/plugins,/plugins
       volumes:
         - ./plugins:/plugins:ro
   ```

3. Switch it on, restart AXIOM and let it print the key of the plugin:

   ```sh
   docker compose up -d
   docker compose exec axiom axiom plugin enable siphon
   docker compose restart axiom axiom-worker
   docker compose exec axiom axiom plugin secret siphon
   ```

4. Save the key in SIPHON, on the same page. As soon as somebody opens *SIPHON* in a project, the page
   says when AXIOM called.

**The address.** The plugin asks SIPHON at the address from `PUBLIC_URL`. If the server of AXIOM reaches
SIPHON at another one, change `url` in `plugins/siphon/plugin.toml` and restart AXIOM. SIPHON must know
the name in it: add it to `ALLOWED_HOSTS` in SIPHON's `deploy/app.env`, then run `docker compose up -d` in
that folder.

**On two machines**, each behind a proxy, go on [below](/docs/axiom/import/#on-two-machines).

**SIPHON with [local certificates](/docs/setup/https/#local-certificates).** AXIOM must know the authority of SIPHON.
In SIPHON's folder `deploy`, `docker compose exec -T siphon siphon local-ca > siphon-ca.pem` writes it into a
file. Put that file beside `docker-compose.override.yml`.

**Both on one machine, in Docker.** With the proxy that comes with SIPHON, go on
[below](/docs/axiom/import/#both-on-one-machine-behind-the-proxy). Without it: `localhost` in a container is the container itself, so
AXIOM has to join the network of SIPHON. There SIPHON is called `siphon`: add that name to `ALLOWED_HOSTS`, and use
`https://siphon:8100/api/axiom` as the address, or `http://siphon:8100/api/axiom` when SIPHON runs without local
certificates.

This is the whole `docker-compose.override.yml` for both cases together. Without local certificates leave out
the three lines with `SSL_CERT` and `siphon-ca.pem`, and on different machines everything with `networks`:

```yaml
services:
  axiom:
    environment:
      PLUGIN_DIRS: /app/plugins,/plugins
      SSL_CERT_FILE: /siphon-ca.pem
      SSL_CERT_DIR: /etc/ssl/certs
    volumes:
      - ./plugins:/plugins:ro
      - ./siphon-ca.pem:/siphon-ca.pem:ro
    networks: [default, rendering, siphon]
  axiom-worker:
    environment:
      PLUGIN_DIRS: /app/plugins,/plugins
    volumes:
      - ./plugins:/plugins:ro
networks:
  siphon:
    name: siphon_default
    external: true
```

`SSL_CERT_DIR` keeps the usual authorities: with `SSL_CERT_FILE` alone AXIOM would forget them. After a change,
run `docker compose up -d`; after one in `plugin.toml`, `docker compose restart axiom axiom-worker`.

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

The address in the plugin stays as it is. Unless the certificate of SIPHON comes from a public authority, go on
[here](/docs/axiom/import/#when-the-certificate-of-siphon-is-not-from-a-public-authority).

### On two machines

SIPHON and AXIOM each have a proxy and a certificate of their own: `deploy/install.sh --proxy` sets them up in both. The
address in the plugin stays as it is. AXIOM asks SIPHON, never the other way round, so only this has to work:

- The machine of AXIOM reaches SIPHON under its name, on port 443.
- AXIOM trusts the certificate of SIPHON. Unless it comes from a public authority, go on
  [here](/docs/axiom/import/#when-the-certificate-of-siphon-is-not-from-a-public-authority).

If no DNS server knows the name yet, as in a trial, tell the container of AXIOM. Its machine's own `/etc/hosts` does not
help there. In `docker-compose.override.yml` of AXIOM, under `axiom:`

```yaml
    extra_hosts: ["siphon.example.com:192.0.2.10"]
```

### When the certificate of SIPHON is not from a public authority

AXIOM has to know the authority. Copy its certificate from SIPHON into the folder `deploy` of AXIOM, as `siphon-ca.pem`:
for an example `deploy/proxy/authority/authority.pem`, for ADCS the certificate of the root in Base 64. On two machines
the examples come from two different authorities, and AXIOM needs the one of SIPHON. Never copy a file that ends in
`.key`. Then this is the whole `docker-compose.override.yml` there:

```yaml
services:
  axiom:
    environment:
      PLUGIN_DIRS: /app/plugins,/plugins
      SSL_CERT_FILE: /siphon-ca.pem
      SSL_CERT_DIR: /etc/ssl/certs
    volumes:
      - ./plugins:/plugins:ro
      - ./siphon-ca.pem:/siphon-ca.pem:ro
  axiom-worker:
    environment:
      PLUGIN_DIRS: /app/plugins,/plugins
    volumes:
      - ./plugins:/plugins:ro
```

`SSL_CERT_DIR` keeps all other authorities that AXIOM trusts. Then run `docker compose up -d` in the folder `deploy` of
AXIOM.

### After an update of SIPHON

Download the plugin again and unpack it over the old one. If you changed `url`,
change it again. Then restart AXIOM. The key stays the same.

## Use it

**Connect your account, once.** In SIPHON, open *Security* in your profile and choose *Connect with AXIOM*.
Type the code into the tab *SIPHON* of any project. It is valid for 10 minutes and works once. From then on
you see there the companies in which you have a role, as it is at that moment. As an administrator, too, you
see only those. You end the connection on either side.

**Import.** Choose an engagement and its campaigns, up to 12. SIPHON offers what there is to say:

| Tag | Finding | Offered when |
|---|---|---|
| `siphon:clicked` | Employees opened the link in a forged email | somebody opened it |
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

## What AXIOM gets

Whoever runs AXIOM can read everything that the plugin shows, and could ask SIPHON as any connected user. So
there is nothing about a single person in it:

- no names, email addresses, answers or passwords, not even their first and last characters;
- departments that have fewer than 5 people in one of the campaigns are put together;
- nothing about how long or how different passwords are, unless at least 5 people gave a real one, in each of
  the chosen campaigns in which somebody did. Otherwise the numbers with and without one campaign would say
  something about one person. A campaign in which only a few did can be left out.

What it does get: the names of companies, engagements, campaigns, services, larger departments and the
questions of forms, and the numbers. A finding stays in AXIOM when its engagement is deleted in SIPHON.

The audit log of SIPHON notes who connected an account, and who created which finding in which project.

## When it does not work

The page **AXIOM** in SIPHON shows why the last request was refused, until one succeeds.

| In AXIOM | |
|---|---|
| "SIPHON cannot be reached" | AXIOM gets no answer from the address in `plugin.toml`. The log of AXIOM says why: `docker compose logs axiom`. With local certificates, AXIOM must know the authority. |
| "SIPHON is not set up for this AXIOM yet" | There is no key in SIPHON. |
| "SIPHON does not know this AXIOM" | The key is another one. It changes when the `SECRET_KEY` of AXIOM changes. |
| "The clock of AXIOM is …" | Requests are valid for 5 minutes. Let both servers set their clocks by themselves (NTP). |
| "This AXIOM is too old" | Update AXIOM. |
