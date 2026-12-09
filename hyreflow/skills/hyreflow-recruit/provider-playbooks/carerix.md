---
name: carerix
description: "Read/write Carerix (recruiting ATS/CRM) via its GraphQL API — list/get candidates, vacancies, companies, contacts, matches and notes, create candidates (with duplicate detection), companies, contacts, vacancies (jobs) and notes, update a candidate, company, contact or vacancy, and update a match's pipeline status. Use when the user mentions Carerix, pushing candidates into the ATS, or reading vacancies/contacts/companies. Keys: BYOK-only — the workspace connects its own Carerix client (Client ID + Client Secret + Carerix URL)."
---

# Carerix — Integration Meta Skill

HOW in `lib/carerix.py`. Docs: docs.carerix.io/graphql.

## Auth & config (client credentials)
- **Connect (BYOK):** dashboard **Integrations → Carerix** — the **Client ID** and **Client Secret** of a *confidential* client (in Carerix: **Identity Access → Clients**, with the data scope enabled), plus your **Carerix URL** (the login address, e.g. `https://acme.carerix.net`; the bare tenant name `acme` works too). Your Carerix login server is found automatically. CLI: `hyreflow byok set carerix --api-key <client_id> --field client_secret=<secret> --field tenant=<carerix url or tenant name>`.
- Hyreflow fetches and refreshes the access token for you; only the tenant name is read from the Carerix URL (it picks the login realm); the pasted URL itself is never fetched.
- Every call is one GraphQL request to Carerix's single endpoint. Limit: 10 requests/second (600/min), paced for you. Each `list_*` call returns one page (`page` from 0, `page_size` at most 100 — a larger value is rejected, not trimmed).

## Operations
Read: `ping`, `list_candidates` / `search_candidates` / `get_candidate`, `list_vacancies` / `get_vacancy`, `list_companies` / `get_company`, `list_contacts` / `get_contact`, `list_matches` / `get_match`, `list_notes` / `get_note`. Write: `create_candidate` (duplicate detection on by default), `update_candidate`, `create_company`, `update_company`, `create_contact`, `update_contact`, `create_vacancy`, `update_vacancy`, `create_note`, `update_match`. Bulk: `create_candidates_batch`, plus the generic `batch` for get/search/update/create calls (see `crm-bulk-pushes.md`), e.g. `batch("search_candidates", [qualifier, ...])` for a bulk lookup (one page per qualifier).

## Notes & guardrail
- **Vocabulary:** Carerix calls a candidate an *employee*, a client contact a *user*, a candidate-to-vacancy link a *match* (it carries the pipeline status) and a note a *to-do of kind note*. The methods here use the recruiter names.
- **Filtering:** `list_*` take a `qualifier` (Carerix's filter string, for example `toDoTypeKey=0`); `search_candidates` requires one, e.g. `emailAddress = 'jane@acme.example'`. The qualifier goes to Carerix as written, so single-quote string values and escape any quote inside them. Results come back oldest-created first (candidates, vacancies, companies and contacts break ties on their own id), one page per call: raise `page` until a page comes back short.
- **`create_candidate`** takes the candidate fields as Carerix names them — `firstName`, `lastName`, `emailAddress`, `mobileNumber`, `phoneNumber`, `city`, `title`, `notes` — and needs at least `lastName` or `emailAddress`. `dedupe` is on, which asks Carerix to detect duplicates, but the match key depends on the tenant's setup: `search_candidates` by email first, and pilot one record before a bulk push.
- **`create_company`** needs `name` (optional `emailAddress`, `phoneNumber`, `url`). It has no duplicate detection, so look the company up first (`list_companies` with `name = 'Acme'`) and reuse its id. **`create_contact`** (a contact person is a Carerix user, not a candidate, so never create one with `create_candidate`) needs `lastName` or `emailAddress` (optional `firstName`, `phoneNumber`, `mobileNumber`, `jobTitle`, and `toCompany`: `{"_kind": "CRCompany", "_id": "<company id>"}`; always link it, since a contact person belongs to a company); `dedupe` is on by default. It is created with the contact role (`toUserRole`, role id 11 by default; pass `"toUserRole": {"_kind": "CRUserRole", "_id": "<role id>"}` if your Carerix uses another one), without which Carerix stores a plain user that `get_contact` and `list_contacts` cannot see. Required fields beyond these are tenant-specific: pilot one record, and confirm it shows up in `list_contacts` (search by its email) before you create more.
- **Links take an `_id`, never a `_lookup`.** `toCompany`, `owner`, `toSourceNode` and every other link is `{"_kind": "...", "_id": "<id>"}`; on every create and update, a link given by `_lookup` without an `_id`, a link (`owner`, `statusInfo`, `to*`, `*Node`, or any other `{"_kind"}` object) with no `_id`, any nested `_remove` (unlinking is not supported), a null link (it would clear the link), a list item with an `_id` and other fields, an empty `_id`, and a nested link (`owner`, `statusInfo`, `to*`, `*Node`) without an `_id` are refused before anything is sent (`create_note`'s note body, `toNotes`, is the one inline object), so look the id up first (for example `list_companies` with `name = 'Acme'`).
- **A contact that came back unlinked is repaired, never re-created.** If `create_contact` returns without the company link or the contact role, it fails with the new contact's id: the record exists. With `dedupe` on (the default) Carerix may have matched an existing record (another person, an internal user), so `get_contact` it first and confirm it is the intended contact. Then fix it in place with `update_contact("<id>", {"toCompany": {"_kind": "CRCompany", "_id": "<company id>"}, "toUserRole": {"_kind": "CRUserRole", "_id": "11"}})`; creating it again makes a duplicate that cannot be deleted through Hyreflow. If it came back linked to another company or with another user role, duplicate detection likely matched an existing record: `get_contact` it and check it is the intended person before changing it. `update_contact` returns `userRoleID` and `toCompany`, so its answer confirms the role and the link.
- **`create_note`** needs the tenant's note type (`toDoTypeKey`, from Carerix's TodoTypeKey list: read it off an existing note with `get_note` if unsure) and a link to what the note is about: `{"subject": "Intro call", "toDoTypeKey": <note type>, "toNotes": {"_kind": "CRToDoNotes", "notes": "Spoke on Monday"}, "toEmployee": {"_kind": "CREmployee", "_id": "123"}}`. Use `toVacancy`, `toMatch`, `toCompany` or `toContact` for the other record types.
- **`update_candidate`, `update_company`, `update_vacancy`** (like `update_contact` and `update_match`) take the record id and only the fields to change, named as Carerix names them, e.g. `update_candidate("123", {"mobileNumber": "+31 6 1234 5678"})` or `update_company("934", {"url": "https://acme.example"})`. An empty payload is refused. To-many list fields (`phoneNumbers`, `emailAddresses`, `skills`, `publications`, ...) are refused on every update: Carerix replaces the whole list and the reads return no item ids, so it would remove existing items.
- **`create_vacancy`** creates a job and needs `jobTitle` (optional `vacancyInformation` for the description, `workCity`, `hoursPerWeek`, `minSalary` / `maxSalary`, `startDate`). Link it to the client with `toCompany: {"_kind": "CRCompany", "_id": "<company id>"}` and to its contact person with `toUser: {"_kind": "CRUser", "_id": "<contact id>"}` (a vacancy has no `toContact`). There is no duplicate detection: look it up with `list_vacancies` first. A vacancy that comes back without the requested `toCompany` fails with its id: it exists, so link it with `update_vacancy("<id>", {"toCompany": ...})` and never create it again; `update_vacancy` returns `toCompany` and fails the same way if the link still did not take. Move a vacancy's status with `update_vacancy("<id>", {"toStatusNode": {"_kind": "CRDataNode", "_id": "<status node id>"}})`; status node ids and any required fields beyond `jobTitle` are tenant-specific and unverified, so read them off an existing vacancy and pilot one record before bulk.
- **`update_match`** changes a match, e.g. `{"notes": "Shortlisted"}`, or moves its pipeline status with `{"statusInfo": {"_kind": "CRStatusInfo", "_id": "<status id>"}}`. Status ids are specific to the tenant, so read one off an existing match (`get_match`) first.
- **Writes are not retried after a timeout or server error.** Those may still have applied the create or update, so check (`search_candidates`, `get_match`; `list_companies` by name after a `create_company`, `list_contacts` by email after a `create_contact`, `list_vacancies` by `jobTitle` after a `create_vacancy`; `get_candidate` / `get_company` / `get_vacancy` after an update) before you resend. The only re-sends are after a rate-limit (429) or an authentication refusal (HTTP 401, or GraphQL `UNAUTHENTICATED` on the top-level field), which Carerix rejects before they run.
- There is no record delete.
- Production ATS writes — pilot one record, confirm, then bulk.

## Handoff
ATS write target: enriched candidates → `create_candidate` (or `create_candidates_batch`); client companies → `create_company`, their contact persons → `create_contact`, repaired with `update_contact` (see the notes above); jobs → `create_vacancy`; record changes → `update_candidate`, `update_company`, `update_vacancy`; reply or call notes → `create_note`; pipeline moves → `update_match`.
Company-first BD: `list_companies` → each company's `url` → `hyreflow_native` career-page scraping for their open roles → contacts via the `people_search` waterfall.

## Bulk writes & rate limits

For large pushes use `create_candidates_batch`. It paces calls to the **600 req/min** default and returns
`{created, failed, total, elapsed_ms}`. See `crm-bulk-pushes.md` for the cross-CRM guide.

<!-- API-SURFACE:START (auto-generated by reference/_gen_api_surface.py — do not hand-edit) -->
## Callable surface
Call via the CLI: `hyreflow tools execute carerix <method> --payload '{...}'` (preview with `--dry-run`; `hyreflow tools get carerix <method>` returns the live contract + cost). Base: `https://api.carerix.io/graphql/v1/graphql`. Only the methods listed below are callable.

- `batch(method: str, calls: list, *, stop_on_error: bool = False) -> dict` — Batched get/update/create: run one method over many inputs, rate-limited.
- `create_candidate(payload: dict, *, dedupe: bool = True) -> dict` — POST /graphql/v1/graphql — crEmployeeCreate: create a candidate (CREmployeeRequest, e.g. {"firstName", "lastName", "emailAddress"}).
- `create_candidates_batch(payloads: list[dict], *, stop_on_error: bool = False) -> dict` — POST /graphql/v1/graphql — crEmployeeCreate: create many candidates sequentially and rate-limited, each with Carerix's duplicate detection on (its match key is tenant-specific: search first).
- `create_company(payload: dict) -> dict` — POST /graphql/v1/graphql — crCompanyCreate: create a company (CRCompanyRequest, e.g. {"name", "emailAddress", "phoneNumber", "url"}).
- `create_contact(payload: dict, *, dedupe: bool = True) -> dict` — POST /graphql/v1/graphql — crUserCreate: create a contact person (CRUserRequest, e.g. {"firstName", "lastName", "emailAddress"}).
- `create_note(payload: dict) -> dict` — POST /graphql/v1/graphql — crToDoCreate: add a note to a candidate, vacancy, match, company or contact.
- `create_vacancy(payload: dict) -> dict` — POST /graphql/v1/graphql — crVacancyCreate: create a vacancy (job), a CRVacancyRequest.
- `get_candidate(candidate_id: str) -> dict` — POST /graphql/v1/graphql — crEmployee: one candidate by id.
- `get_company(company_id: str) -> dict` — POST /graphql/v1/graphql — crCompany: one company by id.
- `get_contact(contact_id: str) -> dict` — POST /graphql/v1/graphql — crContact: one contact by id.
- `get_match(match_id: str) -> dict` — POST /graphql/v1/graphql — crMatch: one match by id.
- `get_note(note_id: str) -> dict` — POST /graphql/v1/graphql — crNote: one note by id.
- `get_vacancy(vacancy_id: str) -> dict` — POST /graphql/v1/graphql — crVacancy: one vacancy by id.
- `list_candidates(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crEmployeePage: one page of candidates (CREmployee), oldest first. `qualifier` is Carerix's filter string.
- `list_companies(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crCompanyPage: one page of client companies (CRCompany), oldest first.
- `list_contacts(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crContactPage: one page of client contacts (CRUser), oldest first.
- `list_matches(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crMatchPage: one page of matches (CRMatch), the candidate-to-vacancy links that carry the pipeline status.
- `list_notes(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crNotePage: one page of notes (a note is a CRToDo), oldest first.
- `list_vacancies(qualifier: str | None = None, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crVacancyPage: one page of vacancies (CRVacancy), oldest first.
- `ping() -> dict` — POST /graphql/v1/graphql — crEmployeePage: free read, one row count. Verifies the credentials, tenant and candidate read access (the BYOK probe).
- `search_candidates(qualifier: str, page: int = 0, page_size: int = 100) -> list[dict]` — POST /graphql/v1/graphql — crEmployeePage: one page of candidates matching a required qualifier, e.g. `emailAddress = 'jane@acme.example'`.
- `update_candidate(candidate_id: str, payload: dict) -> dict` — POST /graphql/v1/graphql — crEmployeeUpdate: update a candidate (CREmployeeRequest, e.g. {"mobileNumber", "city"}).
- `update_company(company_id: str, payload: dict) -> dict` — POST /graphql/v1/graphql — crCompanyUpdate: update a company (CRCompanyRequest, e.g. {"phoneNumber", "url"}).
- `update_contact(contact_id: str, payload: dict) -> dict` — POST /graphql/v1/graphql — crUserUpdate: update a contact person, e.g. link it to its company or give it the contact role.
- `update_match(match_id: str, payload: dict) -> dict` — POST /graphql/v1/graphql — crMatchUpdate: update a match's notes or move its pipeline status.
- `update_vacancy(vacancy_id: str, payload: dict) -> dict` — POST /graphql/v1/graphql — crVacancyUpdate: update a vacancy (CRVacancyRequest).

<!-- API-SURFACE:END -->
