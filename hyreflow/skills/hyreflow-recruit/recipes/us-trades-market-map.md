# Recipe: US trades market map → target contractors → named field technicians

**Trigger**: map one local market for a trades or field-service role (HVAC, mechanical, refrigeration,
chiller, controls, plumbing, electrical, and similar): "find HVAC techs within 45 minutes of our Tampa
site", "map the commercial mechanical contractors in Miami", "who could fill this chiller tech role in
Orlando". The output is the local contractor list, which of them do the kind of work the role needs, and
the named field people at those companies.

**Run it one metro at a time.** If the user names a whole state, ask which metro to start with and say
that one metro is the right test size.

```
intake (location, anchor + radius, job spec, company types, exclusions, scope + credit cap)
  → 0. people_search by title family + each city in the radius, NO company filter (the biggest source)
  → A. company universe: serper places sweep per city ∥ Blue Book trade classes → dedupe → drop suppliers
  → B. radius filter: estimated drive time from the anchor
  → C. fit check: 1–2 searches per company for the spec's evidence words → Strong / Likely / Unlikely
  → D. people: people_search ONE company per call ∥ company website, posts, reviews
  → E. verify: linkedin_profile work history for every field-title person → tier A / B
  → F. deliver: candidates, shortlist, target companies, hiring managers, notes
  → [G. contacts, only on request]
```

This recipe is the full play. The Blue Book half of stage A, with tested payloads, is
[`bluebook-trades-sourcing.md`](bluebook-trades-sourcing.md). Outside the US, use
[`linkedin-sparse-sourcing.md`](linkedin-sparse-sourcing.md). Shovels is BYOK-only: add it to stage A
only when the client has connected their own key ([`../provider-playbooks/shovels.md`](../provider-playbooks/shovels.md)).

Provider details: [`../provider-playbooks/serper.md`](../provider-playbooks/serper.md) ·
[`../provider-playbooks/firecrawl.md`](../provider-playbooks/firecrawl.md) ·
[`../provider-playbooks/exa.md`](../provider-playbooks/exa.md). Identifier and channel rules:
[`../enriching-and-researching.md`](../enriching-and-researching.md).

## Intake (one message; skip anything already answered)
- **Location**: the metro or region.
- **Anchor and radius**: the client's site address and the maximum drive time (30, 45 or 60 minutes).
- **Role**: ask for the job spec. From it, write down and show the user: the **title family** to search
  (the spec's title plus 8–14 variants people actually use), the **evidence words** that mark a fitting
  company or person (equipment, systems and site types the spec names), and the must-haves (years,
  certifications).
- **Company types in or out**: OEM / manufacturer service branches, facility-services firms, in-house
  facility teams (hospitals, campuses, data centers), residential-only shops.
- **Exclusions**: the client company and its affiliates or sister brands. Never source from these.
- **Scope and budget**: company map only, or candidates too, and a credit cap for the whole run. Ask
  too whether the small shops are wanted as **BD targets**. If not, a pipefitter run can stop after
  stage 0 plus the employers named on its rows. The small shops cost about 0.4 credits each to search
  and add few candidates (see "What to expect").

## Rules for the whole run
- **Quote before every paid stage**: number of calls × cost, and the running total against the cap. Wait
  for a yes, and stop if the cap would be exceeded.
- **Show results between stages** (counts and the top examples) so the user can redirect early.
- Job title is enough to list someone; experience only decides the shortlist tier.
- Never filter people on age, gender or any other protected attribute.

## 0. People search with no company filter (run it first)
**Check the exclusions first**: search the client's name for its affiliated brands. Stage 0 rows come from any employer, so drop people at the client or
an affiliate here, before they reach stage E.

Before building the company list, run `people_search` with the title family and the metro, then **one
call per suburb** inside the radius. A single call with the suburbs as a list lets the biggest suburb
fill the limit, and `people_search` has no offset to reach the rest. The split costs more than one call:
rows are billed at 0.05 each, but a call whose databases come back short also runs the exa and serper
steps, about 0.4 credits even when they find nothing. Quote each suburb call as up to about 0.4 +
`limit` × 0.05 (in an Orlando run, 15 suburb calls cost 0.05 to 0.8 credits each, 2.2 in all). This finds the people at employers that no
contractor list contains: OEM service branches (Trane, Johnson Controls, Carrier, Daikin Applied),
in-house facility teams (hospitals, universities, the VA, stadiums, school districts) and facility-services
firms (CBRE, Cushman & Wakefield, JLL, Colliers). Whether those employers are in scope is the intake's
"company types" question: ask it, because OEMs and facility firms are often the client's partners or
customers.

```bash
hyreflow tools execute people_search --payload '{"titles":["Chiller Technician","Commercial HVAC Technician","HVAC Service Technician","Refrigeration Technician","Controls Technician","HVAC Mechanic","HVAC/R Technician","Chiller Mechanic"],"locations":["Tampa, Florida"],"limit":80}'
hyreflow tools execute people_search --payload '{"titles":["Chiller Technician","Commercial HVAC Technician","HVAC Service Technician","Refrigeration Technician","Controls Technician","HVAC Mechanic","HVAC/R Technician","Chiller Mechanic"],"locations":["Brandon, Florida"],"limit":40}'
# ...then the same payload for Riverview, Temple Terrace, Lutz, Wesley Chapel, Valrico, Seffner
```

Stage 0 people stay in the result under their current employer when that employer type is in scope
(intake "company types"). They do not need to work at a company from stage A. The same applies to
union-local rows ("UA Local 803"): keep them as candidates with the local as the employer.

Then one call per large OEM or facility firm with `company_names` and the metro, to fill in their
service staff (a Trane + Johnson Controls call in Tampa returned 25 rows, a Carrier call 14).

Expect title noise and filter it before stage E:
- "Lead Service Technician", "Service Mechanic" and "Building Engineer" also match cable, waste,
  truck, appliance and IT staff: about half the rows in a Tampa run. Add them only in a separate call,
  and sort those rows by employer before keeping any.
- "Pipefitter" matches shipyard, industrial-plant and fire-sprinkler pipefitters (45 of 60 rows in a
  Tampa run). Leave it out of a service-tech search, or keep only rows at mechanical contractors.
- **When the role is the pipefitter**, search the pipefitter family on its own ("Pipefitter", "Pipe
  Fitter", "Journeyman Pipefitter", "Pipefitter Foreman", "Steamfitter", "Pipefitter Welder", "Apprentice
  Pipefitter"). Sort the rows by employer: fire-protection firms (names with "Fire", "Fire
  Protection" or "Sprinkler") are sprinkler fitters, a separate trade; shipyards and plant contractors (TIC,
  Zachry, Fluor) are industrial fitters. The union local shows up as the employer ("UA Local 803" in
  Orlando): keep those rows, and note that a local from another city (Local 123 Tampa, Local 821
  Jacksonville) usually means the person travels for work.
- `people_search` has no offset: a second call with the same payload re-buys the first pages. To reach
  further, change the title family (for example chiller mechanic, HVAC/R technician, stationary engineer,
  commissioning technician) rather than raising `limit` on the same payload.

## A. Company universe
**For a pipefitter role, start the employer list from the stage 0 rows.** In Orlando, the large union
mechanical contractors whose fitters stage 0 found were in neither Places nor Blue Book. Places and Blue
Book add the smaller commercial shops.

**A1. Google Places sweep** (`serper places`, 0.1 credit per call, up to 10 places per page).
List every city and large suburb inside the radius (30–60 for a metro). For each city run the trade's
place queries, for HVAC: `HVAC contractor <city> <state>` pages 1–3, `heating and air conditioning
<city> <state>` pages 1–2, `commercial HVAC <city> <state>` page 1. Add `mechanical contractor` and
neighbourhood queries for the core city. Stop paging a query when a page returns fewer than 10 places.

```bash
hyreflow tools execute serper places --payload '{"query":"HVAC contractor Tampa FL","gl":"us","page":1}'
```

Keep: title, address, latitude, longitude, phone, website, rating, ratingCount, category, cid.

**The `website` field is often a Google redirect** (`https://www.google.com/goto?url=...`), not the
company's domain: in a Tampa run, most rows from page 2 onward had one. Do not use it as a domain. The
stage C search returns the real site in its `knowledgeGraph.website`, so take the domain from there.

**A2. Blue Book** for the commercial contractors that Places under-covers. When the Blue Book region is
much larger than the metro (Florida North & Central spans Tampa, Orlando, Jacksonville, Tallahassee and
Gainesville), start with an `exa search` limited to thebluebook.com that names the city: in a Tampa run
it returned about 10 Tampa-area contractors for 0.2 credits (10 results; exa bills 0.2 for 10, 0.3 for
15 and 0.5 for 25 results), while 10 contacts pages from the region's
listing found only 1 Tampa firm. Use the listing pages for a region that matches the metro. Otherwise follow
[`bluebook-trades-sourcing.md`](bluebook-trades-sourcing.md) Steps 1–2: listing pages by region and trade
class, then each company's contacts page, which gives the city, address and website. **Whichever way you
found a Blue Book firm, the exa search or the listing pages, scrape its contacts page** (Step 2, 0.1
credit each). Without it the firm has no website for stage D and no owner for the Hiring Managers list.
Include those scrapes in the stage A quote. Blue Book listing
pages carry no city, so a company you cannot place from its contacts page or a `serper places` lookup of
`"<company name>" <state>` is dropped.

**A3. Merge and clean.**
- Dedupe across sources on Google `cid`, website domain, phone (last 10 digits), and normalized name + city.
  **Skip redirect URLs** when deduping on domain: a `google.com/goto?url=...` website would merge
  unrelated contractors under `google.com`. Use the domain only once it is the company's own (from stage
  C or a Blue Book contacts page).
- **Drop suppliers, distributors, manufacturers and parts stores** from the company list, by category, by
  Blue Book company type (`material-suppliers`, `manufacturers`), and by name (supply, distributing,
  wholesale, Johnstone, Ferguson, Mingledorff's, Carrier / Trane / Daikin / Lennox sales offices). This is
  the main source of false positives when sourcing installers by keyword. It does not drop stage 0 people
  at an OEM's service branch: whether those count is the intake's "company types" answer.
- Drop results in other states: common city names return places from the wrong state (Decatur TX,
  Union City PA, Milton FL). Filter on the state in the address.
- Treat a home-services brand that lists one branch per city as one company with several locations.

## B. Radius filter (free)
Get the anchor's coordinates with `serper places` on the address. Estimate drive minutes as
**haversine km × 1.3 / 65 × 60**. A company without coordinates takes the median position of the other
companies in its city. Keep companies inside the limit and record the minutes. These are estimates; say
so in the output.

**Widening the radius later**: first re-filter the people rows you already hold against the new limit,
which is free. Only then run stage 0 for the suburbs in the new ring.

## C. Fit check (`serper search`, 0.1 credit per call, at most 2 per company)
- With a website: `site:<domain> <evidence words joined with OR>`, **unquoted words only**. A `site:`
  query that mixes quoted phrases with OR returns nothing.
- No website, or nothing found: `"<company>" <city> <state> <trade> commercial <main evidence word>`.

```bash
hyreflow tools execute serper search --payload '{"query":"site:acme-mechanical.com chiller OR cooling tower OR boiler OR hydronic","num":10,"gl":"us"}'
```

Expect the `site:` query to come back empty for most small contractors: in a Tampa test it returned
nothing for both firms tried. Budget the second query for every company. The wider query found an Indeed
job post for a "Lead Commercial HVAC Service Technician" at one of them, which is Strong evidence and a
competitor flag in one result.

```bash
hyreflow tools execute serper search --payload '{"query":"\"Example Air Conditioning\" Tampa FL HVAC commercial chiller","num":10,"gl":"us"}'
```

Classify each company and record a one-line paraphrase of the evidence with its URL:
- **Strong**: explicit evidence of the spec's work (for a chiller role: chillers, cooling towers, central
  plants, large commercial or industrial sites), or a job post asking for it.
- **Likely**: clearly commercial or industrial service, no explicit evidence.
- **Unlikely**: residential-only, or not a service contractor.
- **Unknown**: nothing usable.

Flag companies currently hiring for the same role: their staff fit, but they compete for the same people.

Watch for name collisions: a short name can match an unrelated firm's job post (in Tampa, a small Brandon
shop called "HB Mechanical" matched postings from a different "HB Mechanical Group"). Accept evidence only
when the page names the same city or website.

## D. People (Strong companies first; Likely only if the user wants)
**Check the exclusions first.** Search the client's name for affiliated brands, and for target websites
that redirect to the client. Drop those companies, and drop anyone currently employed at the client.

**D1. `people_search`, one company per call.** Several domains in one call let one large firm fill the
page: in a Houston test, 24 of 25 rows came from the one big firm and the small shops got none. Always
send a title family; never send an empty `titles` list.

```bash
hyreflow tools execute people_search --payload '{"titles":["HVAC Service Technician","Commercial HVAC Technician","Chiller Technician","Refrigeration Technician","HVAC Technician","Service Mechanic","Controls Technician","Pipefitter"],"company_domains":["example-mechanical.com"],"locations":["Tampa, Florida"],"limit":15}'
```

- **Send one location, not a city plus its state.** Adding the state (`["Tampa, Florida","Florida, United
  States"]`) widens the search beyond the metro. Use the metro city; widen to the state in a second call
  only if the city is thin.
- **Use the company's own domain**, from stage C's `knowledgeGraph.website` or the Blue Book contacts
  page. Never pass a Places `google.com/goto` redirect: it reduces to `google.com` and scopes the search
  to Google. Get the domain before searching a small firm: with a domain, AI Ark and Prospeo scope the
  company and return rows at 0.05 credits each. With a name only, a small firm usually falls to the exa
  and serper steps.
- If it returns 0 rows for a company that should have people, retry once with `company_names` in place of
  `company_domains`. In the Tampa test, the domain call for a small HVAC firm returned nothing and
  the `company_names` retry returned three rows: a service technician, the VP of Operations (a hiring
  manager), and one unverified search-result row.
- Small contractors mostly come back through the waterfall's **exa** step, not AI Ark: in the Tampa test
  AI Ark returned 0 rows for both firms, and exa found a pipefitter, a project manager and the CEO at one
  of them.
- Rows flagged `verification_required: true` or `outside_locations: true` are leads, not facts; stage E
  checks them. A row based in another city (an Orlando technician at a Tampa firm) gets the location flag.

**D2. The company's own web presence.** Find the team pages with an `exa search` that lists the target
domains in `includeDomains`, with a query such as "meet our team: our HVAC service technicians and staff".
In a Tampa test, one call (0.5 credits) across 36 contractor domains returned the team, staff or about
pages of 10 of them. The 25 results are shared across all the domains, and a site with many matching
pages can crowd out the rest. Send about 10 domains per call, and rerun the domains that got no result. `firecrawl map` per domain
(0.1 each) found none of them in 6 tries; its `search` filter returns service and city pages first.

```bash
hyreflow tools execute exa search --payload '{"query":"meet our team: our HVAC service technicians and staff","num_results":25,"type":"auto","includeDomains":["example-hvac.com","example-air.com","example-mechanical.com"]}'
```

Then `firecrawl scrape` each page that came back, with the `json` format: ask for every name with its
title as printed, and, when titles are missing, the section heading each name sits under ("On-Demand
Service Team", "System Installation Team"). Check that the domain belongs to the target firm: a Tampa
firm's domain turned out to be a Wisconsin company of the same name. Add one off-site search such as
`"<company>" technician <city>` (social posts, press releases, awards) only for Strong companies. For
small firms, add the exa search with the `people` category from
[`bluebook-trades-sourcing.md`](bluebook-trades-sourcing.md) Step 4 (not its team-page search, which
you just ran).
- Take names exactly as printed, with their stated title. Never read names off photos.
- A review counts only when it states the role ("our technician Mike"). List first-name-only people with
  that flagged.
- Owners, presidents, service managers and superintendents go to the **Hiring Managers** list, not
  Candidates.

## E. Verify and score
Run `linkedin_profile` once with every field-title person who has a LinkedIn URL as rows (up to 100 per
call). A large batch can come back with `_meta.status: "running"`, a `run_id` and a `dataset_id`, and
the rows land in that dataset as they finish. Checking is free:
- **CLI**: read the whole batch with `hyreflow dataset rows <dataset_id> --limit 100` (or the batch
  size) until every row has a `linkedin_profile_status`. `hyreflow dataset head` shows only the first
  10 rows by default, so it can look finished while later rows are still empty.
- **MCP**: follow `_meta.instruction` in the response. In the Orlando run it named `hyreflow_enrich_run`
  with only the `run_id`. Then page the rows with `hyreflow_dataset_read`.

An identical batch resent within about 15 minutes replays the first run at no charge. After that, a
resend runs and bills again.

```bash
hyreflow tools execute linkedin_profile --rows '[{"linkedin_url":"https://www.linkedin.com/in/example-tech"}]'
```

- Use the enriched **current** title and employer, not the search snippet. Mark people who are no longer
  at the employer they were found at: a target company for stage D rows, or the stage 0 employer
  (including a union local) for stage 0 rows. Keep a stage 0 person whose current employer type is in
  scope, even if it is not a stage A company. Drop anyone now at the client or an affiliate.
- When the profile disagrees with itself, flag it as "may have moved" rather than trusting either half. In
  the Tampa test, a pipefitter's experience listed a Tampa mechanical contractor as current since 1996 while his
  headline read "Packer at" another company.
- **Tier A**: direct evidence of the core skill in titles, descriptions or skills.
- **Tier B**: commercial or industrial field service, with the work history checked.
- Others with a relevant title: list them untiered.
- Flag: under the required years, long commute, recent job change, now a supervisor.

**Field titles that count as candidates**: technician, tech, mechanic, service engineer, refrigeration,
pipefitter, journeyman, installer, start-up / commissioning tech, controls tech, building or stationary
engineer, lead tech, field supervisor, foreman. **Not candidates**: owners, presidents, VPs, managers,
estimators, sales, project managers, office staff, design engineers, superintendents, and (for an HVAC
role) electricians.

## F. Deliver
Render the result with the **`hyreflow-artifact`** skill by default; give a workbook or CSV when the user
asks for one. Use these tables either way:
- **Candidates**: everyone with a field title at a target company, plus stage 0 people (union-local
  rows included) whose current employer type is in scope. Tier · Name · Job title · Current company ·
  Found via (company or stage 0) · Location · Location flag · Still at that employer · LinkedIn · Source
  (LinkedIn, company website, review, search result) · Notes. Sort A, then B, then untiered.
- **Shortlist**: tier A and B only. Tier · Name · Current role · Location · Commute estimate · Why they
  fit · Check before approaching · LinkedIn.
- **Target Companies**: every Strong or Likely company inside the radius. Tier · Company · City · Est.
  drive (min) · Phone · Website · Google reviews · Evidence · Evidence URL.
- **Hiring Managers**: owners, presidents, service or operations managers, and superintendents found
  along the way.
  Company · Name · Title as printed · Source page.
- **Notes**: the role, the anchor address, the drive-time method, sources used, tier definitions, what was
  excluded and why, what was not covered, and the date.

The summary message, in this order: the numbers per stage, the strongest five or so candidates with one
line each, the caveats (estimates, unverified rows, competitors hiring for the same role), the credits
spent, and one suggested next step.

## G. Contacts (opt-in)
Only when the user asks, and only for the people they choose. Quote the cost first. Candidates get
personal email or phone, never work email. Hiring managers get work email.

## What to expect (Atlanta HVAC / chiller run, Oct 2026)
- 45-minute radius: about 1,000 companies mapped, 155 with commercial evidence, 29 Strong, about 200
  named field people, and 31 verified shortlist candidates (7 with direct chiller evidence).
- Roughly 250–300 credits for the full run: about 40 for a 60-city Places sweep, about 0.15 per company
  for the fit check, about 0.6–0.8 per company for people, 0.05 per verified profile.
- Tampa full run (Nov 2026, same brief, about 30 credits in total): adding stage 0 took the result from
  5 to about 70 verified, relevant field people: 8 tier A (direct chiller or central-plant evidence, at
  Johnson Controls, Trane, Carrier, Daikin Applied, a theme park and a chiller-service contractor), about
  28 tier B, 17 controls technicians and 14 building engineers. Stage 0 supplied about 80% of them; the
  company-first stages added the rest. 72 profiles cost 4.8 credits to verify; 9 had moved or no longer
  fit (one to Meta in Alabama, one into management, one to their own firm).
- Tampa first run (Nov 2026, 30-minute radius, commercial HVAC service tech, about 8 credits, company-first only): 49 companies
  after dedupe, 39 inside the radius, 5 Strong and 8 Likely; 8 companies searched for people, 12 field
  people verified, 4 of them had moved or had a profile that disagreed with itself; 1 tier A and 4 tier B.
  Places queries for "commercial HVAC" still return mostly residential shops: none of the 10 checked
  had commercial or chiller evidence, while every Strong company came from a mechanical or refrigeration
  query or from Blue Book.
- Tampa spot check (Nov 2026): a `people_search` call costs about 0.4 credits even when it returns
  nothing, because the exa (0.2–0.3) and serper (0.1) fallback steps charge on a miss. `linkedin_profile`
  cost 0.2 per profile when AI Ark missed and the next provider answered, so budget 0.05–0.2 per person.
- **Where the names come from**: commercial and mechanical firms almost never name technicians on their
  websites; team pages list leadership only, so `people_search` is the main source there. Smaller
  residential and light-commercial shops sometimes have a real team page, but more often name technicians
  only in reviews or job logs, usually by first name.
- Orlando pipefitter run (Nov 2026, 10 miles straight-line from downtown, about 12 credits): stage 0
  found 44 pipefitter rows in Orlando (the whole index for the city) and 3 in Winter Park. Of the 10
  contractors searched by company, 5 came from Places and Blue Book and 5 (large union mechanical
  contractors, EMCOR among them) were employers already named on stage 0 rows. Unlike service techs, pipefitters name
  their contractor on LinkedIn, so company-scoped searches worked: 3 to 22 rows per firm, almost all
  through the waterfall's exa step (22 at the largest firm, 11 to 12 at three others). But those rows spread across the state, since fitters live where the job sites are: most of
  them were outside the radius. 35 profiles cost 3.4 credits to verify: 22 current pipefitters, welders
  or piping foremen placed inside the radius, 7 more listed only as "Greater Orlando", and 6 moved or
  off (welding instructor, HVAC service, Gainesville, Davenport, no data). About 18 of the 22 came from
  stage 0. Team pages again named leadership only, and the Blue Book search for Orlando returned mostly
  plumbing firms and firms outside the metro.
- Orlando company sweep (Nov 2026, about 2.9 credits): 13 Places calls at 0.1 (four wordings, up to 3
  pages, plus Winter Park, Apopka/Ocoee and Altamonte/Maitland) and 3 exa searches limited to
  thebluebook.com at 25 results each (0.5 apiece) gave about 145 distinct firms, 68 of the Places rows inside 10 miles. Only about 25 are commercial or
  industrial mechanical, piping or commercial plumbing shops; the rest are residential AC and plumbing
  service, welders and suppliers. Places ranks by reviews, so review-heavy service shops fill every
  page. Neither source returned the large union mechanical contractors whose fitters stage 0 found
  (about eight regional and national union contractors, EMCOR among them). Blue
  Book listing pages print no city, so in a wide region (229 mechanical firms
  in region 16) the exa search naming the city is the only cheap way to get local firms; its ProView
  titles carry the city ("- Orlando, Florida | ProView").
- Follow-up on 9 of those smaller shops (Nov 2026, about 6.8 credits): company-scoped `people_search`
  found 1 new field person inside 10 miles (a field supervisor at a national mechanical firm, UA 803) and 2 foremen just
  outside (Apopka, Winter Garden). Most calls returned 0: these were searched by `company_names`, and
  for small firms the name-only search found nothing in AI Ark or Prospeo, so it fell to exa and serper,
  about 0.6 credits per firm, hit or miss. A domain search does better (next bullet). Several firms in
  one `company_names` list returned almost nothing. Watch name collisions: most serper rows for
  one firm's name were a same-name firm in Pennsylvania.
- Domain searches on 17 more Orlando firms (Nov 2026, 7.4 credits, one firm per call): 12 searched by
  their own website, 5 by name. The domain calls returned AI Ark and Prospeo rows at about 0.05 credits
  each (4 to 10 rows at four of the firms); the name calls fell to exa and serper again. Most of the 17
  firms gave leadership or nobody. About 10 pipefitters, welders and foremen, only 3 of them clearly
  near Orlando; the rest were travelling crews of two industrial contractors, located in Oklahoma, Tampa,
  Lakeland or with no city. Two plumbing firms gave 13 plumbers, a neighbouring trade. Checking the 32
  profiles cost 3.3 credits. All were still at the listed firm, but 2 had a different trade or a
  conflicting current job, so check before you deliver.
- Widening the Orlando pipefitter run to 20 miles (Nov 2026, about 4.6 credits): re-filtering the
  company-search rows already held gave about 11 fitters and foremen in the 10–20 mile ring for free;
  then the stage 0 suburb calls (Kissimmee, Sanford, Apopka, Winter Garden, Ocoee, Oviedo, Lake Mary,
  Longwood, Winter Springs, Altamonte Springs, Casselberry, Windermere, Maitland, Celebration, Pine
  Hills): 0 to 12 rows each, 0.05 to 0.8 credits, about 2.2 in all. 33 profiles verified for 2.5
  credits gave about 19 commercial mechanical fitters and foremen at seven union and
  regional mechanical contractors (the few superintendents among them go on the Hiring Managers list),
  8 industrial or in-house fitters (Bechtel, Turner, Fluor, a rail operator and a plant contractor) and 3 who had moved on. The other 3 were not sorted into a group. Kissimmee alone returned 12, mostly
  travelling industrial fitters. Drop sprinkler-fitter rows (four fire-protection firms) by employer.
- Tampa team-page test (Nov 2026, about 2.7 credits): 10 of 36 contractor sites had a team, staff or
  about page. The 5 commercial mechanical firms named
  only owners and office staff. Three residential and light-commercial shops named about 50 field people:
  one shop 32 by team, one 9 (two commercial installers among them), one 7
  service techs (3 with surnames). Two pages gave first names only, one page nothing. None of the 50
  were in the database results, and 2 of 3 checked had no LinkedIn profile: this is the pool the
  databases miss. For a commercial or chiller role most of it is residential, so qualify before adding
  it to the shortlist. Blue Book Key Contacts (10 pages) gave owners, estimators and sales only, no
  field staff.
- **Coverage is partial**: many technicians have no LinkedIn profile at all, and people move often (in
  Atlanta several "employees" had moved, one of them to the client). Set that expectation up front.

Example stage summary: "Stage C done: 296 companies checked, 32 Strong, 101 Likely, 134
residential/unlikely, 29 no info. Strongest: <company> (chiller and boiler service techs, 14 min),
<company> (hiring a lead chiller tech, 26 min) … Spent 30 credits (running total 110 of 300). Stage D on
the 32 Strong companies: about 25 credits. Go ahead?"

## Cost traps
- `serper` and `firecrawl` charge per call even when nothing is found. Budget per query.
- The serper payload key is `query`, not `q`.
- Run one city end to end before sweeping the whole radius.
