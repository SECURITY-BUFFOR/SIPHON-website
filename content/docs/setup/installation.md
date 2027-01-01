+++
title = 'Installation'
weight = 40
description = "Install SIPHON on a Linux server with Docker Compose."
+++

SIPHON runs with Docker Compose: the server with its web interface, and PostgreSQL.

You need

- a Linux machine with 2 CPU cores and 4 GB of memory;
- Docker 25 or newer with its Compose and buildx plugins, see [Docker](#docker);
- a name for SIPHON, for example `siphon.example.com`;
- HTTPS for that name: with the [proxy that comes with SIPHON](/docs/setup/https/#the-proxy-that-comes-with-siphon), with
  [your own](/docs/setup/https/#your-own-reverse-proxy) (Caddy, nginx, Traefik …), or, on one machine or in a closed
  network, with [local certificates](/docs/setup/https/#local-certificates).

Use a name and a machine that have nothing to do with your campaigns. Pages for a campaign are never
served from here, but by [agents](/docs/agents/set-up/).

## Install it

```sh
git clone https://github.com/SECURITY-BUFFOR/SIPHON.git siphon && cd siphon
deploy/install.sh --proxy
```

The script asks for the name under which people open SIPHON and for the first administrator, then does the rest: it makes secrets, builds the image,
starts everything and creates the account.

| Option | |
|---|---|
| `--host siphon.your-company.com` | The name under which people open SIPHON, instead of being asked for it. Only the name, without `https://`, port and path. |
| `--port 127.0.0.1:8100` | Where SIPHON listens. Keep it on `127.0.0.1` when the proxy runs on the same machine. |
| `--image ghcr.io/security-buffor/siphon:0.12.0` | Use a [ready-made image](https://github.com/SECURITY-BUFFOR/SIPHON/releases) or one of your own instead of building it here. |
| `--proxy` | Set up the [HTTPS proxy](/docs/setup/https/#the-proxy-that-comes-with-siphon), too. Leave it out for your own. |
| `--local` | SIPHON answers HTTPS itself, see [Local certificates](/docs/setup/https/#local-certificates). No proxy is needed. |
| `--no-tls` | For trying SIPHON out without HTTPS. Never with real data. |

Instead of cloning the repository, you can unpack the archive of a [release](https://github.com/SECURITY-BUFFOR/SIPHON/releases),
`siphon-<version>-deploy.tar.gz`. Its installer takes the image of that version.

For a second SIPHON on the same machine, give it a name and a port of its own:
`COMPOSE_PROJECT_NAME=siphon2 deploy/install.sh --port 127.0.0.1:8101`.

Without questions: pass `--host`, and set `SIPHON_ADMIN` and `SIPHON_PASSWORD` for the script.

**Then do two things at once:** store a copy of `deploy/app.env` in a safe place, and set up copying
of the backups to another machine. See [Backups](/docs/setup/backups/).

## Docker

The packages of Debian and Ubuntu are often too old or lack a plugin. Debian 12, for example, has Docker 20.10 without
`buildx`. The script checks this before it does anything. When you run it as root, it offers to install Docker's own
packages in place of them. You can do that yourself, too:

```sh
curl -fsSL https://get.docker.com | sudo sh
```

Containers that run on the machine stop meanwhile. Images and volumes stay.

## The name

Every computer that opens SIPHON, and every agent, has to find the server under its name. Add the name to your DNS. To try
SIPHON out, a line in the hosts file of your computer is enough (`/etc/hosts`, or
`C:\Windows\System32\drivers\etc\hosts`):

```text
192.0.2.10 siphon.your-company.com
```

## What comes next

1. [HTTPS and certificates](/docs/setup/https/), if you did not use `--proxy`.
2. [Backups](/docs/setup/backups/): copy them to another machine.
3. [Your first campaign](/docs/first-campaign/).

## AXIOM

AXIOM can import the results of campaigns into its projects. [Import into AXIOM](/docs/axiom/import/) explains how to connect the two.
