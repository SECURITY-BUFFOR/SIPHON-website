+++
title = 'Certificates for the pages'
weight = 120
description = "Which certificate a campaign needs and how to upload it."
+++

Each HTTPS address needs a certificate that you upload, with its key: in the engagement under **Web addresses → Add
address**, or **Change** for an address that is there. Until then the agent serves nothing at it.

Upload PEM files. Intermediate certificates go under your own in the same file, and the key can be in it, too. SIPHON
refuses a certificate that has ended, is for another name or does not belong to the key. It takes one that no public
authority signed, but says so: browsers warn about it, except on computers that trust your authority. Which one to use:

- **Let's Encrypt** or another public authority: every browser trusts it. For Let's Encrypt, prove with a DNS record that
  the name is yours, on any machine:

  ```sh
  sudo certbot certonly --manual --preferred-challenges dns -d portal.example.com
  ```

  Upload `fullchain.pem` and `privkey.pem` from `/etc/letsencrypt/live/portal.example.com`. Everybody can read in public
  lists which names have such a certificate.
- **ADCS** of your client: the computers of the company trust it, other devices such as private phones do not. Make the request
  [as for SIPHON itself](/docs/setup/https/#replace-the-certificate), steps 1 to 3, with the name of the web address.
- **Only for trying it out**, one that signs itself. Every browser warns about it:

  ```sh
  openssl req -x509 -newkey rsa:3072 -nodes -days 30 -keyout portal.key -out portal.pem \
    -subj "/CN=portal.example.com" -addext "subjectAltName=DNS:portal.example.com"
  ```

SIPHON shows until when a certificate is valid, and a campaign says if that is before the engagement ends. It does not
renew uploaded certificates: upload the new one in time. The agent takes it without a break, also during a campaign.

Before version 0.7, SIPHON's own authority made certificates for web addresses. An address that has one keeps it, and
SIPHON renews it, until you upload another or change the host name.
