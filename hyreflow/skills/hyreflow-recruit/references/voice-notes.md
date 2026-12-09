# Voice notes (the Voices group in the second brain)

Outreach should sound like the person sending it. Keep one note per recruiter in the second brain that holds
their writing style, read it before drafting their outreach, and build it only when they ask. The brain is shared,
so teammates can read a voice note: it holds style, never anything private. The CLI has no second brain: there,
keep a `voice.md` next to `ICP.md` in the project folder (not in a `hyreflow/data/` task folder) with the same
sections and the same rules.

## Who the user is

`hyreflow_knowledge_brief` finds the user's note by their Hyreflow account email; pass `email` only for the user's
own other address. Otherwise the user's email is the address their mail connector is signed in as,
or the one they give when you ask once in this chat ("Which email do you send outreach from?"). Never pick a
member's note by guessing: with no email, use `voice-team`.

## The note

- Folder `Voices` (a member may have renamed it: then the folder the other `voice`-tagged notes are in),
  tag `voice`, title `Voice: <email>`, slug `voice-<member>`: the local part of the email (before the `@`)
  lowercased, every run of characters that is not ASCII `a-z` or `0-9` turned into one hyphen
  (`jane.doe+work@acme.com` -> `voice-jane-doe-work`), no hyphen at either end, the whole slug (prefix
  included) at most 100 characters.
- `voice-team` is reserved for the team default (title `Voice: team`, set by the workspace owner): a member whose
  slug would be `voice-team` uses `voice-team-member` instead.
- Only a note tagged `voice` whose title is `Voice: <the user's email>` is the user's note. The brief
  (`hyreflow_knowledge_brief`) returns it as `voice`, matched by the `email` you pass, then their account email: pass `email` only for the
  user's own other address (never a colleague's mailbox), and a `voice-team` result means no note matched. To write one, find it in
  `hyreflow_knowledge_index` by that tag and title, and use the slug it has: two emails can give one slug
  (`jane.doe@` and `jane-doe@`), so the second one gets a short suffix (`voice-jane-doe-2`). Never read or write a
  note whose title is another email.
- Body = these sections, short: Tone, Length, Greeting, Sign-off (the closing words only, never the signature
  block), Phrases they use, Phrases they never use, Two example openers.
- Style only. Never store raw emails, and never a name, email address (apart from the title), client or company
  name, phone number or deal detail: the two example openers are rewritten with placeholders (`<first name>`,
  `<company>`, `<role>`).

## Build it (only when asked)

Only when the user asks ("learn my writing style"). Never offer or build it on your own.

1. Ask permission first: with it, the user's own agent reads 20 to 50 of the user's OWN sent emails through the
   user's own mail connector (Gmail or Outlook) in their client. Describe what it will read; never read
   anyone else's mailbox, and stop if there is no mail connector.
2. Write the summary in the sections above. Show the exact body.
3. Save only on a clear yes, as `active` (the user confirmed it, so there is no draft step), with
   `hyreflow_knowledge_write`, passing the `slug`, `folder` `Voices` and `tags` `["voice"]` explicitly. Check
   the index first: if the computed slug is already another email's note, add the suffix, because a write to an
   existing slug replaces that note.

The brain holds at most 500 notes in all: check `hyreflow_knowledge_index` before creating one and, if it would
not fit, say so.

## Update it

Read the note again right before writing (it may have changed), change what the user asked, and send the
FULL body back with `hyreflow_knowledge_write` (`body` replaces the whole text; the last write wins). Show the
exact new body and save only on a clear yes.

## Read it first

Before drafting outreach the user will send, `hyreflow_knowledge_read` the user's own note (found by tag and title
as above, suffixed slug included) with `view: full`, else `voice-team`, else write in the agency's voice from the brain (the angles, the proof and the
LinkedIn posts note if there is one). Say in one line which voice you used. The user's words in this chat win
over the note.

Never draft in another member's voice, even when a sequence sends from a colleague's mailbox: use `voice-team`
there, and say so.
