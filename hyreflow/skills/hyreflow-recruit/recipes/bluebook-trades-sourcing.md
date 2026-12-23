# Recipe: Blue Book trade + region → contractor list → owners and staff

**Trigger**: a US trades role (plumber, pipefitter, HVAC installer or tech, electrician, sheet metal,
sprinkler fitter, and similar) where `people_search` comes back thin, because the employers are small
commercial contractors that the people databases barely cover. The Blue Book (thebluebook.com) is a US
directory of commercial construction companies, grouped by **region** and **trade class**. Its listing and
contact pages are public, so it gives you the employer list that the databases are missing.

**What it is not**: a people database. Blue Book names the owner and sometimes one or two key contacts
(estimator, project manager). It does not name the field crews. You use it to get the **company list**,
then the second half of the play finds the people at those companies.

**Mapping a whole market for one role** (radius from a site, fit check, verified shortlist)? Run
[`us-trades-market-map.md`](us-trades-market-map.md); it uses this recipe for its Blue Book source.

**Where it sits**: this is the **default** company source for US construction and trades. It runs on
managed credits, so it works for every workspace. [`../provider-playbooks/shovels.md`](../provider-playbooks/shovels.md)
is BYOK-only: Hyreflow has no managed Shovels key, so you can only call it when the client has connected
their own. Check the workspace's connected keys first with `hyreflow byok list`; almost no workspace
has one. Only when a
Shovels key is connected, run Shovels alongside this recipe and merge the two company lists. Never stop
or wait because Shovels is unavailable. Outside the US, use [`linkedin-sparse-sourcing.md`](linkedin-sparse-sourcing.md).

```
people_search for title + metro (run it first, keep what it returns)
  → Blue Book region + trade class → search.html listing pages (firecrawl scrape, json format)
  → per company: locations-contacts page → address, phone, website, Key Contacts
  → people_search scoped to each Blue Book domain (one company per call)
  → small firms the databases miss → website team/about page (people-from-webpage.md)
     ∥ exa people search by firm name + metro
  → qualify on printed title + location
  → [contact, only on request: owner = hiring manager (work email); tradespeople = personal_email]
```

Provider details: [`../provider-playbooks/firecrawl.md`](../provider-playbooks/firecrawl.md) ·
[`../provider-playbooks/serper.md`](../provider-playbooks/serper.md) ·
[`../provider-playbooks/exa.md`](../provider-playbooks/exa.md). All three run on managed credits; no
client key is needed.
Identifier and channel rules: [`../enriching-and-researching.md`](../enriching-and-researching.md).

## What Blue Book shows without a login (tested 2026-11)

| Page | URL shape | What you get | Login? |
|---|---|---|---|
| Search listing | `thebluebook.com/search.html?region=<id>&class=<code>&page=<n>` | Heading with the total count ("469 Companies Found"), company names, ProView links, contacts-page links, a website link for paying listings only, about 14 to 25 companies per page | No |
| Top-10 SEO page | `thebluebook.com/construction/<id>-<region-slug>/<code>-<trade-slug>/` | The top 10 firms for that region and trade, plus the region and class IDs in the URL | No |
| Locations & contacts | `thebluebook.com/iProView/<id>/<slug>/<type>/locations-contacts/` | Street address, city, ZIP, phone, fax, **company website**, and **Key Contacts** by name, grouped by role ("Owners, Principals & Senior Executives", "Estimating, Purchasing & Preconstruction") | No |
| ProView profile | `thebluebook.com/iProView/<id>/<slug>/<type>/` | Description, trades and services, year first listed, project photos | No |
| Email addresses | n/a | Not printed on any page we opened | n/a |
| "Follow", "Add to My Targets", quote requests, prequalification | `register.html` | Account features | Yes, out of scope |

`<type>` in the ProView path is the company type Blue Book assigns: `subcontractors`,
`general-contractors`, `material-suppliers`, and others.

### Region and class IDs we confirmed
Regions are Blue Book's own areas, not states: `12` Dallas / Fort Worth, `13` Texas Gulf / Houston,
`11` Georgia, `16` Florida North & Central (Tampa, Orlando, Jacksonville), `4` Florida South (West Palm
Beach, Miami, Naples), `2` Washington D.C., `5` Pennsylvania Eastern, `10` New Jersey North, `14` Cleveland /
Northeastern Ohio, `15` Southern Ohio, `19` Michigan, `24` Minneapolis / St. Paul. Look up any other
region; never guess it.
Trade classes: `3370` Plumbing Contractors, `60` Air Conditioning Contractors (written `0060` in the
Atlanta run's search URLs), `2370` Heating Contractors, `2844` Mechanical Contractors, `3470`
Refrigeration Equipment, Installation & Repair, `4570` Ventilating Equipment (mostly suppliers, so filter
hard), `3790` Sewer Contractors, `3320` Piping (Industrial), `2958` Fire Sprinkler Systems (DBE/WBE). Class `2913` is "M.W.B.E. H.V.A.C. Contractors", the diversity-certified list, not all
HVAC firms. Each listing page ends with a "Related searches" block that links the neighbouring classes for
the same region.

For a region or trade not listed here, find the IDs with one search and read them out of the result URLs:

```bash
hyreflow tools execute serper search --payload '{"query":"site:thebluebook.com/construction HVAC contractors Dallas","num":10,"gl":"us"}'
```

The same query shape without `/construction` also returns ProView and `locations-contacts` pages directly,
with the owner's name in the snippet. That works when you only need a handful of firms:

```bash
hyreflow tools execute serper search --payload '{"query":"site:thebluebook.com plumbing contractors Houston TX","num":10,"gl":"us"}'
```

`exa search` limited to the domain does the same job and returns contacts pages more consistently. In
testing, 10 of 10 results were Houston plumbing contractors, 9 of them `locations-contacts` pages
(0.2 credit per call):

```bash
hyreflow tools execute exa search --payload '{"query":"commercial plumbing contractor Houston Texas locations and key contacts","num_results":10,"type":"auto","includeDomains":["thebluebook.com"]}'
```

When the Blue Book region is much larger than the metro you need (region 16 spans most of North and
Central Florida), start with this exa search naming the city: in a Tampa test, 10 contacts pages taken
from the region's listing found only 1 Tampa firm, while one exa call returned about 10.

Use serper or exa for a quick sample of firms, and the listing pages in Step 1 for the full list: a
search returns at most a page of results, while the listing gives the full count (469 in Houston
plumbing).

## Step 0: run `people_search` first
Run the normal `people_search` for the title and metro before anything else, and keep what it returns.
Blue Book fills the gap. It does not replace the waterfall.

## Step 1: pull the company list for a region and trade
Scrape each listing page with firecrawl's `json` format, which returns structured rows in the same call
(0.1 credit per page). Ask for the contacts-page URL on every row, because most listings show no website
link: only paying listings do. The website is on the contacts page.

```bash
hyreflow tools execute firecrawl scrape --payload '{
  "url":"https://www.thebluebook.com/search.html?region=13&class=3370&page=1",
  "only_main_content":true,
  "formats":[{"type":"json",
    "prompt":"List every company in the search results: name, ProView URL (thebluebook.com/iProView/...), its own website URL if a Website link is shown (strip utm parameters), and the Contact Us (locations-contacts) URL.",
    "schema":{"type":"object","properties":{"companies":{"type":"array","items":{"type":"object","properties":{
      "name":{"type":"string"},"proview_url":{"type":"string"},"website":{"type":"string"},"contacts_url":{"type":"string"}},
      "required":["name","proview_url"]}}},"required":["companies"]}}]
}'
```

Page with `&page=2`, `&page=3`, and so on. Take the total count from the page heading in a markdown scrape
of page 1. A count the json extraction reports comes from the current page and is wrong. Do not reuse
the pagination links printed on the page: they carry an unrelated `searchTerm` parameter.

Drop rows whose ProView path says `material-suppliers` or `manufacturers`. Those are supply houses and
distributors, which is where the supply-house false positives come from when you source installers by
keyword alone.

## Step 2: read each company's contacts page
One scrape per company (0.1 credit each). This gives the website, which you need for the second half, and
the owner's name.

```bash
hyreflow tools execute firecrawl scrape --payload '{
  "url":"https://www.thebluebook.com/iProView/<id>/<company-slug>/subcontractors/locations-contacts/",
  "only_main_content":true,
  "formats":[{"type":"json",
    "prompt":"Company name, street address, city, state, zip, main phone, the company own website URL (not thebluebook.com), and every person listed under Key Contacts with their name, the section heading they appear under, any title printed, and the city of the office they are listed under.",
    "schema":{"type":"object","properties":{
      "company":{"type":"string"},"address":{"type":"string"},"city":{"type":"string"},"state":{"type":"string"},
      "zip":{"type":"string"},"phone":{"type":"string"},"website":{"type":"string"},
      "contacts":{"type":"array","items":{"type":"object","properties":{
        "name":{"type":"string"},"section":{"type":"string"},"title":{"type":"string"},"office_city":{"type":"string"}},"required":["name"]}}},
      "required":["company"]}}]
}'
```

Tested result (a small Katy, TX HVAC firm): address, phone, website, and one named contact (the owner).
A larger listing (a Sugar Land plumbing firm) gave the owner under "Owners, Principals & Senior
Executives" and an estimator under "Estimating, Purchasing & Preconstruction". The phone printed next to
a contact is the company line, not a direct line.

Keep the company type, the Blue Book city and the contacts as company-level fields on the row. A Key
Contact in the "Owners" section is the **hiring manager**, not a candidate.

Do this step for every Blue Book firm you keep, however you found it: a firm that came from the exa
search in "Region and class IDs" still needs its contacts page, or the run has no website and no owner
for it. In an Orlando run (Nov 2026) the step was skipped at first and the list went out without
websites; 21 contacts pages then cost 2.1 credits and gave 17 websites and named contacts for 20 firms
(owners, presidents, operations and HR managers, estimators; no field staff). Check the extraction:
- `website` sometimes comes back as a thebluebook.com URL when the listing has no Website link, or when
  the model picks up a Blue Book link. Treat any thebluebook.com value as "no website".
- On a few pages (one Orlando firm) the extraction returned another firm's data from the page's
  related listings. If the extracted `company` is not the firm whose page you scraped, scrape the page
  again with the `markdown` format and read the address and Key Contacts yourself (0.1 credit). If it
  still does not match, keep the firm without contacts and say so in the notes.
- National firms list contacts and offices from every branch. Keep only the contacts whose
  `office_city` is in the target metro. When `office_city` comes back empty, read the page as markdown
  and check which office each contact is listed with. If the page does not say, keep the firm and its
  local address, and list its contacts as "office not stated".

## Step 3: people at those companies, through the databases
Run `people_search` with each company's website domain from Step 2, **one company per call**, with the
trade's title family. This is the cheapest way to find staff, and it tells you which firms the databases
do not know.

```bash
hyreflow tools execute people_search --payload '{"titles":["Plumber","Journeyman Plumber","Plumbing Technician","Service Plumber","Pipefitter","Plumbing Foreman"],"company_domains":["example-plumbing.com"],"locations":["Houston, Texas"],"limit":15}'
```

Why one per call: a test that sent four domains in one call (25 rows at 0.05 credit, 1.25 in all)
returned 24 rows at one large multi-state firm. One small plumbing firm got one office worker, and the
other two got no one. One large firm fills the page, so you cannot tell a
small firm the databases miss from one that was crowded out. The split itself is the expected pattern:
the databases cover the larger firms and miss the small shops, which are the reason to use Blue Book.
Database rows can also be stale: a few of the large firm's rows had headlines naming another company, so check the
title before you keep a row.

If a company returns 0 rows, retry once with `company_names` in place of `company_domains`. Never send an
empty `titles` list. Title-family shapes:
[`../finding-companies-and-contacts.md`](../finding-companies-and-contacts.md).

## Step 4: small firms the databases missed → their own website
Blue Book's Key Contacts list owners, estimators, operations and sales staff, never field crews, so the
tradespeople have to come from the firm's own site. For the domains that came back empty in Step 3, find
the team pages with an `exa search` that lists those domains in `includeDomains` (0.5 credits per call
of 25 results). In a Tampa test, one call over 36 contractor domains found the team or about pages of 10
of them, while `firecrawl map` per domain found none in 6 tries. **The results are shared across all the
domains**: a site with many matching pages can take most of the 25 results and leave none for the
others. Send about 10 domains per call, and rerun the domains that got no result in a new call. Then read the people
off each page with `firecrawl scrape` in the `json` format, as in Step 2 of this recipe: every name with
its title as printed, or the section heading it sits under when the page has no titles.

```bash
hyreflow tools execute exa search --payload '{"query":"meet our team: our technicians and staff","num_results":25,"type":"auto","includeDomains":["example-plumbing.com","example-mechanical.com","example-hvac.com"]}'
```

`firecrawl map` (see [`linkedin-sparse-sourcing.md`](linkedin-sparse-sourcing.md) Step 2) is the fallback
for a single site the exa call missed.

Expect many small contractor sites to name **nobody**. One Houston plumbing firm's `/about` page described
"experienced craftsmen" and named no one. When that happens, the Blue Book Key Contact is the only name
you have for that firm. Treat it as the hiring manager and move on; do not guess crew names.

**Exa's people index is the other way in.** It holds LinkedIn work histories, and a plumber's history
often names a small firm that AI Ark has no rows for. With the `people` category (0.2 credit per call),
search by trade, firm name and metro to find field people ("plumber Example Plumbing Sugar Land
Texas"), or by the owner's name and the firm to find the owner. The tested call below was an owner
search:

```bash
hyreflow tools execute exa search --payload '{"query":"<owner name> Example Plumbing Sugar Land Texas","num_results":5,"type":"auto","category":"people"}'
```

Tested result (Houston, searching for a small plumbing firm's owner): no profile for the owner, but the
same call returned a former plumbing apprentice at that firm (which had no AI Ark rows) and a project
manager plus a master plumber at another Houston plumbing firm, each with dated work history. Check that the employer and dates in the history
match the Blue Book firm before you keep a row: the index matches loosely on name and city.

For a batch of printed names with no LinkedIn URL, run one `exa_agent` over all of those rows, as in
Step 2 of `people-from-webpage.md`, not one search per person.

## Step 5: qualify, then contact only on request
Qualify on the printed title and the location from the page or the profile, the same as
`linkedin-sparse-sourcing.md` Step 4. Deliver the list first. Run contact enrichment only when the user
asks for it:

- **Owner or principal from the Blue Book contacts page** → hiring manager or BD contact, work email:
  `email_enrichment` with first name, last name and the company domain.
- **Tradespeople found in the databases or on a team page** → candidate channel: `personal_email`,
  never work email.

## Cost notes (tested 2026-11)
- `serper search`: 0.1 credit per call.
- `exa search`: 0.2 credit for up to 10 results, 0.3 for 15, 0.5 for 25.
- `firecrawl scrape` and `firecrawl map`: 0.1 credit per page, including the `json` format.
- Region plus trade list: about 0.1 credit per 14 to 25 companies (Houston plumbing: 469 companies, about
  20 pages, roughly 2 credits for the full list).
- Contacts page: 0.1 credit per company. 50 companies is 5 credits.
- `people_search` per company: 0.05 credit per row from AI Ark or Prospeo (25 rows is 1.25 credits),
  plus about 0.3 to 0.4 for the exa and serper fallback steps, which charge even when they return nothing.
- **Run one region and trade end to end on five companies** before you page through the full list.

## Known gaps
- **Commercial construction only.** Blue Book lists firms that bid on commercial work. Residential and
  light-commercial shops are often missing; the `serper places` sweep in
  [`us-trades-market-map.md`](us-trades-market-map.md) stage A1 covers them.
- **No emails, no crew names.** Contacts are the owner and sometimes an estimator or PM, with the company
  phone.
- **Stale websites.** Listings can link a domain the firm no longer owns. One Houston plumber's linked
  domain now serves an unrelated dental office. Check that the mapped site matches the company name before
  you scrape it.
- **Many listings show no website on the listing page.** The website is on the contacts page, so budget
  one contacts-page scrape per company.
- **US only.** Outside the US, use [`linkedin-sparse-sourcing.md`](linkedin-sparse-sourcing.md).
- **Public pages only.** Do not sign up, log in, or use the account features ("Follow", quote requests,
  prequalification).
- **Several pages with one schema:** `firecrawl extract` takes up to 10 page URLs per call at 0.1 credit
  each and returns one row per page. For a single page, use `firecrawl scrape` with the `json` format, as in
  the examples above.

## Scope guard
If `people_search` already returns enough people for the title and metro, stop there. Do not suggest
Shovels to a client who has not connected a Shovels key; this recipe is the path for them. A page the user already handed you → [`people-from-webpage.md`](people-from-webpage.md).
