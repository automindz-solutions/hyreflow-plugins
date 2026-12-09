# Second brain — read the fitting notes first, offer to save after

The skills hold the general how-to. The second brain holds what is specific to this agency: its candidate
personas, proof, angles, client ICPs. Read it at the start of a task so the run starts from the agency's own
words, and offer to add to it afterwards so the next run starts smarter. It needs the `hyreflow_knowledge_*`
tools (an MCP connection). On the CLI there is no brain: say so, and keep using `ICP.md`.

## When to read

At the start of any new task or chat that is a shortlist, sourcing, outreach, BD / TAM or qualify run, and
whenever the user names a client. The client's own `ICP.md` wins when it exists (see the ICP qualify gate in
`SKILL.md`); read the brain for what it does not cover.

## Which notes fit the task

Read only the notes that fit. Reading everything dilutes the run.

| The task is | Read these notes (folder) |
| --- | --- |
| Shortlist, sourcing | Candidate personas, and the persona's note in Search filters (it feeds the `people_search` payload), Pains |
| Outreach, messaging | Angles, Pains, Triggers, Proof, `linkedin-posts` (Company) for the agency's own voice, and the sender's own voice note in Voices (`voice-<member>`, else `voice-team`) |
| BD, TAM, qualify | Client ICP, Client personas, Offers, Desks (an in-house team has none of these: read Candidate personas) |

An `imported-*` note (folder Imported) is the user's own file: weigh it like `ICP.md`. The index gives each
note's `type` and `status`. A `draft` of a built type (not `note`, not `imported`) was built from their public
site and is a guess: confirm it with the user before relying on it. A note the user said yes to is `active`
and is their own words, so use it.

## How to read

1. `hyreflow_knowledge_brief` once: the company, the client ICP, every candidate persona with its whole Search
   filter (an object, or the note's text once a user edited it: turn that text into the `people_search`
   payload yourself), the user's own voice note (else `voice-team`), and every other note except other members' voice notes as title and slug, each text cut
   to its first paragraph (the voice note whole). A card with `more: true` holds only part of its note: read it
   by slug when the rest matters. Archived notes are left out and a `draft` says so. With `persona` it keeps that
   one persona. `truncated: true` means detail was cut (`others_dropped` notes left the list: the index lists
   them): read what you need by slug.
2. `hyreflow_knowledge_read` only the notes in the matching row that fit this role, client or persona and that
   the brief lists but does not carry (or carries cut short), not every note in those folders;
   `hyreflow_knowledge_search` when the user names a topic the table does not cover.
   `hyreflow_knowledge_index` is for browsing every note with its folder, tags and dates.
3. Say in one line which notes you used ("Using your Candidate personas and Pains notes."), then carry on.

When the brief (or the index) returns a non-empty `gaps` list and the user starts a shortlist, sourcing, outreach or BD task, offer
at most three short questions about the gaps that matter for this task, the most useful first (a "persona X has no
search filter" gap is one to offer building: title that note `Search filter: <persona title>`, in Search filters).
Skip it if the user declines or is in a hurry, and never block the
search. Save each answer only on a clear yes, as an `active` note in that section's folder, showing the exact text
first.

## Offer to save (propose only)

Offer after a run the user approved or liked (a good shortlist, a BD list they kept), or when they state
something durable about their agency ("we never place contractors", "our best proof is the 2-week fill").

- Make ONE short offer, "Save this to your second brain?", with the exact note text you would write.
- Wait for a clear yes. Never write on your own, and never write because the user said nothing. The one
  exception: the user themselves asked you to remember or save it ("remember that for next time"). Then save
  it and show them the text you saved.
- A note the build wrote (`company`, a persona, an angle) changes only when the user asks to change that note.
  A new rule or learning goes in a new note, in the folder that fits it.
- On yes, call `hyreflow_knowledge_write`. A new note is saved as `active` (the default): the user confirmed
  it, so there is no draft step. Pass no `type` (it defaults to `note`) and the `folder` from the table above
  that fits it (Candidate personas, Angles, Proof, Client ICP...), so the next run that reads that row finds
  it. A member may have renamed that folder: then use the folder its notes are in now
  (`hyreflow_knowledge_index`). For an existing note, read it first and merge: send the whole merged text,
  never overwrite what is there, and keep its folder. A built `draft` the user just confirmed becomes
  `active` (the ICP qualify gate in `SKILL.md` says the same).
- Folders have permanent ids. Renaming a folder is `hyreflow_knowledge_rename_folder` (current name, new name):
  the id and every note in it stay. Changing one note's `folder` with `hyreflow_knowledge_write` moves only
  that note into another folder, so never rename a folder by rewriting each note's folder.
- Never save one-off job details (a single role, a single deadline) or personal data about a candidate or
  contact. The brain holds patterns, not records. A single role's brief goes on its job in the CRM:
  [`role-briefs.md`](role-briefs.md).
- It is shared: every teammate's agent reads a saved note at once. That is why the user sees the exact text first.
- When the write returns `action: "pending"`, the user is a member and the note is NOT saved yet: tell them the
  change is waiting for the workspace owner or an admin to approve it on the Knowledge page, and that the note
  reads as before until then. Don't say it was saved. A 409 saying another member's change is waiting means
  that note can't take a second change until the first is reviewed: tell the user, don't retry.

## Boundary

How to do something (a recipe, a payload shape, a rule of the tools) belongs in a skill, never in the brain.
The brain only holds facts about this agency and its clients, plus each member's own writing style in Voices.
