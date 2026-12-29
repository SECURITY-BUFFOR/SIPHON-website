+++
title = 'HTTPS and certificates'
weight = 50
description = "The HTTPS proxy that comes with SIPHON, your own reverse proxy, or local certificates."
+++

SIPHON must be reached over HTTPS. There are three ways:

| | |
|---|---|
| [The proxy that comes with SIPHON](#the-proxy-that-comes-with-siphon) | The usual one. With your own certificate, or with Let's Encrypt |
| [Your own reverse proxy](#your-own-reverse-proxy) | If you have one already |
| [Local certificates](#local-certificates) | On one machine or in a closed network, without a proxy |

These certificates are for SIPHON itself. The pages of campaigns have [their own](/docs/agents/certificates/).

## The proxy that comes with SIPHON

```sh
deploy/install.sh --proxy
```

This also sets up [Caddy](https://caddyserver.com) in front of SIPHON, from the folder `deploy/proxy`. It
answers on the ports 80 and 443 of this machine, leads people from HTTP to HTTPS, and passes everything
on to SIPHON. SIPHON itself stays on `127.0.0.1:8100`. The script needs `openssl`.

| In `deploy/proxy` | |
|---|---|
| `certs/siphon.pem` | The certificate of SIPHON, followed by its chain |
| `certs/siphon.key` | The key for it, without a password |
| `authority/` | The authority of the example certificates |
| `.env` | Host names, ports, Let's Encrypt, AXIOM. `.env.example` explains each line. |

Git ignores all four. They are not in SIPHON's [backups](/docs/setup/backups/#what-you-need-to-keep) either, so keep a copy.

If the two files in `certs` are there before you run the script, it uses them. Otherwise it makes an
example: a small authority, and a certificate from it that is valid for one year. Browsers warn until they
trust `authority/authority.pem`; [Local certificates](/docs/setup/https/#local-certificates) says how to add an authority, and
why only on machines for testing.

To use other ports, or only one address of the machine, copy `.env.example` to `.env` and change `HTTP_PORT`,
`HTTPS_PORT` or `BIND` there before you run the script.

When people come over IPv6, SIPHON sees the address of Docker instead of theirs, so its limit for wrong passwords
counts them all together. To answer over IPv4 only, set `BIND` to the IPv4 address of the machine.

The proxy signs nobody in, so leave `REMOTE_USER_AUTH_ENABLED` off. It removes the header `Remote-User` from what
people send; another name in `REMOTE_USER_AUTH_HEADER` it would let through.

### Under another address

The proxy answers for SIPHON only under the name in `deploy/proxy/.env`: `SIPHON_HOST`, or `AXIOM_HOST` when it serves
AXIOM, too. Under the IP address of the machine, or any other name, a page says that this address is not allowed. It
does not tell which one is, and nothing of such a visit reaches SIPHON.

With `http://` the page opens at once. With `https://` browsers warn first. The proxy shows a certificate of its own
there, because the one of SIPHON would tell its name.

### Replace the certificate

The certificate can come from any authority. It must be for the host name of SIPHON, in PEM format. With
ADCS as the example:

1. Make a key and a request, in the folder `deploy/proxy`:

   ```sh
   openssl req -new -newkey rsa:3072 -nodes -keyout certs/new.key -out certs/new.csr \
     -subj "/CN=siphon.example.com" -addext "subjectAltName=DNS:siphon.example.com"
   ```

   To renew a certificate, use the key you have: `-key certs/siphon.key` instead of
   `-newkey rsa:3072 -nodes -keyout certs/new.key`. Agents then notice nothing. The key of an example is not
   an RSA key, so a template of ADCS may refuse it. Then make a new one.

2. Send `new.csr` to ADCS, with a template for web servers: on the page `https://<server>/certsrv`, or on
   Windows with `certreq -submit -attrib "CertificateTemplate:WebServer" new.csr siphon.cer`. Get the
   certificate and those of the authorities below the root as *Base 64 encoded*, and copy them to `certs`.

3. Put the certificate and its chain into one file, the certificate of SIPHON first, and check it. When you
   kept the key, it is `certs/siphon.key` here:

   ```sh
   cat certs/siphon.cer certs/issuing-authority.cer > certs/new.pem
   ./check-certs.sh certs/new.pem certs/new.key
   ```

4. Keep the old files, put the new ones in place, and start the proxy again. When you kept the key, leave out
   the second line:

   ```sh
   mv certs/siphon.pem certs/old.pem && mv certs/new.pem certs/siphon.pem
   mv certs/siphon.key certs/old.key && mv certs/new.key certs/siphon.key
   docker compose up -d --force-recreate --wait
   ```

5. If the key is another one than before, [tell the agents](/docs/agents/updates/#when-siphon-gets-another-certificate).

From a PFX file, these commands make the two files for step 3. If `openssl` says that something in it is unsupported, add
`-legacy`:

```sh
openssl pkcs12 -in certs/siphon.pfx -nocerts -nodes -out certs/new.key
openssl pkcs12 -in certs/siphon.pfx -clcerts -nokeys -out certs/new.pem
openssl pkcs12 -in certs/siphon.pfx -cacerts -nokeys >> certs/new.pem
```

To renew an example certificate, move `certs/siphon.pem` away, run `./example-certs.sh` and start the proxy again.
The script keeps the key, and never writes over a file.

If the proxy does not start, or browsers warn, `./check-certs.sh` says what is wrong with the files in `certs`: one is
missing, they do not belong together, the certificate is for another name or too old. The last two do not keep the
proxy from starting. It never makes a certificate of its own instead.

### Let's Encrypt

Set `SIPHON_LETSENCRYPT` in `deploy/proxy/.env` to your email address: before you run `install.sh`, or later, and then
run `docker compose up -d --wait` in `deploy/proxy`. Caddy gets the certificate and renews it. This only works if the name leads to this machine from the internet, on
the ports 80 and 443. Everybody can read in public lists which names have such a certificate.

Agents that were set up with another certificate need [one command](/docs/agents/updates/#when-siphon-gets-another-certificate)
after that. Later certificates from Let's Encrypt change nothing for them.

### Add it to an installation you have

1. In `deploy/proxy`: copy `.env.example` to `.env` and set `SIPHON_HOST`. Put your certificate into `certs`, or run
   `./example-certs.sh`.
2. In `deploy/app.env`: remove `LOCAL_TLS`, and set

   ```sh
   ALLOWED_HOSTS=siphon.example.com
   PUBLIC_URL=https://siphon.example.com
   SECURE_SSL_REDIRECT=true
   USE_X_FORWARDED_FOR=true
   ```

   In `deploy/.env`: `BIND_PORT=127.0.0.1:8100`.
3. End your old proxy. Then run `docker compose up -d --wait` in `deploy`, and after that in `deploy/proxy`.
4. Agents: if the address of SIPHON is the same as before, see
   [When SIPHON gets another certificate](/docs/agents/updates/#when-siphon-gets-another-certificate). An agent that knows SIPHON
   under another address has to be set up again: add a new agent in SIPHON and run its command with `--again` at the end.

### Update or stop it

`deploy/update.sh` updates SIPHON and leaves the proxy alone. For a new version of Caddy, in `deploy/proxy`:

```sh
docker compose pull && docker compose up -d --force-recreate --wait
```

Run the second command also when an update of SIPHON changed something in `deploy/proxy`. `docker compose down` there stops the proxy. Do that before `docker compose down` in `deploy`, because both use the
same network.

The same proxy can serve AXIOM, see [Import into AXIOM](/docs/axiom/import/#both-on-one-machine-behind-the-proxy).

## Your own reverse proxy

Forward everything to the port of SIPHON, `127.0.0.1:8100` if you chose no other, and pass on the client's address. Caddy does this by itself:

```caddyfile
siphon.example.com {
    reverse_proxy 127.0.0.1:8100
}
```

nginx:

```nginx
server {
    listen 443 ssl;
    server_name siphon.example.com;
    ssl_certificate     /etc/ssl/siphon.example.com.pem;
    ssl_certificate_key /etc/ssl/siphon.example.com.key;
    client_max_body_size 30m;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $remote_addr;
    location / {
        proxy_pass http://127.0.0.1:8100;
    }
    # Agents keep a WebSocket open.
    location /api/agent/ {
        proxy_pass http://127.0.0.1:8100;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_read_timeout 120s;
    }
}
```

nginx forgets the headers of the server block where a location sets its own, so they stand there
twice.

`$remote_addr`, not `$proxy_add_x_forwarded_for`: otherwise clients can make up their address and get
around the limit for sign-in attempts.

## Local certificates

```sh
deploy/install.sh --host localhost --local                          # everything on this machine
deploy/install.sh --host siphon.lan --local --port 0.0.0.0:8443     # for a closed network
```

SIPHON makes a certificate authority of its own and answers HTTPS with a certificate from it. It renews
that certificate by itself. The pages of campaigns need [certificates of their own](/docs/agents/certificates/).

Browsers warn about such certificates until they know the authority. To add it:

```sh
cd deploy && docker compose exec -T siphon siphon local-ca > local-ca.pem
```

- Firefox: Settings → Privacy & Security → View Certificates → Authorities → Import.
- Chrome and Chromium: `chrome://certificate-manager` → Custom → Import.
- For all programs on Debian and Ubuntu: copy it to `/usr/local/share/ca-certificates/siphon.crt` and
  run `sudo update-ca-certificates`.

The authority is called "Local authority" with a random number. **Add it only on machines you use for
testing:** whoever gets its key can imitate any website there. Remove it when you no longer need it.
