+++
title = 'Development'
weight = 400
description = "Build SIPHON, run it on your own machine and run its tests."
+++

Needs stable Rust, 1.89 or newer, Node.js 22 or newer and Docker.

```sh
git clone https://github.com/SECURITY-BUFFOR/SIPHON.git siphon && cd siphon
scripts/dev.sh siphon user create --username admin --superuser    # the first account
scripts/dev.sh                                                    # https://localhost:8100
scripts/dev.sh agent '<command from Agents → New agent>'          # an agent on the same machine
```

`scripts/dev.sh` starts a PostgreSQL in Docker, writes `deploy/dev.env` with new secrets the first time, builds the web
app and runs the server. `scripts/dev.sh --web` builds the web app again.

## Tests

| Script | |
|---|---|
| `scripts/test.sh` | Formatting, clippy and all Rust tests, with a database of their own |
| `scripts/e2e.sh` | The web app in a browser. Needs Chromium |
| `scripts/install-test.sh` | Installs, updates, backs up and restores SIPHON and sets up agents, in throwaway containers. `scripts/install-test.sh checks` needs no Docker and takes seconds |
| `cargo deny check` | Libraries with known holes, their licences and sources, as in `deny.toml`. GitHub runs it for every release and once a week |

Do not run the last two at the same time: Chromium drops its connections when a container starts.

## Release

Raise `version` in `Cargo.toml` before you push to `main`. Servers compare it with their own once a day; without a higher
number nobody is told about the update.

Say in `CHANGELOG.md` what is new, under that version. The rest happens by itself: when `main` has a higher version than the
last release, GitHub runs the tests, builds the images for amd64 and arm64, puts them on `ghcr.io/security-buffor` and makes a
release with a tag, the agents and what the installer needs. It stops when a test fails or the changelog does not mention the version.

## Layout

| Folder | |
|---|---|
| `crates/siphon` | The server and its commands |
| `crates/siphon-agent` | The agent |
| `crates/siphon-protocol` | What server and agent say to each other |
| `crates/siphon-core` | What SIPHON does: scenarios, campaigns, sending, results, the plugin for AXIOM |
| `crates/siphon-http` | The HTTP API |
| `crates/siphon-db`, `migrations` | The database |
| `crates/siphon-config`, `crates/siphon-crypto` | Settings and encryption |
| `web` | The web app, in Vue, and its browser tests |
| `deploy` | Installation, update and the HTTPS proxy |

Parts of SIPHON come from [AXIOM](https://github.com/SECURITY-BUFFOR/AXIOM). `scripts/from-axiom.md` lists them.
