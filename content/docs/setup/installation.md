+++
title = 'Installation'
weight = 40
description = "Install SIPHON on a Linux server with Docker Compose."
+++

SIPHON runs with Docker Compose: the server with its web interface, and PostgreSQL.

You need

- a Linux machine with Docker 25 or newer and its Compose plugin, 2 CPU cores and 4 GB of memory;
- a name for SIPHON, for example `siphon.example.com`;
- HTTPS for that name: with the [proxy that comes with SIPHON](/docs/setup/https/#the-proxy-that-comes-with-siphon), with
  [your own](/docs/setup/https/#your-own-reverse-proxy) (Caddy, nginx, Traefik …), or, on one machine or in a closed
  network, with [local certificates](/docs/setup/https/#local-certificates).

Use a name and a machine that have nothing to do with your campaigns. Pages for a campaign are never
served from here, but by [agents](/docs/agents/set-up/).

## Install it

```sh
git clone https://github.com/SECURITY-BUFFOR/SIPHON.git siphon && cd siphon
deploy/install.sh --host siphon.example.com --proxy
```

The script asks for the first administrator, then does the rest: it makes secrets, builds the image,
starts everything and creates the account.

| Option | |
|---|---|
| `--port 127.0.0.1:8100` | Where SIPHON listens. Keep it on `127.0.0.1` when the proxy runs on the same machine. |
| `--image registry.example.com/siphon:1.0.0` | Use an image you built elsewhere instead of building one here. |
| `--proxy` | Set up the [HTTPS proxy](/docs/setup/https/#the-proxy-that-comes-with-siphon), too. Leave it out for your own. |
| `--local` | SIPHON answers HTTPS itself, see [Local certificates](/docs/setup/https/#local-certificates). No proxy is needed. |
| `--no-tls` | For trying SIPHON out without HTTPS. Never with real data. |

Without questions: set `SIPHON_ADMIN` and `SIPHON_PASSWORD` for the script.

**Then do two things at once:** store a copy of `deploy/app.env` in a safe place, and set up copying
of the backups to another machine. See [Backups](/docs/setup/backups/).

## What comes next

1. [HTTPS and certificates](/docs/setup/https/), if you did not use `--proxy`.
2. [Backups](/docs/setup/backups/): copy them to another machine.
3. [Your first campaign](/docs/first-campaign/).

## AXIOM

AXIOM can import the results of campaigns into its projects. [Import into AXIOM](/docs/axiom/import/) explains how to connect the two.
