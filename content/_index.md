---
title: 'Siphon — Social Engineering Assessment Platform'
description: 'Siphon is a social engineering assessment platform by Security Buffor: scenario library, multi-stage landing pages, distributed agents, scope enforcement, and evidence-grade reporting for authorized phishing assessments.'

hero:
  kicker: 'Social engineering assessment platform'
  lead: 'Targets in. Evidence out.'
  text: 'Run an authorized phishing assessment end to end — scenario, lure, landing page, launch, and evidence — with scope enforced by the engine itself.'
  screen: 'images/siphon/slides/10-campaign-results.png'
  screen_alt: 'Siphon campaign dashboard with delivery funnel, per-stage submissions, and qualification summary'
  screen_title: 'SIPHON.EXE — CAMPAIGN DASHBOARD'
  primary: { text: 'Take the tour', url: '#tour' }
  secondary: { text: 'Request a demo', url: 'mailto:h4mr3r@securitybuffor.com?subject=Siphon%20demo' }
  specs:
    - { key: 'Scenarios', value: '12 built-in · 7 categories' }
    - { key: 'Pages', value: 'Multi-stage, branching' }
    - { key: 'Guardrails', value: 'Domain · window · kill switch' }
    - { key: 'Output', value: 'Live timeline + XLSX' }

trust:
  items:
    - { name: 'Authorized use only', text: 'Every campaign carries a signed scope: allowed domains, a start and end time, and a kill switch.' }
    - { name: 'Scope enforced', text: 'A campaign cannot launch against a domain or a moment outside its authorization.' }
    - { name: 'Fully audited', text: 'Every mutating action is recorded with actor, diff, and source address.' }

pipeline:
  title: 'Assessment pipeline'
  steps:
    - { name: 'Scope', text: 'Set allowed domains and a time window.' }
    - { name: 'Build', text: 'Pick a scenario, adapt lure and pages.' }
    - { name: 'Launch', text: 'Deliver through a dedicated agent.' }
    - { name: 'Track', text: 'Watch events land in real time.' }
    - { name: 'Debrief', text: 'Export evidence for the report.' }

tour:
  title: 'Product tour'
  text: 'Follow an assessment from hardened operator access and the scenario library through lure authoring, staged pages, launch controls, and the evidence you hand back.'

features:
  title: 'Features'
  text: 'Professional social engineering assessment with a terminal-noir aesthetic.'
  items:
    - name: 'Multi-stage landing pages'
      description: 'Model the real chain, not a single form. Stages advance on submission, branch on field rules, and capture exactly the fields you authorize — login, then TOTP, then push approval.'
    - name: 'Scenario library'
      description: 'Twelve built-in scenarios across seven categories and three difficulty tiers. Clone one, drop your branding into its slots, and launch — or export it to share across the team.'
    - name: 'Campaign engine'
      description: 'Schedule a send window, throttle the interval, add jitter, and pause, resume, or cancel mid-flight. Celery workers handle delivery; results stream back over WebSocket.'
    - name: 'Distributed agents'
      description: 'The control plane stays on your internal network. A disposable agent faces the targets, serves pages, and batches events home — register as many as the engagement needs.'
    - name: 'Traffic qualification'
      description: 'Sixteen pluggable modules decide who is in scope. The authorized recipient sees the exercise; scanners, sandboxes, and everyone else get a benign response and no exposure.'
    - name: 'Authorization & audit'
      description: 'Allowed domains, a start and end time, and a kill switch are enforced at launch. Operator accounts carry TOTP, FIDO2, and backup codes, and every change lands in the audit log.'

showcase:
  title: 'Scenario library'
  text: 'Start from a proven scenario instead of a blank campaign. Clone it, fill its branding slots, and adapt the chain to the engagement.'
  chips_label: 'Categories'
  scale_label: 'Difficulty'
  chips:
    - 'Credential harvest'
    - 'MFA phishing'
    - 'Document lure'
    - 'IT helpdesk'
    - 'HR corporate'
    - 'Training'
    - 'Custom'
  scale: ['Advanced', 'Moderate', 'Basic']

modules:
  title: 'Modules'
  text: 'Siphon modules are regular Django apps, discovered by the same plugin system the agent uses. Qualification modules ship in the box; everything else is an extension point.'
  points_label: 'Extension points'
  extensions:
    - { name: 'API endpoint', text: 'Add routes under /api/plugins/' }
    - { name: 'Qualification', text: 'Add a module to the request pipeline' }
    - { name: 'Importer', text: 'Turn any file format into a target group' }
    - { name: 'Signals', text: 'React to campaign and result events' }
    - { name: 'Frontend', text: 'Embed a page in the Siphon sidebar' }

cta:
  kicker: 'Get in touch'
  title: 'See Siphon on a real engagement.'
  text: 'Siphon is in active development and is supplied for authorized assessments only. Reach out for a walkthrough or to hear when it becomes available.'
  primary: { text: 'Request a demo', url: 'mailto:h4mr3r@securitybuffor.com?subject=Siphon%20demo' }
  secondary: { text: 'More from Security Buffor', url: 'https://securitybuffor.com' }
---
