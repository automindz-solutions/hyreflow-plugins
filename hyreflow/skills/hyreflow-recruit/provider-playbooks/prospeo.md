---
name: prospeo
description: "Email & phone finding + people/company data via the Prospeo API — work email finder, domain search, mobile finder, LinkedIn/social enrichment. Use when the user mentions Prospeo or finding emails & phones. Keys: hyreflow-managed credits or BYOK."
---

# Prospeo — Integration Meta Skill

HOW in `lib/prospeo.py`. Docs cached at `reference/docs/prospeo/raw/`.

## Auth & config
- **Base URL:** `https://api.prospeo.io` · **Auth:** header `X-KEY` (env `PROSPEO_API_KEY`; never hardcode). All endpoints POST + JSON; charged on a found result (see Credits below).

## Operations (ALL CONFIRMED from prospeo.io/api-docs, 2026-06-01)
**Live:** `enrich_person` (`/enrich-person` — `data{first_name,last_name,full_name,linkedin_url,email,company_name,company_website,company_linkedin_url,person_id}` + `only_verified_email`/`enrich_mobile`/`only_verified_mobile`), `bulk_enrich_person` (≤50), `enrich_company`, `bulk_enrich_company` (≤50), `search_person` (200M+ contacts, 30+ filters), `search_company` (30M+), `search_suggestions`, `account_information` (Prospeo's own account usage/renewal/credits — only callable on a connected Prospeo key). Endpoint index: `reference/docs/prospeo/raw/endpoints.md`.

## ⚠️ Deprecation
`email_finder`, `domain_search`, `mobile_finder`, `social_url_enrichment`, `linkedin_email_finder` are **deprecated (sunset 2026-03-01)** — kept as thin wrappers but **migrate to `enrich_person`/`search_person`**. `email_verifier` has been **removed by the vendor**: it always errors and is never charged — do not call it. `enrich_person(enrich_mobile=True)` bills the higher mobile-reveal rate (vs the email-reveal rate for a plain email); the legacy `mobile_finder` wrapper is priced the same. Check `hyreflow tools get prospeo enrich_person` for the live rates.

## ⚠️ WORK EMAIL ONLY — not for candidate workflows
Prospeo returns **work / professional emails only — it does NOT find personal emails.** Do **not** use it
in personal-email or **candidate-acquisition** workflows (recruiting candidates → personal email + LinkedIn).
**Personal emails come from `fullenrich`, `leadmagic` or `wiza` only.** Prospeo is for BD / work-email use.

**`enrich_person` also answers the `linkedin_profile` capability** — the same call returns dated job
history, not contact detail, so this is the one candidate-workflow use that's fine: pulling work history
via Prospeo doesn't touch personal-email/candidate-contact territory at all. **Double-charge risk:**
calling `enrich_person` again on the same person to pull `linkedin_profile` after already calling it for
work email (or vice versa) bills as two separate reveals even though it's the same underlying result row
— reuse the first response instead of re-enriching for the second capability.

## Handoff
Enrichment layer (**work email**): shortlist → Prospeo for work emails/phones → validate → ATS/sequencer.


## Field notes (production experience)

> **Field-shape note:** these are vendor-native operational notes. The client returns the **raw vendor JSON** and uses the method names in this file — read field shapes accordingly (no normalized-wrapper / `result.data.` prefix).

- **Flow (LIVE-CONFIRMED 2026-06-02):** `search_suggestions` (free inside a `people_search` waterfall; 0.1 credits on a direct call) to resolve canonical filter values → `search_person`/`search_company` to build lists → `enrich_person`/`enrich_company` for email/mobile. Search results **never include email/mobile** — enrich the `person_id`s afterward (`bulk_enrich_person` ≤50, body `{"data":[{"identifier": "...", "person_id": "..."}]}` — `identifier` (your own row id) is required per item, and `bulk_enrich_company` mirrors it (`{"data":[{"identifier": "...", "company_website": "..."}]}`)).
- **Company lookalikes (LIVE-CONFIRMED 2026-06):** the right flow is **enrich → verify → lookalike**:
  1. `enrich_company` to resolve a seed to its `company_id` — **payload needs the `data` wrapper**: `{"data":{"company_website":"acme.com"}}` (top-level fields → `400 Field required`). Prefer `company_linkedin_url` (most unique) or a clean own-domain; see `reference/docs/prospeo/raw/enrich-company.md`.
  2. **VERIFY the resolved seed** — confirm the returned `company.name`/`domain` is the company you meant. ⚠️ Bare shared-SaaS domains (`personio.com`/`.de`) match the *wrong* company (they appear in many firms' records → resolved to *Aion Bank* / *kiutra* live). A unique domain works: `acme.com` → *Acme* ✅.
  3. `search_company` with `{"filters":{"company_lookalike":{"company_oids":["<company_id>"],"same_language":false,"minimum_tier":"T1|T2|T3"}},"page":1}`. **`minimum_tier`** is a threshold: **T1** almost-identical (smallest pool) · **T2** similar · **T3** broader (largest). It grows the *total* pool, not the most-similar page-1 order (LIVE: Aion 1968→2552→2872; Acme T1=T2=2170). Returns companies (then people_search + enrich each as usual). Quality is high (Stripe→payments peers; Acme→AI-recruiting peers).
- **Choose the search contract before building the payload.** The default `people_search` waterfall takes
  canonical fields such as `titles`, `locations`, `skills` and `limit`; it resolves locations, selects a
  provider that can honor every filter, and owns paging/dedup. A direct `prospeo search_person` call takes
  only Prospeo's native body: `{"filters":{...},"page":N}`. Do not pass canonical or guessed top-level
  keys such as `titles`, `job_title`, `location`, `skills` or `limit` to the direct method. In particular,
  `skills` has no Prospeo person-search equivalent.
  - Canonical waterfall: `hyreflow tools execute people_search --payload '{"titles":["Molding Manager"],"locations":["Wisconsin, United States"],"skills":["Liquid Silicone Rubber"],"limit":10}'`
  - Direct Prospeo: `hyreflow tools execute prospeo search_person --payload '{"filters":{"person_job_title":{"include":["Molding Manager"],"match_mode":"CONTAINS"},"person_location_search":{"include":["Wisconsin, United States"]}},"page":1}'`
- **`search_person` payload:** `{"filters":{...},"page":N}`. The engine auto-corrects the common shape/enum slips before the call (bare array → `{include:[...]}` on IncludeExclude filters; a stray `{include:[...]}` off `company_headcount_range`; spelling of a real enum value like `Founder-Owner` → `Founder/Owner`) and reports them in the response `_meta.normalized` — but build the correct shapes anyway (unknown values still 400). Key filters:
  - `person_job_title`: `{include:[...], match_mode:"CONTAINS"|"EXACT"|"SIMILAR", smart_intensity:"LOOSE|NORMAL|STRICT"(SIMILAR only), boolean_search:"(CEO OR CTO) AND !intern"}`. Default to `CONTAINS`. `boolean_search` can't combine with include/exclude.
    **⚠️ SIMILAR expands only within the seed title's seniority level** — SIMILAR `"Software Engineer"` +
    `person_seniority ["Senior"]` = ∅ globally (never reaches "Senior Software Engineer"). **Pairing a
    title with `person_seniority`? Use CONTAINS** (substring crosses levels; seniority supplies precision).
  - **`person_location_search`: `{include:[...], exclude:[]}` — values MUST be canonical strings from `search_suggestions({location_search:"munich"})`** (arbitrary strings rejected with `INVALID_FILTERS`). Types: COUNTRY/STATE/CITY/**ZONE**.
  - `person_seniority`: `{include:[...]}` — enum (verbatim): Founder/Owner · C-Suite · Partner ·
    Vice President · Head · Director · Manager · Senior · Entry · Intern. **⚠️ It's `"C-Suite"`, not
    `"C-Level"`** (wrong value → INVALID_FILTERS).
  - `person_department`: `{include, exclude}` of verbatim department names. Top levels: C-Suite ·
    Product · Engineering & Technical · Design · Education & Coaching · Finance · Human Resources ·
    Information Technology · Legal · Marketing · Medical & Health · Consulting · Sales · Operations
    (full hierarchy incl. sub-departments in the cached raw docs). A top-level value auto-includes all
    its sub-departments; a specific sub-level value (e.g. `"Graphic / Visual / Brand Design"`) targets
    just that niche. `person_year_of_experience`: `{min, max}` (years, max 1-60) ← canonical
    `min/max_experience_years`. `person_time_in_current_company` / `person_time_in_current_role`: `{min, max}`
    (**months**, 0-600) ← canonical `company_tenure_*_months` / `role_tenure_*_months`. No `Junior` seniority
    value exists: canonical `junior` maps to `Entry`, which is title-derived — pair it with `max_experience_years`.
  - **⚠️ NO person-level profile-keyword/skills filter (verified live 2026-07-02).** `person_search` is
    NOT profile-wide (C-Suite + SF + `person_search:["Python"]` → NO_RESULTS; it appears to match
    names/titles only), and `company_keywords` scopes COMPANIES, not people. "People with `<skill>` in
    their profile" → **AI Ark** (skills filter); use Prospeo for title/seniority/location/company/firmographic scoping.
  - Company filters (shapes verified 2026-07-02): `company_headcount_range` = **bare array** of buckets
    (`"1-10"`…`"10000+"`); `company_industry` / `company_technology` = `{include, exclude}` of verbatim
    enum values; `company_founded` = `{min, max, include_unknown_founded}`; `company_revenue` = `{min, max}`
    bucket **strings** (`"<100K"`); `company_headcount_growth` = `{timeframe_month, min, max, departments[]}`
    — **⚠️ its `departments` use a DIFFERENT 19-value enum, NOT person_department values, case-sensitive**
    (Medical · Sales · HR · Legal · Marketing · Finance · **Technical** · Consulting · Operations · Product ·
    General management · Administrative · Customer service · Project management · Design / UI / UX ·
    Research · Trades · Real estate · Education; engineering growth = `"Technical"`, HR growth = `"HR"` —
    `"Engineering & Technical"`/`"Human Resources"`/`"Customer Service"` → INVALID_FILTERS here);
    `company_type` = rich object shared by `search_company` and company-scoped `search_person`: `status`
    is one of `Private` / `Public` / `Non-profit` / `Other`; `business_model` is an array of
    `b2b|b2c|b2b2c|d2c|franchise|government`; subverticals such as SaaS, FinTech, HealthTech,
    Marketplace, AI/ML, E-commerce, etc. go under `subtypes.include`; boolean flags are `is_retail`,
    `is_marketplace`, `is_mainly_ai`, `is_mainly_crypto`, `multi_product`, `has_free_tier`,
    `is_self_serve`, `is_sales_led`, `has_usage_pricing`, `has_subscription`, `has_enterprise_plan`,
    `has_public_pricing`. **"SaaS companies" maps to
    `{"company_type":{"subtypes":{"include":["SaaS"]}}}` — NOT `company_type.business_model`.**
    Compact examples:
    `search_company`: `{"filters":{"company_type":{"status":"Private","subtypes":{"include":["SaaS","FinTech"]},"business_model":["b2b"],"has_free_tier":true},"company_headcount_range":["51-100","101-200"]},"page":1}`;
    company-scoped `search_person`: `{"filters":{"person_seniority":{"include":["C-Suite"]},"company_type":{"subtypes":{"include":["SaaS"]},"business_model":["b2b"],"has_public_pricing":true}},"page":1}`.
    Full enum lists
    (~250 industries, full technology list, funding stages) + a complete example payload: cached raw docs
    (`search-person-filters.md`). **⚠️ funding + hiring-signal filters are vendor-side under maintenance
    (2026-07) — and `company_funding` is a verified SILENT NO-OP: it accepts any value (even garbage)
    and filters nothing, so results look filtered but aren't. Never use it; funding-stage sourcing → AI Ark.**
  - **🎯 `company_industry` vs `company_type` — where a company descriptor goes:** resolve each descriptor
    against `company_industry` first (the ~250-value enum via `search_suggestions`). (1) Single clean
    primary industry → `company_industry.include`. (2) **No** industry match, OR pairing it with another
    industry value would OR-broaden instead of AND-narrow → route it to `company_type` (`subtypes.include`
    for a type/vertical like Consulting / SaaS / FinTech / Agency / Professional Services; `business_model`
    for `b2b`/`b2c`). (3) User explicitly says "business model" / "business type" → `company_type`.
    **Don't stall and ask the user to disambiguate — apply the rule.** `company_industry.include` values
    OR together (a 2nd value widens the net); `company_type` ANDs against the industry (it narrows). E.g.
    **"b2b consulting business in the financial services industry"** → keep the clean industry, put the
    cross-cutting descriptors in `company_type` — NOT a second industry value:
    `{"filters":{"company_industry":{"include":["Financial Services"],"exclude":[]},"company_type":{"subtypes":{"include":["Consulting"]},"business_model":["b2b"]}},"page":1}`.
  - **`company_location_search`: `{include:[...], exclude:[]}` — use this for company/account geography
    in both `search_company` and `search_person` company filters. Values MUST be canonical `name` strings
    from `search_suggestions({location_search:"..."})` (COUNTRY/STATE/CITY/ZONE), same as
    `person_location_search`. Difference: `company_location_search` filters where the company is located;
    `person_location_search` filters where the person/contact is located. Do not use a nested
    `company.location` shape. Compact company-search example:
    `{"filters":{"company_location_search":{"include":["Germany","Greater Munich Metropolitan Area, Germany"],"exclude":[]},"company_headcount_range":["51-100","101-200"],"company_industry":{"include":["Software Development"],"exclude":[]}},"page":1}`.**
  - **The ` #<COUNTRY_CODE>` suffix** sometimes seen on locations in UI-built payloads
    (`"San Francisco, California #US"`) **is UI-internal — the API returns and accepts plain canonical
    suggestion names** (live-verified 2026-07-02: C-Suite + `"San Francisco, California"` → 16,155 matches).
  - **⚠️ Can't search with `exclude`-only — need ≥1 positive filter.**
- **🎯 RADIUS trick:** for "within ~X km of a city," use the **ZONE** suggestion (e.g. `"Greater Munich Metropolitan Area, Germany"`) — it covers the metro in ONE value, no town enumeration (unlike AI Ark `contact.location`, which needs city lists). Confirmed: Steuerfachwirt + Munich ZONE → 66 matches.
- **Credits — two billing systems, don't conflate:** what the CUSTOMER pays is the `cost` block in
  `reference/tool-registry.json`, in Hyreflow credits — budget against `hyreflow billing balance`: every
  reveal bills per result (`enrich_person`, `bulk_enrich_person`, `enrich_company`, `bulk_enrich_company`
  + the deprecated wrappers), a higher rate with `enrich_mobile=True`
  (`cost.credits_max`) — but only when a mobile actually comes back: one whose mobile is `unavailable`
  settles at the base email rate, never the mobile rate. A record your own workspace paid for in the last 60 days
  is free to pull again (up to the tier it paid: an email-only record still bills a new mobile); any other
  repeat (`free_enrichment: true`, or a bulk batch reporting `total_cost: 0`) bills every record it delivered;
  `search_person`/`search_company`/`domain_search` bill **0.4 credits per request**
  (masked preview, one charge per page of up to 25 results); `search_suggestions` bills **0.1 credits**
  on a direct call (free when it resolves inside a `people_search` waterfall); free = `account_information`.
  **A bulk reveal is priced per RECORD, so estimate it as rows x rate, never as one call:** 50 rows on
  `bulk_enrich_person` is up to 50x the per-record rate (and `enrich_mobile=True` uses the mobile rate,
  `cost.credits_max`), which is what the pre-flight hold reserves. Quote that number before you send it.
  Check `hyreflow tools get prospeo enrich_person` for the live rates. The
  VENDOR-side billing (what Prospeo charges the key owner — only meaningful, and only readable via
  `account_information`, on a connected Prospeo key; a Hyreflow-managed Prospeo key has no vendor account
  of the workspace's to check): `search_suggestions` = **FREE** (15 req/s); `search_person` = **1 vendor
  credit per page of 25** that returns ≥1 result, **dedup: same filters+page within 30 days returns
  `"free":true`** (no charge); `enrich_person` = 1 vendor credit/email; **`enrich_mobile:true` = 10 vendor
  credits** — gate to explicit phone asks.
- **Do NOT use Prospeo for job-change detection/filters** — `person_job_change` has live schema drift; use FullEnrich for job-change workflows.
- **⚠️ WORK email only** (search/enrich return professional emails) — for candidate personal email use FullEnrich/LeadMagic/Wiza.

<!-- API-SURFACE:START (auto-generated by reference/_gen_api_surface.py — do not hand-edit) -->
## Callable surface
Call via the CLI: `hyreflow tools execute prospeo <method> --payload '{...}'` (preview with `--dry-run`; `hyreflow tools get prospeo <method>` returns the live contract + cost). Base: `https://api.prospeo.io`. Only the methods listed below are callable.

- `account_information(payload: dict | None = None) -> dict` — POST /account-information — usage/renewal/credits on the caller's own Prospeo account; requires the workspace's own key.
- `bulk_enrich_company(payload: dict) -> dict` — POST /bulk-enrich-company — up to 50 companies per call.
  - requires: data
  - each `data` item requires: identifier
  - example: `{"data":[{"identifier":"row-1","company_website":"acme.example.com"},{"identifier":"row-2","company_name":"Acme"}]}`
- `bulk_enrich_person(payload: dict) -> dict` — POST /bulk-enrich-person — up to 50 people per call.
  - requires: data
  - each `data` item requires: identifier
  - example: `{"data":[{"identifier":"row-1","full_name":"Jane Doe","company_website":"acme.example.com"},{"identifier":"row-2","linkedin_url":"https://www.linkedin.com/in/acme-person"}],"only_verified_email":true}`
- `domain_search(payload: dict) -> dict` — MIGRATED → search-company (legacy /domain-search removed).
- `email_finder(payload: dict) -> dict` — MIGRATED → enrich-person (legacy /email-finder removed).
- `email_verifier(payload: dict) -> dict` — REMOVED by the vendor (sunset 2026-03-01) with no enrich-person equivalent.
- `enrich_company(payload: dict) -> dict` — POST /enrich-company — company data enrichment.
- `enrich_person(data: dict, *, only_verified_email: bool | None = None, enrich_mobile: bool | None = None, only_verified_mobile: bool | None = None) -> dict` — POST /enrich-person — enrich one person (replaces email-finder/mobile-finder/social).
- `linkedin_email_finder(payload: dict) -> dict` — MIGRATED → enrich-person (vendor removed /linkedin-email-finder 2026-03-01).
- `mobile_finder(payload: dict) -> dict` — MIGRATED → enrich-person(enrich_mobile=True) (legacy /mobile-finder removed).
- `search_company(payload: dict) -> dict` — POST /search-company — query 30M+ companies.
- `search_person(payload: dict) -> dict` — POST /search-person — query 200M+ contacts with 30+ filters.
  - requires: filters
  - example: `{"filters":{"person_job_title":{"include":["Molding Manager","Molding Supervisor"],"match_mode":"CONTAINS"},"person_location_search":{"include":["Wisconsin, United States"]}},"page":1}`
- `search_suggestions(payload: dict) -> dict` — POST /search-suggestions — canonical filter-value autocomplete before a search.
- `social_url_enrichment(payload: dict) -> dict` — MIGRATED → enrich-person(data={'linkedin_url': ...}) (legacy /social-url-enrichment removed).

<!-- API-SURFACE:END -->
