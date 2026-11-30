# Recipe — Campaign plays (sequence cadences) + the "confirm cadence first" rule

**Use when:** about to build an outreach sequence (Lemlist, etc.). The cadence shape is the **client's call**,
not an assumption — so **always prompt the user with a few example plays and confirm before building.**

## 🔒 Rule: confirm the cadence before building a sequence
1. **Never assume the channel.** Default to what the data + client supports: **no email on the leads → LinkedIn-only**;
   candidate acquisition → LinkedIn + personal email (never work email — see provider-precedence).
2. **Prompt the user** with 2–4 example **plays** (below) — let them pick or tweak (steps, delays, branching).
3. Only then build it — no sender, no leads, and **paused**. Creating a campaign over the API does not give
   you a draft: `lemlist_create_campaign` returns `state: "running"` (no parameter on that endpoint yields
   a draft), so **pause it immediately after creating it** and confirm the state before adding any step. Once the user
   has confirmed the cadence and the campaign is paused, building the steps is not separately gated — that
   includes the **message-bearing** types (`linkedinInvite` notes, `linkedinSend` and `email` bodies). A
   paused or draft campaign **sends nothing**; `start_campaign` is the send gate. Steps only — pushing leads
   into the campaign stays gated, and on a campaign that is actually sending its steps go out to the leads
   already enrolled, so editing them is a send: pause first, or gate it.
4. Write the message-bearing steps from [`../messaging-frameworks.md`](../messaging-frameworks.md): the
   framework for the use case, its length limits and its follow-up angles.

## Example plays (offer these)
**A — LinkedIn-only: connect → messages** (no email at all)
```
D0 linkedinVisit → D1 linkedinInvite (no note)
 └ IF linkedinInviteAccepted within 3d → linkedinSend ×3 (D0, +2, +3)
```
**B — LinkedIn-first + email fallback (multichannel)**  ← used for the acme-corp campaign
```
D0 linkedinVisit → D1 linkedinInvite (no note)
 └ accepted within 3d  → linkedinSend ×3 (if email on file: LinkedIn first, email only if no reply)
 └ fallback (not accepted in ~5d) → email-only sequence (fires only when a lead has an email)
```
**C — Email-only (BD / work email OK)**
```
D0 email → +3 email → +5 email   (work email; not for candidate acquisition)
```
**D — LinkedIn linear (no branching)** — simplest/most reliable
```
D0 linkedinVisit → D1 linkedinInvite → D4 linkedinSend → D7 linkedinSend
```

## How to build it in Lemlist (verified live 2026-06-02)
- `create_campaign(name, timezone=...)` → returns `_id` + `sequenceId` (auto-empty sequence, **no sender**).
- Linear steps: `add_sequence_step(seqId, type, subject?, message=<HTML/text>, delay=<days>)`.
  LinkedIn types: `linkedinVisit`, `linkedinInvite` (note via `message`, omit for no-note), `linkedinSend` (`message`).
- **Branching:** `add_conditional_step(seqId, "linkedinInviteAccepted", delay_type="within", delay=3)` →
  returns `conditions: [{sequenceId: <accepted branch>}, {sequenceId, fallback:true}]`. Add follow-ups into
  **those branch sequence ids**. `delete_sequence_step(seqId, stepId)` to remove (needs seqId in path).
- ⚠️ **SourceWhale has NO create-campaign API** (UI-only) — for SourceWhale, prompt the user to build the cadence in the app first (see `provider-playbooks/sourcewhale.md`). Lemlist is fully API-buildable.

## Worked example (Play B)
campaign `cam_acme00000000001` · main `seq_acme00000000main` (visit→invite→conditional) · accepted branch
`seq_acme0000000accept` (3 linkedinSend) · fallback `seq_acme0000000fallbk` (empty — email branch, leads have no email).
