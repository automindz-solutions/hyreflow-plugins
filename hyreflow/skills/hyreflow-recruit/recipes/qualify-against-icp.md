# Recipe — Qualify companies against the client's ICP (the qualification gate)

**Use when:** a sourcing step produced a set of companies (LinkedIn/job scrape, people/company search,
an uploaded list) and you're about to spend credits enriching or sequencing. Run this gate **first** so
only ICP-fit companies pass downstream. This is the `qualify` stage of the pipeline:
`source → qualify(ICP) → enrich → sequence → CRM`.

## Where this runs (Model A)
Qualification is **reasoning done by the host agent** (the agent running this skill), reading
the client's ICP. **No hosted AI model call, no credits for the judgment itself**
— credits are spent on the optional firmographic lookups in Step 1, on reading company sites in Step 2
(`firecrawl_scrape`), and on enriching the *passes*.

## Inputs
- `companies` — from the sourcing step; each ideally carries `name`, `domain`/`website`, and any
  firmographics the source already returned (industry, size, location, the job context).
- The client's Ideal Customer Profile: **`ICP.md`**, built by **`/icp`** and stored in the working
  directory (per-client **data**, not part of this skill), whenever it exists. Without one, and with the
  `hyreflow_knowledge_*` tools (MCP), read the second brain's ICP page and any `imported-*` notes the user added from their own files:
  `hyreflow_knowledge_brief`, then `hyreflow_knowledge_read` for an imported note (both free), and confirm a `draft` page with the user first. If neither exists,
  tell the user to run `/icp` first; do not silently skip the gate.

## Step 1 — Hard filters (data rules, NO LLM, ~free)
Read the firmographic constraints from the ICP (Industry, Company Type, Stage & Size, Geography, and any
explicit exclusions) and apply them to the data you **already have** from the sourcing step:
- Drop companies clearly outside geo / size band / industry / type / exclusions.
- Use fields already present first (job + people-search payloads usually carry company industry, size,
  location). Only if a *decisive* hard-filter field is missing do you fetch it with one cheap company
  enrich — and flag the spend: `Apollo().enrich_organization(domain)`, `AiArk().company_search({...})`,
  `Lusha().enrich_company(domain=…)`, `ZoomInfo().enrich_companies({...})`, or a LeadMagic company enrich.
  Batch where the adapter supports it.
- Output: survivors → Step 2; dropped → log with the failing rule.

## Step 2 — Fuzzy fit (LLM judgment = the host agent, free; reading each site costs `firecrawl_scrape` credits)
For survivors, judge qualitative fit against the ICP's signals (mission, product, buyer, "what good
looks like"). Pick the path by scale:
- **Inline (small N):** you (the agent) read each company's site (via `firecrawl_scrape`) or description +
  the ICP and assign a fit **tier (A/B/C)** or **score (0–100)** with a one-line reason.
- **At scale / parallel:** dispatch the **`company-qualifier`** agent and tell it to read each site with
  `firecrawl_scrape` and score it against a qualification prompt. First derive that weighted qualification prompt from the ICP; the
  **`icp-analysis`** framework / **`icp-analyzer`** agent define the dimensions.
- **Threshold:** default keep tier **A/B** (or **score ≥ 70**); make it configurable per client in the ICP.

## Output
- `qualified` — fits (with score + reason) → proceed to enrich → verify → sequence → CRM.
- `rejected` — non-fits, logged with reasons (so the user can audit what was dropped and why).

Only `qualified` companies move forward — that is the credit-saver.

## Where it sits in the pipeline
```
source (jobs/people/list) → [qualify-against-icp] → enrich → verify → sequence → CRM
                                  ↑ reads the ICP (ICP.md, else the second brain)
```
Always run the gate **before** enrichment/outreach, never after — the whole point is to not pay to
enrich or sequence non-fits.

## Cost discipline (three nested funnels)
1. Hard filters (free, on data you already have) shrink the set.
2. LLM fuzzy-fit runs only on survivors (the judgment is free on the host agent; each site read is a
   `firecrawl_scrape` call, so a large batch goes through the credit & approval gate).
3. Enrichment runs only on the passes (credits).
Keeps both LLM and API/credit cost minimal.

## Notes
- **No new adapter** — pure agent reasoning + the existing `/icp`,
  `icp-analysis`, `company-qualifier`, `icp-analyzer` assets (all customer-side).
- The ICP is per-client data (`ICP.md` in the client's workspace, or the workspace's second brain) — keep it **out of** the `hyreflow.ai/` skill.
- Reuse: every sourcing flow (jobs→managers, list-building, inbound) routes through this same gate.
