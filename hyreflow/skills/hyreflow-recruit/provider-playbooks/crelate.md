---
name: crelate
description: "Read/write Crelate (recruiting ATS/CRM) — list/search/get contacts (candidates and client contacts), jobs and companies, create and update contacts, companies and jobs, add a contact to a job's pipeline at a stage, and add notes. Use when the user mentions Crelate, pushing candidates into the ATS, or reading jobs/companies/contacts. Keys: BYOK-only — the workspace connects its own Crelate API key."
---

# Crelate — Integration Meta Skill

HOW in `lib/crelate.py`. Docs: help.crelate.com/en/articles/4120534-api-key-management-and-documentation.

## Auth & config (API key)
- **Connect (BYOK):** dashboard **Integrations → Crelate** — paste the **API key**, then **Save and test**. CLI: `hyreflow byok set crelate --api-key <key>`.
- **Get the key in Crelate:** open **Your Profile & Preferences** (Settings → My Settings & Preferences) → **API Access** and turn on **Enable API Access**; the key is generated the first time you enable it. A user without the permission needs an admin to allow it: **Security → User Roles →** the role **→ Misc → API Access = Allowed**. API access needs Crelate's Business plan or higher.
- The key acts as the user who created it, so what it can read or write is that user's access. The owner's key is the workspace key. By default each member connects their own key (personal keys are on), so their work carries their own Crelate user; until a member adds theirs, Crelate won't run for them. If the workspace owner turns personal keys off (Integrations, then **Workspace key**), every member runs on the workspace key. Regenerating or disabling it in Crelate breaks the connection until the new key is pasted.
- Hyreflow paces all Crelate calls at 100 requests/minute (Crelate limits by caller IP, about 120/min). Each `list_*` call returns one page: `offset` from 0, `limit` at most 200 (a larger value is rejected, not trimmed); the `search_*` calls take `limit` at most 100. Keep raising `offset` while the response's `Metadata.MoreRecords` is true.

## Operations
Read: `ping`, `list_contacts` / `search_contacts` / `get_contact`, `list_jobs` / `search_jobs` / `get_job`, `list_workflow_statuses`, `list_companies` / `search_companies` / `get_company`, `list_notes`. Write: `create_contact`, `update_contact`, `create_company`, `update_company`, `create_job`, `update_job`, `add_contact_to_job`, `create_note`. Bulk: `create_contacts_batch`, plus the generic `batch` for get/search/update/create calls (see `crm-bulk-pushes.md`).

## Notes & guardrail
- **Vocabulary:** a Crelate *contact* is any person — a candidate and/or a client contact, told apart by `RecordType`. A *company* is an account, a *job* is a role, and a *workflow status* is a pipeline stage.
- **Filtering:** `list_contacts` takes filters such as `emails`, `phone_numbers`, `job_ids`, `record_types`, `statuses`, `tag_names`, `modified_after` and `sort_by`; `list_jobs` and `list_companies` have their own. `search_*` is a keyword search that returns summary fields only: use `get_*` for the full record.
- **`create_contact`** takes the record's own fields: `{"FirstName": "Jane", "LastName": "Doe", "EmailAddresses_Work": {"Value": "jane@acme.example", "IsPrimary": true}, "Websites_LinkedIn": {"Value": "https://www.linkedin.com/in/jane-doe"}, "PhoneNumbers_Mobile": {"Value": "+14155550123"}}`. Phone numbers are E.164 with the leading `+`. The call returns the new contact's id.
- **Duplicates:** Crelate answers a create that matches the workspace's duplicate rules with a 409. Check `list_contacts` with `emails` first, and update the match with `update_contact` instead of creating a second record.
- **Required fields** are configured per Crelate account, so a create can be refused for a field your account makes mandatory: create one record and read the error before a bulk push.
- **`update_contact`** is a partial update: only the fields you send change. `Tags` is replaced whole, so send the full list.
- **`create_company`** / **`create_job`** take the record's own fields. Company: `{"Name": "Acme", "Domain": "acme.example.com", "Websites_Business": {"Value": "https://acme.example.com", "IsPrimary": true}}`. Job: `{"Name": "Senior Engineer", "AccountId": {"Id": "<company id>"}, "Description": "...", "Locations_Business": {"City": "Dubai", "IsPrimary": true}, "Salary": 120000}`. Both return the new id. Check for an existing record first (`search_companies` / `list_companies` with `names`, `search_jobs` / `list_jobs` with `company_ids`) and update the match instead of creating a duplicate; a create retried after a 5xx may already have applied. A **206** reply means partly applied (some fields refused): read `Errors` (entries with `Code` 200 are only reports). Crelate marks no field required; **requiring `Name` is hyreflow's own rule**, so a call without one is refused before any request.
- **Job links:** a job's company is `AccountId` (`{"Id": "<company id>"}`), its hiring manager is `HiringManagerId`; there is no `CompanyId` or free-text location field. A job's pipeline stage is **read-only**: the only status-like writes are `IsOnHold` and `PlacementStatus`. `RecordType` and `PlacementStatus` are plain integers whose meanings Crelate does not publish in its API spec: read an existing record before setting them.
- **`update_company`** / **`update_job`** are partial updates: only the fields you send change; the reply's `Data` is true when applied (check it; `false` is returned, not raised, as with `update_contact`), and a `Name` sent must be non-empty. Pilot one record before bulk.
- **`add_contact_to_job`** puts a contact on a job's pipeline at a stage, named by exactly one of `status_name` or `status_id`. Read the stages with `list_workflow_statuses` first.
- **`create_note`** takes `{"Display": "Spoke on Monday", "ParentId": {"Id": "<contact id>", "EntityName": "Contacts"}}`, plus an optional `RegardingId` (`{"Id": "<job id>"}`) and `When`.
- There is no record delete.
- Production ATS writes — pilot one record, confirm, then bulk.

## Handoff
ATS write target: enriched candidates → `create_contact` (or `create_contacts_batch`), then `add_contact_to_job` to place them on a role; a new role → `create_company` (if not found) → `create_job` with `AccountId` → `add_contact_to_job`; reply or call notes → `create_note`.
Company-first BD: `list_companies` → each company's website → `hyreflow_native` career-page scraping for their open roles → contacts via the `people_search` waterfall.

## Bulk writes & rate limits

For large pushes use `create_contacts_batch`. It paces calls to the **100 req/min** default and returns
`{created, failed, total, elapsed_ms}`. See `crm-bulk-pushes.md` for the cross-CRM guide.
In a `batch` result, a `failed` row with `error_code` `INVALID_REQUEST` was refused before it was sent, so fix that row and run it again.

<!-- API-SURFACE:START (auto-generated by reference/_gen_api_surface.py — do not hand-edit) -->
## Callable surface
Call via the CLI: `hyreflow tools execute crelate <method> --payload '{...}'` (preview with `--dry-run`; `hyreflow tools get crelate <method>` returns the live contract + cost). Base: `https://app.crelate.com/api3`. Only the methods listed below are callable.

- `add_contact_to_job(job_id: str, contact_id: str, *, status_name: str | None = None, status_id: str | None = None) -> Any` — POST /jobs/{jobId}/contact/{contactId} — put a contact on a job's pipeline at a stage, named by exactly one of `status_name` or `status_id` (see list_workflow_statuses).
- `batch(method: str, calls: list, *, stop_on_error: bool = False) -> dict` — Batched get/search/update/create: run one method over many inputs, rate-limited. Each call is a value -> method(value), or {"args": [...], "kwargs": {...}} for multi-arg methods like update_contact(id, payload). Destructive methods (delete) are refused. See lib/_base.run_ops.
- `create_company(payload: dict) -> Any` — POST /companies — create a company; `Data` is the new id. Needs `Name` (our rule, not Crelate's).
- `create_contact(payload: dict) -> Any` — POST /contacts — create a contact; `Data` is the new id. Body is the record itself (FirstName, LastName, RecordType, EmailAddresses_Work: {Value, IsPrimary}, Websites_LinkedIn: {Value}, ...); the adapter wraps it as {"entity": ...}. A 409 means the workspace's duplicate rules matched.
- `create_contacts_batch(payloads: list[dict], *, stop_on_error: bool = False) -> dict` — POST /contacts for many records, one at a time, respecting the Crelate rate limit.
- `create_job(payload: dict) -> Any` — POST /jobs — create a job; `Data` is the new id. Needs `Name` (our rule, not Crelate's).
- `create_note(payload: dict) -> Any` — POST /notes — add a note. Body {Display: text, ParentId: {Id, EntityName: "Contacts"}, RegardingId?: {Id: job id}, When?}; the adapter wraps it as {"entity": ...}.
- `get_company(company_id: str) -> Any` — GET /companies/{id} — read one company.
- `get_contact(contact_id: str) -> Any` — GET /contacts/{id} — read one contact.
- `get_job(job_id: str) -> Any` — GET /jobs/{id} — read one job.
- `list_companies(*, offset: int = 0, limit: int = 50, **filters) -> Any` — GET /companies — one page (`limit` <= 200). Filters: names, emails, ids, parent_ids, record_types, modified_after, sort_by, fields.
- `list_contacts(*, offset: int = 0, limit: int = 50, **filters) -> Any` — GET /contacts — one page (`limit` <= 200). Filters (lists repeat the param): ids, emails, phone_numbers, external_primary_keys, job_ids, record_types, statuses, tag_names, owner_ids, modified_after, created_after, cities, states, zip_codes, sort_by (e.g. "CreatedOn asc"), fields ("FirstName,LastName").
- `list_jobs(*, offset: int = 0, limit: int = 50, **filters) -> Any` — GET /jobs — one page (`limit` <= 200). Filters: name, ids, company_ids, candidate_ids, owner_ids, statuses, published, job_codes, job_numbers, opened_after, closed_after, modified_after, sort_by, fields.
- `list_notes(*, offset: int = 0, limit: int = 50, **filters) -> Any` — GET /notes — one page (`limit` <= 200).
- `list_workflow_statuses(*, offset: int = 0, limit: int = 50, **filters) -> Any` — GET /workflowstatuses — the pipeline stages a contact can sit at on a job.
- `ping() -> Any` — GET /users/self — the user the API key belongs to (free read; used to test a connection).
- `search_companies(query: str, *, limit: int = 10) -> Any` — GET /companies/search — keyword search (`limit` <= 100).
- `search_contacts(query: str, *, limit: int = 10) -> Any` — GET /contacts/search — keyword search (`limit` <= 100); returns summary fields only.
- `search_jobs(query: str, *, limit: int = 10) -> Any` — GET /jobs/search — keyword search (`limit` <= 100).
- `update_company(company_id: str, payload: dict) -> Any` — PATCH /companies/{id} — partial update; only the fields sent change; `Data` is true when applied.
- `update_contact(contact_id: str, payload: dict) -> Any` — PATCH /contacts/{id} — partial update; only the fields sent change (Tags is replaced whole).
- `update_job(job_id: str, payload: dict) -> Any` — PATCH /jobs/{id} — partial update; only the fields sent change; `Data` is true when applied.

<!-- API-SURFACE:END -->
