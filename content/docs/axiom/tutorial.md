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

Now there is `plugins/siphon/plugin.toml`. It has everything that AXIOM needs: the address of SIPHON, a key, and the
fingerprint of its certificate, which no other program knows. Give the file to nobody else.

## 2. Switch the plugin on

```sh
scripts/dev.sh axiom plugin enable siphon
```

Then restart AXIOM: press Ctrl+C where it runs, and start `scripts/dev.sh` again.

## 3. Import a design for campaigns

The numbers of the campaigns and the flow graph of the scenarios only appear in a design that has
[fields for them](/docs/axiom/numbers/). SIPHON brings one,
in English: on the page **AXIOM** choose **Download the design**. Then open **Designs** in AXIOM, choose **Import** and take
the file, `security-buffor-social-engineering-report.tar.gz`. [This is the report it makes](https://axiom.securitybuffor.com/designs/#social-engineering).

Without such a design you can go on, too. Then only the findings are imported.

## 4. Connect your account

You do this once.

1. In AXIOM create a project with the design from step 3. Its language decides the language of the findings: Polish for a
   Polish project, English for all others.
2. Open the tab **SIPHON** in the project. It asks for a code.
3. In SIPHON open your profile, then **Security**, and choose **Connect with AXIOM**. It shows a code that is valid for ten
   minutes.
4. Type the code into the tab in AXIOM and choose **Connect**.

From now on you see in AXIOM the campaigns that you may see in SIPHON, and nobody else's.

## 5. Import the results

Choose the engagement and its campaigns. The page lists what there is to import: the numbers of the campaigns, their
scenarios, and a finding for everything that went wrong. *Read the text* shows a finding before it is in the project.

If the page says that passwords still wait for a decision, decide on them in SIPHON first. Otherwise the report has
numbers that may change.

Choose **Import … findings, the numbers and the scenarios**. If results change later, open the tab again: the page says when the numbers
in the report are different, and replaces them if you want.

## 6. Finish the report

Choose **Open the report**. What is left is yours to write:

- **The rating of each finding.** SIPHON gives none.
- **The customer, the dates and the contacts.**
- **The screenshots.** The section **Course of the Campaign** has the flow graph already, and a place for a picture of the email
  and of each page. [This is how they get in](/docs/axiom/import/#the-scenarios-and-their-screenshots).
- **The introduction to the course of the campaign**: the story behind the email, and the signs that gave it away.
- **Every "TODO"** in the text of the design.

*Publish* lists everything that is still missing, shows a preview and makes the PDF.

## When it does not work

| What you see | What to do |
|---|---|
| There is no tab *SIPHON* in the project | `scripts/dev.sh axiom plugin list` must show `siphon` with `yes`. Then restart AXIOM. |
| "SIPHON cannot be reached" | SIPHON does not run, or the plugin is from before SIPHON got its certificate: do step 1 again. |
| The page **AXIOM** in SIPHON says that a request was refused | It says why. Most often the key is not the one that AXIOM uses: do step 1 again and restart AXIOM. |
| "SIPHON has no campaign with results for you" | Your account has no role in the company, or no campaign has started. |
| "The design of this project has no fields for the numbers of campaigns" | The project uses another design. Choose the one from step 3 in the settings of the project. |

More of this is under [When it does not work](/docs/axiom/import/#when-it-does-not-work).
