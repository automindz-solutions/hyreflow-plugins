# hyreflow

hyreflow is an AI sourcing and business development tool for recruitment agencies. This plugin
connects Claude to the hosted hyreflow MCP server and adds the skills that tell Claude how to use it
well: which tool to pick for each step, what each call costs, and how a recruiter would judge the
result.

Behind the connection sit 50+ sourcing, enrichment, outreach and CRM tools on one shared credit
balance. Some run on hyreflow's managed credits; others, such as most CRMs and sequencers, run on
keys your workspace connects itself. hyreflow does not send outreach or reply to anyone: it hands
contacts and drafts to the sequencer or CRM you already use.

## What you can do with it

- **Shortlist from a live job.** Paste a job ad and get a scored candidate shortlist with the
  reasoning and contact details for each person.
- **Spec in a candidate.** Start from a CV and find companies with matching open roles, their hiring
  managers and how to reach them.
- **Business development from signals.** Turn job adverts, aged roles, funding news or career pages
  into hiring managers with contacts, with other agencies filtered out.
- **Enrich and push.** Find verified work emails and phone numbers, then write the results into
  your ATS or CRM (Loxo, Bullhorn, JobAdder, Vincere, Recruit CRM and others).
- **Automate.** Save a pipeline as a hyreflow workflow and run it on a schedule or a webhook.

## Install

In Claude (chat, Cowork or Claude Code), add **hyreflow** from the plugin directory, then sign in
with a hyreflow account when the connector asks. New accounts start with free credits.

In Claude Code you can also install it from this repository:

```
/plugin marketplace add automindz-solutions/hyreflow-plugins
/plugin install hyreflow --marketplace automindz-solutions/hyreflow-plugins
```

Then ask Claude to "run hyreflow onboarding for me", or try `/hyreflow:hyreflow-quickstart`.

## Skills

| Skill | What it does |
|---|---|
| `hyreflow-onboarding` | First run: connects your account and learns your business |
| `hyreflow-quickstart` | A short demo recipe |
| `hyreflow-recruit` | The main playbook: sourcing, enrichment, shortlists, BD and CRM pushes |
| `hyreflow-workflows` | Builds, schedules and monitors saved workflows |
| `hyreflow-artifact` | Presents shortlists and lead lists as a page you can review and share |
| `hyreflow-second-brain` | Imports your ICP and company notes into your workspace |
| `hyreflow-custom-skills` | Saves your own way of working as a team or personal skill |
| `hyreflow-feedback` | Files feedback or a bug report with the hyreflow team |

## What this plugin runs, sends and fetches

- **MCP server.** `.mcp.json` declares one remote server, `https://recruit.hyreflow.ai/api/v2/mcp`,
  signed in with OAuth. Tool calls send your request and the call's parameters to hyreflow, which
  calls the data providers, CRMs and sequencers on your behalf. Paid calls show their credit cost
  first and wait for your approval when the cost needs confirming.
- **CLI (optional).** In an environment with a shell, such as Claude Code, some skills can use the
  `hyreflow` command-line tool instead of the MCP server. If it is missing they ask to install it
  with `npm install -g hyreflow` from the npm registry, or from hyreflow's own npm registry at
  `recruit.hyreflow.ai` when npm is blocked. The CLI talks only to `recruit.hyreflow.ai`.
- **Feedback.** `hyreflow-feedback` sends your feedback text, the CLI version and the current
  hyreflow run's details to hyreflow, and only after you confirm the report.
- **Run traces.** hyreflow records run traces by default to debug and improve runs; turn them off
  with `hyreflow telemetry off`. See the privacy policy for details.
- **No hooks in Claude.** The skills are Markdown, and Claude loads no hook or script from this
  plugin. The `hooks/` folder holds an approval script used only by the Codex and Cursor builds of
  this plugin. hyreflow never connects your LinkedIn account.

## Support, privacy and license

- Documentation: https://hyreflow.ai/docs/mcp-setup
- Support: https://hyreflow.ai/docs/support or hello@hyreflow.ai
- Privacy policy: https://hyreflow.ai/privacy
- Terms: https://hyreflow.ai/terms
- Security reports: see [SECURITY.md](./SECURITY.md)

The plugin is released under the MIT License (see [LICENSE](./LICENSE)). Use of the hyreflow
service is governed by its terms.
