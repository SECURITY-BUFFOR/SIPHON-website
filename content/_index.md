+++
lead = 'Run an authorized phishing assessment from the first email to the evidence for the report.'
text = 'For authorized assessments only. Every campaign carries a signed scope: the domains it may target, when it starts and ends, and a kill switch. SIPHON will not launch outside of it.'

[[actions]]
  label = 'Source code'
  url = 'https://github.com/SECURITY-BUFFOR/SIPHON'
[[actions]]
  label = 'Request a demo'
  url = 'mailto:h4mr3r@securitybuffor.com?subject=SIPHON%20demo'

[[features]]
  name = 'Landing pages'
  text = 'Model the whole chain instead of one form. Stages advance on submission, branch on field rules and capture only the fields you authorize: login, then TOTP, then push approval.'
[[features]]
  name = 'Campaigns'
  text = 'Set the send window, the interval and the jitter, and pause, resume or cancel while it runs. Celery workers deliver the mail and results come back over WebSocket.'
[[features]]
  name = 'Agents'
  text = 'The control plane stays on your internal network. A disposable agent faces the targets, serves the pages and sends events home in batches. Register as many as the engagement needs.'
[[features]]
  name = 'Qualification'
  text = 'A chain of modules decides who is in scope. The authorized recipient sees the exercise; scanners, sandboxes and everyone else get a harmless page.'
[[features]]
  name = 'Evidence'
  text = 'Every recipient gets an ordered, timestamped record that exports to XLSX.'
[[features]]
  name = 'Audit log'
  text = 'Every change is recorded with who made it, what changed and the source address.'
[[features]]
  name = 'Sign-in'
  text = 'TOTP, FIDO2 security keys and backup codes for operator accounts.'

[[sections]]
  id = 'scenarios'
  title = 'Scenarios'
  text = 'Twelve scenarios are built in. Each comes with its email, its pages and a qualification preset, and leaves slots for the branding. Clone one and adapt it, or build your own and export it for the team.'
  rows = [
    ['Scenario', 'What the recipient gets', 'Category', 'Level'],
    ['Report-only baseline', 'An email with no landing page, to measure how many people report it', 'Training', 'basic'],
    ['Click-only awareness', 'A page that explains the test and captures nothing', 'Training', 'basic'],
    ['Benefits enrollment', 'An HR benefits portal login', 'HR', 'basic'],
    ['Password expiry', 'An IT notice with a password reset form', 'IT helpdesk', 'basic'],
    ['Shared document', 'A document preview, then a sign-in', 'Document lure', 'basic'],
    ['Invoice approval', 'An invoice that needs a sign-in to approve', 'Document lure', 'moderate'],
    ['SSO portal', 'A generic single sign-on page', 'Credential harvest', 'basic'],
    ['Google Workspace', 'A Google consent page', 'Credential harvest', 'basic'],
    ['Corporate VPN', 'A VPN login, then an MFA prompt', 'Credential harvest', 'moderate'],
    ['Microsoft 365', 'A Microsoft 365 sign-in', 'Credential harvest', 'basic to advanced'],
    ['TOTP capture', 'A login, then a one-time code', 'MFA phishing', 'moderate'],
    ['MFA push fatigue', 'A login, a push prompt, then a wait for approval', 'MFA phishing', 'advanced'],
  ]

[[sections]]
  id = 'modules'
  title = 'Modules'
  text = 'Modules are regular Django apps, found by the same plugin system the agent uses. You can add your own at five points.'
  [[sections.items]]
    name = 'API endpoint'
    text = 'Add routes under /api/plugins/.'
  [[sections.items]]
    name = 'Qualification'
    text = 'Add a check to the request pipeline.'
  [[sections.items]]
    name = 'Importer'
    text = 'Turn any file format into a target group.'
  [[sections.items]]
    name = 'Signals'
    text = 'React to campaign and result events.'
  [[sections.items]]
    name = 'Frontend'
    text = 'Add a page to the sidebar.'

[[sections]]
  id = 'qualification'
  title = 'Qualification modules included'
  text = 'Each one returns a verdict on a request. Anything that is not the authorized recipient, such as a scanner, a replayed link, or a visit from outside the agreed place or time, gets the harmless page you configured.'
  names = ['AuthzGate', 'GeoScope', 'NetScope', 'DeviceLock', 'TemporalGuard', 'ReplayGuard', 'BotFilter', 'BehaviorGate', 'BrowserPrint', 'TLSProfile', 'NetworkIntel', 'Classifier', 'Interstitial', 'ProgressiveReveal', 'Polymorph', 'WebObf']
+++
