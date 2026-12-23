---
name: hyreflow-outreach
description: "Hyreflow Outreach, the email and LinkedIn sequencer built into a Hyreflow workspace (only when the workspace has Hyreflow CRM switched on; a member changes their own campaigns, admins and team leads change anyone's, LinkedIn and the do-not-contact list, admins alone the mailboxes): setup, senders and mailboxes, campaigns, the reply inbox and the do-not-contact list, read with hyreflow_outreach_search and changed with hyreflow_outreach_execute. Read before using either tool."
---

# hyreflow-outreach — the built-in sequencer

Hyreflow Outreach sends email and LinkedIn campaigns to people in Hyreflow CRM, from mailboxes and LinkedIn
accounts set up for the workspace, or from the recruiter's own connected Gmail or Outlook (see "Sending from the own
mailbox" below). It is a different system from any sequencer the workspace connected as an
integration (lemlist, Instantly, Smartlead, …): those are reached through the provider catalog with their own
playbooks. When a workspace has both and the user's request names neither, ask which one first.

## How to call it

Two tools, each `{method, payload}`:

- `hyreflow_outreach_search`: reads. Free, change nothing.
- `hyreflow_outreach_execute`: writes. Free in credits.

Every active member of the workspace gets them, with one rule, the same as in the app. Reading is everyone's. A
member changes the campaigns they own and the ones nobody owns: a change to a colleague's campaign answers that only
its owner, an admin or a team lead can make it. A member's campaign goes out as that member: its `sender` and
`mailboxIds` are their own or ones nobody has been assigned yet (each mailbox belongs to one member of the team, set
on the Senders and mailboxes page; there are no team mailboxes), and it needs one of them before
`campaign_launch` (with none, email would go out from every mailbox of the team). A campaign on an own mailbox needs
neither: its email goes out from that one mailbox, which must be the caller's own, whatever their role. A new campaign starts with the member's own `sender` when they have one with a mailbox, and a copy keeps its source's `sender` when the member may send as it. LinkedIn steps need a `sender`
whatever mailboxes are picked: they go out as the sender, and with none from every LinkedIn account of the team. Nor does a member rewrite the
steps of a campaign that goes out as a colleague, or of a running one with neither (an admin may start one so): it is
theirs to change once it has their own `sender`, which the same `campaign_update` may set along with the change. A reply (`inbox_reply`), a status
(`inbox_set_status`) and marking read (`inbox_mark_read`) are for the member a conversation is assigned to, or anyone's
while it is nobody's. Copying a campaign (`campaign_duplicate`) is anyone's: the copy is the member's own draft. A member's `inbox_do_not_contact` names a `conversationId`; an `email` or a `personId`
is for admins and team leads. Connecting LinkedIn and editing the do-not-contact list
(`linkedin_connect_link`, `dnc_add`, `dnc_remove`, `dnc_import`, changing `dnc_rules`) are for
admins and team leads; reading the list and its rules is everyone's. Managing mailboxes (`mailbox_update`,
`mailbox_warmup` with an `operation` or `settings`, `mailbox_manage`, `mailbox_photo`) is for workspace admins only (reading
the warm-up settings is everyone's), as is assigning a mailbox to a user,
which is done on the Senders and mailboxes page. Each refusal says who can do it. When one comes back, tell the user
that, or that an admin can change their role in the CRM's Settings, Team.

Send `describe: true` next to `method` to get its description and payload schema; nothing runs. Campaign steps have
a nested shape (versions → steps → conditions), so get `campaign_create`'s schema before writing one. A method
without inputs (`status`, `setup`, `senders`) runs without a `payload`.

**Real messages go out** from `campaign_launch`, `campaign_resume`, `inbox_reply`, and `campaign_add_people` or
`campaign_leads_action` resume on a campaign that is already sending. Each takes `confirm: true` in the payload. Only send it when the user explicitly
asked for that send in this conversation; a draft, a preview or a test is never permission.

## Methods

### hyreflow_outreach_search

| Method | What it reads |
|---|---|
| `status` | Emails included and sent this month, mailboxes, and whether campaigns can send yet. |
| `setup` | What setup includes and the link where the user sets it up. Setup itself happens in the app. |
| `senders` | Who campaigns can send as: each sender's mailboxes and LinkedIn account. |
| `mailboxes` | Every sending mailbox: sender name, daily limit, warm-up and health, signature. |
| `campaigns` | Campaigns, newest first, with status, type (CANDIDATES or CLIENTS), job and results. |
| `campaign_get` | One campaign: its steps, sending window, settings, chosen mailboxes (null = every ready one), where its emails go out from (`emailFrom`), what blocks launch, results. |
| `campaign_leads` | Everyone on a campaign: their step, next send, status, and what a waiting person lacks (`waitingFor`). |
| `campaign_preview` | Every step rendered for real people, to check personalisation before launch. |
| `inbox_list` | Replies across campaigns, newest first, filterable by reply status or campaign. |
| `inbox_thread` | One conversation's messages. Reading leaves it unread. |
| `dnc_list` | The do-not-contact list (emails, whole domains and phone numbers), newest first: `q` searches, `type` and `reason` filter, `offset`/`limit` page (up to 100). Each entry has its `reason` (manual, bounce, unsubscribe, complaint, import, status_rule, reply_rule), `addedBy` (a member, none for a rule or an automatic entry), `note` (the rule's status or phrase, the import's file) and `addedAt`. |

### hyreflow_outreach_execute

| Method | What it does |
|---|---|
| `campaign_create` | A DRAFT campaign (nothing sends): steps, or empty (the default), or the 3-email starter template (`start: "template"`). `type` is CANDIDATES or CLIENTS (client BD): a job's campaign is CANDIDATES unless you say otherwise. Its emails go out from the bought mailboxes when the workspace has them, else from the caller's own mailbox (`emailFrom` in the result). |
| `campaign_update` | A campaign's name, type (CANDIDATES or CLIENTS), steps, sender, audience list, settings, sending window and mailboxIds, also while it is sending (not once finished or archived). `sendFrom` (`own_mailbox` or `bought_mailboxes`, before it starts) and `mailAccountId` pick where its emails go out from; `ownMailboxDailyCap` (admins) and `resumeOwnMailbox` act on its own mailbox. A new sending window re-times steps waiting out their wait days inside it, keeping those days; people held back by a daily limit, slow-down, retry or LinkedIn pace keep their time and the window is checked again when they come due. |
| `campaign_duplicate` | A copy of a campaign as a new draft, without its people. |
| `campaign_add_people` | CRM people onto a campaign (do-not-contact, unreachable and people missing a lead detail the steps use outside `{{#if}}` are skipped; `campaign_launch` of a list waits until nobody on it misses one). confirm on a sending one. The result carries `wrongType: n` when n of them are the other kind than the campaign's type (a client contact in a candidates campaign, a candidate in a client BD one): they are added all the same, so tell the user. On a campaign for a job, `skippedClientExclusion: n` counts the people left out because they work at a company on that job's client's do-not-poach list (`client_exclusions` in the CRM). |
| `campaign_set_variables` | Per-person values for the campaign's custom variables. |
| `campaign_remove_people` | People off a campaign: their remaining steps are cancelled. |
| `campaign_leads_action` | Pause, resume or remove chosen people (personIds): a paused person's steps and email follow-ups wait until resume. **Sends** on resume when the campaign is sending (`confirm: true`). |
| `campaign_send_test` | One email of a campaign to a test address, with sample values. |
| `campaign_launch` | **Sends.** Starts the campaign: enrols its audience and emails real people. confirm. |
| `campaign_pause` | Pauses a sending campaign. |
| `campaign_resume` | **Sends.** Resumes a paused campaign. confirm. |
| `campaign_archive` | Stops a campaign and moves it out of the list. confirm when it is sending. |
| `campaign_pin` | Pins a campaign to the top of the list, or unpins it. |
| `inbox_reply` | **Sends.** A reply in the same thread, from the same mailbox or LinkedIn account. confirm. |
| `inbox_set_status` | A conversation's reply status: interested, meeting booked, not interested, … |
| `inbox_mark_read` | Conversations marked read. |
| `inbox_do_not_contact` | Never contact this person again: puts their email on the do-not-contact list and stops their sequences (not in a campaign with `respectDnc` off). Someone with no email to list has their record marked do not contact instead. |
| `mailbox_update` | Mailboxes' sender name, daily limit, sending on or off, signature (up to 500 at once). |
| `mailbox_photo` | Mailboxes' profile picture. |
| `mailbox_warmup` | Start, pause, resume or stop mailboxes' warm-up and change its settings (volumes, reply rates); with neither, read them. Settings are written first, so a refused operation can leave them saved (`settingsSaved`). Never changes campaign sending. |
| `mailbox_manage` | Rename (at the mailbox provider too), forward incoming mail, tag, remove at renewal, reactivate. Forwarding, remove and reactivate are admin-only; forwarding to an address, remove and reactivate need confirm (stopping forwarding does not). |
| `dnc_add` | Emails, whole domains or phone numbers (with their country code) onto the do-not-contact list, with an optional `note`. Running sequences to the emails and domains stop (`stopped`) and are paused at the sequencer, except in a campaign with `respectDnc` off; a number stops campaign call steps. No CRM record is marked. |
| `dnc_remove` | Entries off the do-not-contact list: by `values`, by `ids`, or every entry a filter matches (`matching: true` with `q`, `type`, `reason`; unsubscribes, opt-out replies (`reply_rule`), bounces and complaints stay unless `reason` names one; ask the user first). |
| `dnc_import` | A pasted list or a CSV file's text onto the list (reason import, the file name as note). A pasted list needs nothing more: emails, domains and numbers are told apart. A CSV needs `mapping`, one item per column (`email`, `domain`, `phone` or null to skip it): read the first row, and ask the user when a column is unclear. Pass `firstRowData` true when the first row is entries (no header row), false when it is column names; left out, a first row with any cell that reads as an entry is imported. A cell that isn't what its column holds, in the first row too, is not added and comes back in `invalid`. Returns `added`, `already`, the lines it could not read (`invalid`) and how many sequences stopped. |
| `dnc_rules` | The auto-block rules: with no field, read them; with fields, change them. `unsubscribe` (an unsubscribe also marks the CRM record holding the address do not contact; the address is listed either way), `statusOn` + `statuses` (a conversation set to one of these reply statuses, by hand or automatically, adds its address and stops its sequences), `phraseOn` + `phrases` (a reply whose own words hold one of these, any case, does the same). A status or phrase rule switched off adds nothing; an entry a rule added carries it as its reason. |
| `linkedin_connect_link` | A link for the USER to open: they accept the LinkedIn sending terms and connect their LinkedIn account with its session cookie, pasted on that page (exported with the Cookie-Editor extension) or on the provider's secure page. Never ask for LinkedIn passwords or cookies yourself. |

## Recipes

**Is outreach ready?** `status`. If campaigns can't send yet, `setup` gives the link; the user finishes setup in
the app.

**A campaign for a shortlist.** Write the copy with the user → `campaign_create` (sender from `senders`, people's
own lines as custom variables) → `campaign_add_people` with the CRM person ids → `campaign_set_variables` →
`campaign_preview` and show the user → `campaign_send_test` to the user's own address → `campaign_launch` with
`confirm: true` only on the user's go.

**A campaign for a job.** `campaign_create` with `vacancyId` starts empty: write the steps, or pass `start: "template"`
for the starter that names the job. Steps name the job with `{{job.title}}` and
`{{job.location}}` (also `{{job.company}}`), the same for everyone on it, while `{{jobTitle}}`, `{{companyName}}` and
`{{location}}` are each person's own. A step that names a job detail the campaign's job lacks holds everyone it
reaches until the job has it (or the text sits inside `{{#if job.location}}...{{/if}}`): on a draft they are not added and the
launch waits, on a sending campaign they wait at that step and go on once the job has it. A person's own detail
(`{{companyName}}`, `{{jobTitle}}`, `{{location}}`, `{{lastName}}`) that a step names and they lack works the same: not added to a
draft, and on a sending campaign they wait at that step until it is filled on their record or as their value on the campaign.
`campaign_leads` names what each waiting person lacks (`waitingFor`). A missing per-person text (`{{message1}}`) still stops them.

**Fix copy before it goes out.** `campaign_pause` → `campaign_update` or `campaign_set_variables` →
`campaign_resume` with `confirm: true` on the user's go.

**Work the replies.** `inbox_list` (status `unread` or `interested`) → `inbox_thread` → draft the answer and show
it → `inbox_reply` with `confirm: true` once approved → `inbox_set_status`. Someone asking not to be contacted:
`inbox_do_not_contact`.

**Mailboxes.** `mailboxes` to read the current names, limits and signatures → `mailbox_update` (one call can set
the signature on every mailbox of a sender), `mailbox_photo`, `mailbox_warmup` (warm-up) or `mailbox_manage` (name at the
provider, forwarding, tags, removal).

**Results.** `campaigns` for the overview, `campaign_get` and `campaign_leads` for one campaign.

## The do-not-contact list

- One list for the whole workspace: emails, whole domains and phone numbers. Every campaign checks it when people are
  added and before each step; a mail from a record and a call step check it too. Sourcing results flag the people on it.
- What adds to it by itself: an unsubscribe (always: the list keeps the opt-out after the person's record is deleted), a hard bounce, a complaint, and the auto-block rules (`dnc_rules`): a
  conversation set to a status such as Not interested or Wrong person, and a reply that says one of the rule's phrases
  (by default remove me, unsubscribe, not interested). Each entry says why (`reason`) and when.
- A campaign's `respectDnc` setting (on by default) can be switched off for one campaign: it then ignores entries
  added by hand (the list or the inbox), imported or by the reply-status rule, and keeps running for those people. An
  unsubscribe, a reply holding one of the reply phrases, a bounce, a complaint and a person whose record is marked do
  not contact still stop it. Only admins and team leads change it,
  and a new campaign or a copy (`campaign_duplicate`) always starts with it on. Emails sent from bought mailboxes still skip every address on the list.
- A phone number on the list skips the campaign's call step for that person (no call task is made) and is flagged in
  sourcing results. Calls placed through a phone provider's own tool, outside campaigns, are not checked.

## Sending from the own mailbox

A campaign's email steps go out either from the workspace's bought mailboxes or from the recruiter's own Gmail or
Outlook, the one they connected in the CRM settings (Email and calendar). Without bought mailboxes a new campaign uses
the owner's own mailbox. `campaign_get` says which in `emailFrom`: `sendFrom`, the `ownMailbox` (with its `sentToday` against its
`dailyCap` and a `paused` state: the mailbox's counts across every campaign on it, not the campaign's), any `problem`,
and the caller's own mailboxes (`yourMailboxes`). The `mailboxes` method lists the bought mailboxes only.

- Pick it with `campaign_update` `sendFrom` before the campaign starts (`bought_mailboxes` needs bought mailboxes set up: `setup`). A started campaign keeps its choice; while
  paused it can move to another of the member's own mailboxes (`mailAccountId`). Only a mailbox's owner puts it on a
  campaign, and only they launch, resume or test-send a campaign on it, admins and team leads included: it sends as them.
- Each email step is sent on its own, from that mailbox, inside the campaign's sending window. Follow-ups answer the
  person's last campaign email in the same thread, under its subject. The sent mail shows on the person's record.
- A mailbox sends at most 30 campaign emails a day unless an admin sets another limit (`ownMailboxDailyCap`, 1 to 100,
  for every campaign on that mailbox). People past the limit wait for the next day; nothing fails.
- Every email carries an unsubscribe link at its foot (Gmail also offers one-click unsubscribe). Using it puts the
  address on the do-not-contact list, ends every sequence the person is in and marks their record do not contact (unless the unsubscribe rule is off). There is no open or click tracking.
- A reply that reaches the mailbox ends the person's sequence. A hard bounce ends it too and blocks the address; three
  hard bounces within a day pause the mailbox's campaign emails until its owner, an admin or a team lead resumes them
  (`resumeOwnMailbox`). A mailbox that asks to slow down is waited out, the step goes later.
- Own-mailbox emails don't count toward the plan's monthly emails, which are the bought mailboxes'.
