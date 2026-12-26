+++
title = 'Tutorial: campaign to report'
weight = 370
description = "From a campaign to a finished PDF, with both programs on one computer."
+++

This connects a SIPHON and an AXIOM on one computer, imports the results of a campaign and ends with a PDF. It takes
about ten minutes. For servers, proxies and everything else see [Import into AXIOM](/docs/axiom/import/).

The tutorial assumes:

- SIPHON was installed with `deploy/install.sh --local` and runs on `https://localhost:8100`.
- AXIOM was started with `scripts/dev.sh` and runs on `http://127.0.0.1:8000`.
- You have an administrator's account in both. In SIPHON you also have a role in the company whose campaign you want to
  import, and the campaign has started.

Commands for SIPHON run in the folder of SIPHON, commands for AXIOM in the folder of AXIOM. `scripts/dev.sh axiom …` runs a
command of AXIOM with its development settings.

## 1. Put the plugin into AXIOM

In SIPHON switch the administrator mode on, open **AXIOM** in the menu on the left and choose **Download the plugin**.
Unpack the file in the folder of AXIOM:

```sh
unzip ~/Downloads/siphon-for-axiom.zip -d plugins
```

Now there is `plugins/siphon/plugin.toml`. Its `url` must be the address of SIPHON:

```sh
grep url plugins/siphon/plugin.toml        # url = "https://localhost:8100/api/axiom"
```

## 2. Let AXIOM trust SIPHON

SIPHON made its own certificate, which no other program knows. In the folder of SIPHON, write the certificate of its
authority into a file for AXIOM. It is public and holds no key:

```sh
docker compose -f deploy/docker-compose.yml exec -T siphon siphon local-ca > ../AXIOM/deploy/siphon-ca.pem
```

Replace `../AXIOM` with the folder of AXIOM. Then add two lines at the end of its `deploy/dev.env`:

```sh
SSL_CERT_FILE=./deploy/siphon-ca.pem
SSL_CERT_DIR=/etc/ssl/certs
```

The second line keeps all other authorities that AXIOM trusts. With a certificate from a public authority you can leave this
step out.

## 3. Switch the plugin on

```sh
scripts/dev.sh axiom plugin enable siphon
```

Then restart AXIOM: press Ctrl+C where it runs, and start `scripts/dev.sh` again.

## 4. Give SIPHON the key

AXIOM signs everything that it asks SIPHON. This prints the key for it:

```sh
scripts/dev.sh axiom plugin secret siphon
```

In SIPHON, on the page **AXIOM** from step 1, paste it into **Key of AXIOM** and choose **Save key**. The page says "AXIOM
has not called yet." After step 6 it says when AXIOM called.

## 5. Import a design for campaigns

The numbers of the campaigns only appear in a design that has [fields for them](/docs/axiom/numbers/). In AXIOM
open **Designs**, choose **Import** and take the file of the design, a `.tar.gz`.

Without such a design you can go on, too. Then only the findings are imported.

## 6. Connect your account

You do this once.

1. In AXIOM create a project with the design from step 5. Its language decides the language of the findings: Polish for a
   Polish project, English for all others.
2. Open the tab **SIPHON** in the project. It asks for a code.
3. In SIPHON open your profile, then **Security**, and choose **Connect with AXIOM**. It shows a code that is valid for ten
   minutes.
4. Type the code into the tab in AXIOM and choose **Connect**.

From now on you see in AXIOM the campaigns that you may see in SIPHON, and nobody else's.

## 7. Import the results

Choose the engagement and its campaigns. The page lists what there is to import: the numbers of the campaigns, and a
finding for everything that went wrong. *Read the text* shows a finding before it is in the project.

If the page says that passwords still wait for a decision, decide on them in SIPHON first. Otherwise the report has
numbers that may change.

Choose **Import … findings and the numbers**. If results change later, open the tab again: the page says when the numbers
in the report are different, and replaces them if you want.

## 8. Finish the report

Choose **Open the report**. What is left is yours to write:

- **The rating of each finding.** SIPHON gives none.
- **The customer, the dates and the contacts.**
- **The course of the campaign**, with screenshots of the email and of the pages.
- **Every "TODO"** in the text of the design.

*Publish* lists everything that is still missing, shows a preview and makes the PDF.

## When it does not work

| What you see | What to do |
|---|---|
| There is no tab *SIPHON* in the project | `scripts/dev.sh axiom plugin list` must show `siphon` with `yes`. Then restart AXIOM. |
| "SIPHON cannot be reached" | SIPHON does not run, `url` in `plugin.toml` is wrong, or AXIOM does not trust the certificate (step 2). |
| The page **AXIOM** in SIPHON says that a request was refused | It says why. Most often the key is not the one that AXIOM uses: do step 4 again. |
| "SIPHON has no campaign with results for you" | Your account has no role in the company, or no campaign has started. |
| "The design of this project has no fields for the numbers of campaigns" | The project uses another design. Choose the one from step 5 in the settings of the project. |

More of this is under [When it does not work](/docs/axiom/import/#when-it-does-not-work).
