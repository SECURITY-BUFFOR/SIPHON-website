+++
lead = 'Run authorized phishing campaigns against a company’s own staff, and show the company who gave away what.'
text = 'For authorized tests only. SIPHON asks for the signed authorization, the allowed email domains and the dates, and sends nothing outside of them. You host it yourself, and all data stays on your server.'

[[actions]]
  label = 'Documentation'
  url = '/docs/'
[[actions]]
  label = 'Source code'
  url = 'https://github.com/SECURITY-BUFFOR/SIPHON'
[[actions]]
  label = 'Request a demo'
  url = 'mailto:h4mr3r@securitybuffor.com?subject=SIPHON%20demo'

[[features]]
  name = 'Scenarios'
  text = 'An email and the pages behind its link: a questionnaire, then a sign-in, then an explanation, or any other order. Rules lead people on by what they answered, or by their department and position. A library keeps scenarios for all your clients.'
[[features]]
  name = 'QR codes and attachments'
  text = 'Everybody gets a QR code or a file of their own: Word, Excel, PowerPoint, PDF, web page or calendar invitation. SIPHON shows who scanned or opened it.'
[[features]]
  name = 'Page editor'
  text = 'Import a web page and change it by clicking on it, or in its HTML, styles and scripts. Keep parts of it as blocks for other pages.'
[[features]]
  name = 'Real or not'
  text = 'People type invented passwords. Reviewers decide which ones were real, so the report counts the ones that matter.'
[[features]]
  name = 'Without passwords'
  text = 'If the client does not want passwords collected, the page sends only the first and last character and the length. The password itself never leaves the browser.'
[[features]]
  name = 'Agents'
  text = 'An agent serves the pages from another machine, so that nobody outside reaches your server. It hands everything over encrypted, deletes it and leaves the machine with one command.'
[[features]]
  name = 'Visitors'
  text = 'Say from which networks and countries the pages can be opened, and what everybody without a link sees: a plain page, one you wrote, or another website.'
[[features]]
  name = 'Who reported it'
  text = 'SIPHON finds reported emails in the mailbox of the client, on a mail server or in Microsoft 365, and counts how fast the first report came.'
[[features]]
  name = 'Files'
  text = 'Excel and CSV with every answer, by person or without names. Whole passwords only for reviewers, and the audit log records it.'
[[features]]
  name = 'Sign-in'
  text = 'TOTP, FIDO2 security keys, backup codes and single sign-on. Reviewers need a second factor.'

[[sections]]
  id = 'scope'
  title = 'Scope'
  text = 'Every campaign belongs to an engagement. These rules are checked when people are chosen, when a campaign starts, and again right before each email.'
  [[sections.items]]
    name = 'Authorization'
    text = 'Without the signed file, the approver and an emergency contact no campaign starts.'
  [[sections.items]]
    name = 'Domains'
    text = 'Emails go only to the domains that the client allowed.'
  [[sections.items]]
    name = 'Dates'
    text = 'Before the first day and after the last one, nothing is sent and no page opens.'
  [[sections.items]]
    name = 'Header'
    text = 'Every email carries a header by which the client recognises the test.'
  [[sections.items]]
    name = 'Stop everything'
    text = 'One button stops all emails and closes all pages. Everybody with a role in the company can press it.'
  [[sections.items]]
    name = 'Roles'
    text = 'Operators run campaigns, reviewers see passwords, viewers see results. A client can have accounts for its own company.'

[[sections]]
  id = 'report'
  title = 'Report'
  text = 'With its plugin, AXIOM imports the results of campaigns into a report: findings in English or Polish, the numbers for tables and charts, and the flow graph of each scenario with places for screenshots. Names, answers and passwords stay in SIPHON.'
  [[sections.links]]
    label = 'Tutorial: campaign to report'
    url = '/docs/axiom/tutorial/'
  [[sections.links]]
    label = 'About AXIOM'
    url = 'https://axiom.securitybuffor.com/'

[[sections]]
  id = 'install'
  title = 'Install'
  text = 'You need a Linux host with 2 CPU cores, 4 GB of RAM and Docker 25 or newer. The script checks Docker first and offers to install it.'
  code = '''
git clone https://github.com/SECURITY-BUFFOR/SIPHON.git siphon && cd siphon
deploy/install.sh --proxy'''
  note = 'It asks for the name of your server and the first administrator, builds the image and starts everything, with an HTTPS proxy in front.'
  [[sections.links]]
    label = 'Install guide'
    url = '/docs/setup/installation/'
  [[sections.links]]
    label = 'Your first campaign'
    url = '/docs/first-campaign/'
+++
