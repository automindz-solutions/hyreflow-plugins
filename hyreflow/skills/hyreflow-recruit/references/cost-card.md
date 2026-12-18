# hyreflow — cost card (credit costs per operation)

Auto-generated — do not edit by hand.

Per-operation **credit costs**, resolved from Hyreflow's pricing source of truth (every method carries a `cost` `{credits, unit, note}`).

> **Pricing model:** 1 credit ≈ **$0.10** (reference managed rate). **BYOK = free** — you pay the provider directly, zero Hyreflow cost. Top-up credits are priced above the managed rate — bigger top-ups cost less per credit.

## How pricing works

Each method is priced on its own: what the call costs Hyreflow, marked up to a 50% margin floor and rounded up to the nearest 0.1 credit. Paid methods run from **0.01 credit** to **12.6 credits**, and a cheaper provider is a cheaper call: the waterfalls try the low-cost providers first. Read a method's exact price from its `cost` block in the tool registry rather than memorising a number.

| Billing mode | What you pay |
|---|---|
| paid | 0.01–12.6 credits, charged per result returned, per request, or per page, and each method states which |
| free | 0 credits: account, catalog, ping and masked-preview calls |
| byok | 0 credits: add your own vendor key and the call runs on your account |
| metered | provider-metered, no fixed per-action price |
| argument-priced | more for more: revealing a mobile costs more than an email. `credits_max` is the worst case |

## Per-tool paid-method highlights

| Tool | Cheapest paid op | Priciest paid op (worst case) | Notes |
|---|---|---|---|
| aiark | `company_search` 0.01 cr | `mobile_phone_finder` 2.0 cr | 9 paid methods |
| aircall | metered | metered | BYOK-only: customer connects their own Aircall account |
| apify | metered | metered | BYOK-only: customer pays Apify directly |
| apollo | metered | metered | BYOK-only: customer pays Apollo directly |
| ashby | metered | metered | BYOK-only: customer connects their own Ashby account |
| atlas | metered | metered | BYOK-only: customer connects their own Atlas account |
| bettercontact | metered | metered | BYOK-only: customer pays BetterContact directly |
| breezy | metered | metered | BYOK-only: customer connects their own Breezy HR account |
| builtwith | metered | metered | BYOK-only: customer pays BuiltWith directly |
| bullhorn | metered | metered | BYOK-only: customer connects their own Bullhorn API user |
| carerix | metered | metered | BYOK-only: customer connects their own Carerix client (Client ID, Client Secret, tenant) |
| clinicaltrials | free | free | No Hyreflow credits for any method. |
| crelate | metered | metered | BYOK-only: customer connects their own Crelate API key |
| emailbison | metered | metered | BYOK-only: customer connects their own EmailBison instance |
| enrichley | `validate_email` 0.25 cr | `validate_email` 0.25 cr | 1 paid method |
| exa | `answer` 0.1 cr | `start_agent_run` 40.0 cr | 5 paid methods |
| fathom | metered | metered | BYOK-only: customer connects their own Fathom account |
| firecrawl | `extract` 0.1 cr | `start_crawl` 0.1 cr | 5 paid methods |
| fullenrich | `search_company` 0.4 cr | `start_mobile_enrichment` 12.6 cr | 5 paid methods |
| github | free | free | No Hyreflow credits for any method. |
| granola | metered | metered | BYOK-only: customer connects their own Granola account |
| heyreach | metered | metered | BYOK-only: customer connects their own HeyReach account |
| hyreflow_agent | metered | metered | Provider-metered — no fixed per-action price. |
| hyreflow_native | `get_arbeitsagentur_jobs` 0.05 cr | `scrape_career_pages` 1.75 cr | 16 paid methods; `get_arbeitsagentur_jobs` +0.1 credits per job with recruiter details |
| icypeas | `email_verification` 0.1 cr | `email_search` 0.7 cr | 3 paid methods |
| instantly | metered | metered | BYOK-only: customer connects their own Instantly account |
| jobadder | free | free | No Hyreflow credits for any method. |
| justcall | metered | metered | BYOK-only: customer connects their own JustCall account |
| layoffsignal | free | free | No Hyreflow credits for any method. |
| leadmagic | `employee_finder` 0.1 cr | `b2b_profile` 5.5 cr | 13 paid methods |
| lemlist | metered | metered | BYOK-only: customer connects their own Lemlist account |
| leonar | metered | metered | BYOK-only: customer connects their own Leonar API key |
| lever | metered | metered | BYOK-only: customer connects their own Lever account |
| loxo | metered | metered | BYOK-only: customer connects their own Loxo account |
| lusha | metered | metered | BYOK-only: customer pays Lusha directly |
| openmart | metered | metered | BYOK-only: customer pays Openmart directly |
| predictleads | `company` 0.8 cr | `technologies` 2.4 cr | 28 paid methods |
| prospeo | `search_suggestions` 0.1 cr | `mobile_finder` 3.4 cr | 12 paid methods |
| recruit_crm | metered | metered | BYOK-only: customer connects their own Recruit CRM account |
| recruitee | metered | metered | BYOK-only: customer connects their own Recruitee account |
| recruiterflow | metered | metered | BYOK-only: customer connects their own Recruiterflow account |
| reply_io | metered | metered | BYOK-only: customer connects their own Reply.io account |
| retell | metered | metered | BYOK-only: customer connects their own Retell AI account |
| sendkit | metered | metered | BYOK-only: customer connects their own SendKit account |
| serper | `autocomplete` 0.1 cr | `search` 0.1 cr | 9 paid methods |
| shovels | metered | metered | BYOK-only: customer pays Shovels directly |
| smartlead | metered | metered | BYOK-only: customer connects their own Smartlead account |
| smartrecruiters | metered | metered | BYOK-only: customer connects their own SmartRecruiters account |
| sourcewhale | metered | metered | BYOK-only: customer connects their own SourceWhale account (API key + user email) |
| spott | metered | metered | BYOK-only: customer connects their own Spott account |
| stardex | metered | metered | BYOK-only: customer connects their own Stardex API key |
| theirstack | `search_jobs` 0.9 cr | `search_companies` 2.7 cr | 4 paid methods |
| trackerrms | free | free | No Hyreflow credits for any method. |
| vincere | free | free | No Hyreflow credits for any method. |
| wiza | `enrich_company` 1.0 cr | `start_individual_reveal` 5.0 cr | 5 paid methods |
| zoho_recruit | free | free | No Hyreflow credits for any method. |
| zoominfo | metered | metered | BYOK-only: customer pays ZoomInfo directly |

## Full per-method rate card

For the complete generated table, see the Pricing Tables doc on the Hyreflow site.

## Cheapest-first enrichment orders

Waterfalls are ordered cheap → expensive and stop at the first hit, so you pay one provider per row. Exact ordering is derived from the current cost card at runtime; do not hardcode it here.

## Why a miss can cost more than a hit

The search waterfall stops at the first provider that fills the quota, so a query that hits settles on one cheap step near the front of the chain. A skills or keywords search that AI Ark answers short also runs the steps that cannot use those filters, to fill the rest, and bills them; under `coverage: max` it always runs them, and a max search that names a title also runs the per-request web people search, charged by how many people it asks for. A query that finds nobody walks the whole chain instead, and the per-request web fallbacks at the end of it charge for running the search regardless of what comes back. Budget a sizing pass over long-tail or sparsely-indexed companies well above the per-hit rate, not at it.