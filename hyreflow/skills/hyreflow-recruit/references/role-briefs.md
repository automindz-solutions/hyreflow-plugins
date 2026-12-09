# Role briefs (a note on the job in the CRM)

A client's job ad leaves out the brief: why the role is open, the real must-haves, who to target and avoid.
A role ends, so its brief lives on the job in the workspace's CRM, not in the second brain: it closes with the
job, and it never counts toward the brain's note limit. What holds for the client in general (language, remote,
the kinds of profile they always turn down) still goes in the client's brain note: [`client-preferences.md`](client-preferences.md).

## Which CRM

The same steps hold for every CRM. Use the one the workspace works in: the Hyreflow CRM when it is on, otherwise
the connected recruiting CRM or ATS. Before the first call, read that tool's playbook
(`../provider-playbooks/<tool>.md`, e.g. [`hyreflow-crm.md`](../provider-playbooks/hyreflow-crm.md)) for three
things: how to find a job, how to add a note linked to a job, and how to read a job's notes back.

- **A note on the job, not beside it.** The note must be linked to the job itself (the job, vacancy or
  opportunity id). A note that only sits on a contact, candidate or company is not a role brief.
- **No way to note a job** (the playbook has no job-linked note, or no CRM is connected): apply the brief for
  this run only and say in one line that it was not saved, and why.

In the Hyreflow CRM: reads (`search`, `list`, `timeline`, `note_types`) go through `hyreflow_crm_search` and
writes (`add_note`, `create_job`, `update_job`) through `hyreflow_crm_execute`, each with the action as
`method`; the note links to the job with `vacancyId`.

## The brief

- One note on the job, title `Role brief`, text starting with the line `Role brief`. If the CRM asks for a note
  type (the Hyreflow CRM's `note_types`, a tenant's own type ids), use the one meant for general notes.
- Sections: Why it's open, Must-haves, Nice-to-haves, Deal-breakers, Target companies, Avoid companies,
  Put forward / rejected (the kinds of profile and the reason), Search filter (the titles, locations, skills,
  keywords and seniority you turn into the `people_search` payload). A CRM's job page usually shows a note as
  plain text, so write each section as a `Label:` line with its points under it as `- ` lines, never `#`
  headings or bold.
- Never a named person anywhere in it, not even in Why it's open ("replacing Jane"). Candidates are records of
  their own; a brief describes kinds of profile.
- The job's own fields (must-haves, description) stay the job's: change them only when the user asks.

## Read it first

When the user names a role for a shortlist or sourcing, find the job in the CRM by title and client, and read
its notes. The newest note that starts with `Role brief` is the brief. Apply it to the `people_search` payload
and the qualify must-haves, and say in one line what you applied. A job that is filled, closed or on hold is not
open: ask before applying its brief. The user's words in this chat win over the brief; if it clashes outright
with the client's note or ICP.md, ask the user which holds.

## Save it, propose only

When a task names a role whose job has no brief, or the user pastes a brief, JD or call transcript, offer ONE
short "Save a role brief on <title> at <client> in <CRM>?" and show the full text you would save, word for word
(a summary is not enough: the user approves the text that is saved). Write only on a clear yes. Saving writes to
the client's own system, so name the CRM every time.

- No job yet: offer to create the job with the brief when the playbook can, and add the note only once the user
  says yes to both.
- Update: treat notes as added, not edited. Read the newest brief again right before writing (a teammate may
  have added one), keep every line that still holds, and add the FULL brief as a new `Role brief` note.
- Close: when the user says the role is filled, lost or on hold, offer to set the job's status (the Hyreflow
  CRM's `update_job` with `FILLED`, `CLOSED` or `ON_HOLD`, or the CRM's own status). The brief stays on the
  job's history; nothing else to clean up.
