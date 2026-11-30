# Messaging frameworks — outreach copy by use case

Read this before you draft **any** outreach copy: a first line, an email, a LinkedIn note or message, or
the message-bearing steps of a sequence. It holds best-practice **defaults** for outreach copy and one
framework per recruiting / BD use case. [`writing-outreach.md`](writing-outreach.md) covers what comes
before the copy (qualify the list) and after it (confirm the cadence, then the sequencer); this file covers
the words.

This file is a starting point, not a rulebook. Apart from a short list of guardrails, everything here is a
default you use only when the user has not said what they want.

## 0) Whose preferences win

Use the first source that has an answer, in this order:

1. **What the user says in this conversation**: a template they paste, a length, a tone, a sign-off, a
   language, "no questions as the ask".
2. **Their saved preferences**: `ICP.md` when it exists, else the messaging and persona notes in their
   knowledge base (`hyreflow_knowledge_index` → `hyreflow_knowledge_read`, MCP only). Templates, voice and
   tone notes the user or their team saved there count as theirs.
3. **This file**, for anything neither of the above covers.

**Keep their preferences.** When the user corrects your copy or states a preference that should hold next
time ("always shorter", "we write in German", "sign as Max", "never mention salary"), show them the note you
would save, then save it with `hyreflow_knowledge_write` (on the CLI: add it to `ICP.md`). Every teammate's
agent reads it from then on, so save preferences that apply to the team, and ask when unsure whether it was
a one-off.

**When the user overrides a default, follow them.** You may mention the trade-off once, in one sentence
("longer first emails usually get fewer replies"), then write it their way. Never refuse, never keep
repeating the point, and never quietly drift back to the default in the next draft.

## 1) Guardrails: these always hold

Only three rules hold whatever the preference. If a request would break one, say which and offer the closest
version that does not.

- **Never invent a fact.** Every trigger and proof point is something you found, with its link and date
  kept beside the draft so the user can check it. A row with nothing true leaves its line blank and is
  flagged. No made-up headcount, placement, client, number or quote. A reshare is someone else's words:
  check the author before you quote it as theirs.
- **Nothing is sent without approval.** Show every draft beside its source; loading into a running campaign
  or starting one follows the approval gates in [`recipes/campaign-plays.md`](recipes/campaign-plays.md).
- **Never write to a candidate at their work email.** Their current employer can read it. Candidates get
  LinkedIn and personal email; work email is for BD contacts only (see
  [`references/provider-precedence.md`](references/provider-precedence.md)).

## 2) Defaults: use these until the user says otherwise

### The four parts
A first message built from these four parts, in this order. Drop a part rather than pad it.

1. **Trigger:** the one true, dated fact that is the reason you are writing *now* (a live ad, a raise, a
   departure, a promotion, a post). Name it in the first sentence, once, plainly.
2. **Consequence:** what that fact means for the reader's hiring. "You raised" is news every other sender
   also saw; "the round has to turn into a sales team by Q2" is a reason to talk.
3. **Proof:** one line that shows you can help with exactly that: a comparable hire, a candidate, a number
   from your market, or the reader's own words from a recent post. One line, not a capability list.
4. **Ask:** one low-friction question that is easy to answer and easy to decline. Offer something ("want
   the anonymised profile?", "worth sending two CVs?") rather than asking for a meeting.

### Content
- **Current over clever.** A live job ad and the current role are current at any age: a long-open ad is
  itself the signal. What counts as live, including how recently the listing must have been crawled, is
  set in [`recipes/repost-signal-to-bd.md`](recipes/repost-signal-to-bd.md). For events (a raise, a move, a
  promotion, a post, news) prefer the last 1–2 weeks and nothing older than 30 days. Skip old posts,
  anniversaries, founding stories and "looking back" posts, even when posted recently.
- **No template openers**: no "congratulations on…", "I came across your profile", "I hope this finds you
  well", a bare "just following up", or flattery of a profile or post. Every reader has seen them.
- **No self-intro**: no "I'm X from Y", "I specialise in…", "my niche is…", and no agency history. A
  concrete, dated placement ("I placed a … last month") is the proof line, not a self-intro. A connection
  note gives the trigger and a reason to connect, nothing about you.
- **Write to the person who feels the problem**: the hiring manager or team lead behind the vacancy, not a
  contact who has to pass it on.
- **Channel:** candidates on LinkedIn and personal email, BD contacts on work email or LinkedIn, and no email
  on the row → LinkedIn only. A candidate's work email is never used (§1).
- **Anonymise candidates in BD copy**: specialism, level, location and one quantified achievement, without
  their name or current employer. Name them when the user asks you to; if the user has not said the
  candidate agreed to be named, ask once before you do.
- **Keep it professional.** Lean on work facts, and leave out personal details (family, health, private
  life) unless the person shared them publicly and the user wants to use them. Avoid lines that suggest you
  are watching them ("saw you viewed my profile", "noticed you posted an hour ago").

### Length and format
| | Default |
|---|---|
| First email | 50–90 words, plain text, no link, image or attachment |
| Follow-up email | 15–50 words, in the same thread, one new reason to reply |
| LinkedIn connection note | under 200 characters, or no note; one or two sentences, no line breaks |
| LinkedIn message / InMail | under 400 characters; if the four parts don't fit, drop the consequence rather than squeeze the sentences |
| Layout (first email, LinkedIn message) | greeting on its own line, then short paragraphs of one or two sentences with a blank line between them: trigger and consequence, then proof, then the ask on its own line, and the sender's first name as the sign-off. Never one block of text. A follow-up: greeting, one short paragraph, the ask |
| Subject line | 2–4 words, lowercase, reads like an internal mail: the topic or the moment, not the pitch (`your controls hire`, `munich office`, `senior pm, available`). Build it from this person's signal; an example's subject is fine only when it genuinely fits |

Merge fields differ per sequencer (lemlist writes `{{firstName}}`, EmailBison `{FIRST_NAME}`), so take the
syntax from that tool's `provider-playbooks/<tool>.md` before you write a step. The `{{firstName}}` and
`{{senderFirstName}}` in the examples below are placeholders only: never send either token literally. Sign
off with the sequencer's own sender-name variable where its playbook names one, otherwise with the sending
mailbox owner's real first name (not the user's, when a teammate's mailbox sends the step). When the step
rotates across several people's mailboxes and the playbook names no sender-name variable, ask the user, or
leave the sign-off to each mailbox's signature; never hard-code one name. Load the researched first line as a per-lead custom variable so the
standing template stays fixed and only that line varies, and check the template actually uses the variable.

### Follow-ups
- **Each touch gives a new reason to reply.** The strongest follow-up makes the ask *easier* ("easier
  version: tell me the one role you're stuck on and I'll come back with two profiles"). Other angles: a second
  proof point, or a market number (time-to-fill, salary band) for the role.
- **BD: 2–3 touches. Candidates: 3–4 touches.** 3–6 days apart. Breakup emails and calendar links in the
  last step rarely help.
- The cadence itself is always the user's call: [`recipes/campaign-plays.md`](recipes/campaign-plays.md).

### Variations: let the user pick
- **Show 2–3 versions of the first message for each message type** (email, connection note, LinkedIn
  message), written for one lead, and ask which one the user prefers before you write the follow-ups or
  the rest of a list. If the user also has to pick a cadence, ask both in one question. When the user asks
  for a single version or gives you a template (§6), show one version, in the template's wording; offer
  variants of the researched line only if they would help.
- **Make the versions differ in approach, not wording.** For example, lead with the trigger, lead with the
  person's own words from a recent post, or lead with the proof; or offer a different ask. Every version
  follows the defaults and the guardrails. If fewer true approaches exist (no recent post, one proof
  point), show fewer versions rather than reach for an old or invented hook.
- **Label each version** with a line saying what makes it different. The label is for the user and is
  never part of the message or a sequence step.
- **Write the rest in the chosen style.** Once the user picks, write the follow-ups and every other lead
  in that style. When the first lines are written per row by an AI step, the chosen version becomes that
  step's instruction.
- **A scheduled or unattended run has no one to ask.** Use the saved style, or else these defaults, write
  one version per lead, and stage the drafts for approval.
- **Keep the choice.** If the pick says something that should hold next time ("lead with their post", "no
  question as the ask"), offer to save it as a preference (§0). With a style saved, the versions vary
  within that style.

## 3) Pick the framework

Hyreflow users write from two positions, and the frameworks follow them:

- **Agency recruiters** work both sides: BD to hiring managers, and outreach to candidates. Every framework
  below applies.
- **In-house recruiters / TA teams** do not sell to clients, so the BD frameworks do not apply. They use the
  candidate frameworks, written as the employer: "we" and "our team" instead of "my client", "we hired"
  instead of "I placed", and the company named openly.

| Use case | Trigger you cite | Who you write to | For |
|---|---|---|---|
| [Open job, BD](#open-job-bd) | a live job ad | the hiring manager | Agency |
| [Open job, candidate](#open-job-candidate) | the role + their recent work | a passive candidate | Agency, in-house |
| [Backfill hiring](#backfill-hiring) | someone left a seat that has to be refilled | the leaver's manager | Agency |
| [New leavers](#new-leavers) | someone just left or is between roles | the leaver | Agency, in-house |
| [Promotions](#promotions) | a recent promotion | the promoted person | Candidate side: both · BD side: agency |
| [Speccing](#speccing) | an available strong candidate (MPC) | a hiring manager with a fitting need | Agency |
| [Funding alerts](#funding-alerts) | a funding round | the leader who has to hire on it | Agency |
| [News alerts](#news-alerts) | expansion, acquisition, launch, leadership hire | the leader the news lands on (BD), or people at that company (candidate) | BD side: agency · candidate side: both |

Several triggers on one account? Lead with the strongest and most recent; a second signal may support the
consequence line, never a list of three. Several people at one account? Give each a different angle, or
write to one: identical openers compared over coffee look worse than none.

The examples use placeholder people and places. They show the shape; never send one verbatim.

## 4) The frameworks

### Open job, BD
**For:** agencies. **When:** a company advertises a role in your niche. Strongest when the ad has been open
30+ days or was reposted (see [`recipes/repost-signal-to-bd.md`](recipes/repost-signal-to-bd.md)).
**Shape:** the role and how long it has been live → why that role is hard right now (market, location,
skill scarcity) → one comparable placement or a candidate you already know → "worth sending two profiles?"

> **subject:** your controls engineer role
>
> Hi {{firstName}},
>
> Your controls engineer ad in Leeds has been live since early March. That profile is scarce up there:
> most of the people who fit sit at two integrators and rarely apply to ads.
>
> I placed a similar engineer at a Bradford manufacturer last month and know two more who would talk.
>
> Worth sending their anonymised profiles over?
>
> {{senderFirstName}}

**Follow-ups:** (2) the easier ask: "or tell me the one must-have the ad doesn't say and I'll check who
fits". (3) a market number: typical time-to-fill or salary band for that role in that city.
**Avoid:** telling them their ad is bad, your agency's history, roles they are not hiring for.

### Open job, candidate
**For:** agencies and in-house. **When:** you are filling a role and the person fits it.
**Shape:** one specific fact from their recent work → the role in concrete terms (level, scope, sector,
location, what changes for them) → "open to a quick chat?"

> **Agency:**
>
> Hi {{firstName}},
>
> Your post on moving the plant to predictive maintenance last week is exactly the work a Leeds
> manufacturer wants to scale: a lead controls role, team of four, hybrid.
>
> Open to a short chat about it?
>
> {{senderFirstName}}
>
> **In-house:**
>
> Hi {{firstName}},
>
> Your post on moving the plant to predictive maintenance last week is the project we are about to start
> at Acme in Leeds. We are hiring the lead for it, team of four, hybrid.
>
> Open to a short chat?
>
> {{senderFirstName}}

**Follow-ups:** (2) one more concrete detail (salary band, team, the problem they would own). (3) a short
close that leaves the door open. A salary range is optional: specifics about the role tend to matter more
than the number.
**Avoid:** "great opportunity", leading with their current employer's name.

### Backfill hiring
**For:** agencies. **When:** a senior person in your niche left an account (news, a LinkedIn move, a placed
candidate who moved on), and the seat is open or about to be. Aim to land in the first 2–3 weeks.
**Shape:** the vacated seat as a plain fact → what an empty seat in that team costs now → one profile or a
comparable placement → "is the search already covered?"

> **subject:** your head of finance seat
>
> Hi {{firstName}},
>
> I understand the head of finance seat in Munich has been open since last month. With the year-end close
> coming, that usually lands on your desk until it is filled.
>
> I know two finance leads who closed group accounts at a similar size and would consider a move.
>
> Is the search already covered, or worth a look at their profiles?
>
> {{senderFirstName}}

**Follow-ups:** (2) an interim or contract option if you offer one. (3) a short note that you will keep them
in mind for the team below the seat.
**Avoid:** contacting the leaver about their old seat, guessing why they left, naming them if the move is
not public.

### New leavers
**For:** agencies and in-house. **When:** someone in your niche just left a role, was affected by a
layoff, or shows they are between roles. For the layoff case see
[`recipes/layoff-signal-to-poach.md`](recipes/layoff-signal-to-poach.md).
**Shape:** the move in one neutral clause → one or two concrete roles (or a market read) that fit their
background → "would a quick call help?"

> **Agency:**
>
> Hi {{firstName}},
>
> I saw you have wrapped up at Acme. Two of my clients in Hamburg are hiring payments product leads right
> now, both with the scope you ran there.
>
> Would a quick call help to see if either fits?
>
> {{senderFirstName}}
>
> **In-house:**
>
> Hi {{firstName}},
>
> I saw you have wrapped up at Acme. We are hiring a payments product lead in Hamburg with much the same
> scope you ran there.
>
> Would a quick call help to see if it fits?
>
> {{senderFirstName}}

**Follow-ups:** (2) one more detail on the role or a market read. (3) offer to stay in touch.
**Avoid:** "sorry to hear", mentioning a layoff they did not post about themselves.

### Promotions
**For:** candidate side, agencies and in-house; BD side, agencies. **When:** someone in your niche was
promoted in the last 30 days.
**Candidate side** is a reconnect, not a job pitch: the new scope in one clause → something useful for the
new role (market intel, a salary benchmark) → a question.

> Hi {{firstName}},
>
> You now run the whole data platform at Acme rather than one squad. If it helps while you plan the team,
> I can send what senior data engineers in Berlin are asking for right now.
>
> Useful?
>
> {{senderFirstName}}

**BD side:** the new remit → the team it usually forces them to build → one profile or placement → a question.

> **subject:** building the platform team
>
> Hi {{firstName}},
>
> A platform-wide remit usually means hiring a platform lead below you before anything else, and that hire
> tends to take longest because the good ones are rarely on the market.
>
> I placed one at a Berlin fintech in the summer and know two more open to a move.
>
> Worth sending their profiles?
>
> {{senderFirstName}}

**Follow-ups:** (2) one profile summary or a benchmark number. (3) a short close.
**Avoid:** opening with congratulations, pitching a move away from a role they just took.

### Speccing
**For:** agencies. **When:** you represent a strong, available candidate (MPC) and target companies that
fit them, with or without an open ad. Build the anonymised profile first
([`recipes/cv-to-jobs.md`](recipes/cv-to-jobs.md); for a multi-company send,
[`recipes/candidate-led-bd-campaign.md`](recipes/candidate-led-bd-campaign.md)).
**Shape:** say plainly it is about a person, not their ad → the candidate in one line (specialism, level,
location, one quantified achievement) → why this company, tied to a dated signal → "want the anonymised
profile?"

> **subject:** senior pm, available
>
> Hi {{firstName}},
>
> Not about an open role, about a person. A senior product manager in Munich who took a B2B payments
> product from launch to 40,000 merchants is open to a move this quarter.
>
> With your new merchant team announced last week, I thought of you first.
>
> Want the anonymised profile?
>
> {{senderFirstName}}

**Follow-ups:** (2) a second proof point about the candidate. (3) a close, asking to stay in mind for
similar people.
**Avoid:** attaching a CV, sending one candidate to two direct competitors without telling the candidate.

### Funding alerts
**For:** agencies. **When:** a company in your ICP raised in the last 30 days. See
[`recipes/funding-to-bd.md`](recipes/funding-to-bd.md).
**Shape:** the round, with amount and date, in one plain clause → the hires it forces (name the functions)
→ one comparable placement → a question.

> **subject:** after the series b
>
> Hi {{firstName}},
>
> The €30m Series B from last week usually has to turn into a sales team before the next board meeting.
> The first two hires, a head of sales and senior AEs who know the DACH mid-market, are the slow ones.
>
> I placed both for a Munich SaaS company earlier this year and know two people who fit your market.
>
> Want their anonymised profiles?
>
> {{senderFirstName}}

**Follow-ups:** (2) the easier ask: "or send me the one role you'd fill first". (3) a hiring-market number
for that function.
**Avoid:** a congratulations opener: everyone who saw the announcement sends one.

### News alerts
**For:** BD side, agencies; candidate side, agencies and in-house. **When:** expansion (new office, new
market, reported headcount growth), an acquisition or restructure, a product launch, or a new leader hired.
One news item per message.
**BD shape:** the news in one plain clause → its hiring consequence for *this* reader (a new office needs a
local lead, an acquisition needs integration roles, a launch needs the team that sells it, a new leader
rebuilds a team) → one proof line → a question.

> **subject:** the vienna office
>
> Hi {{firstName}},
>
> The Vienna office you announced last week will need someone local to build the sales team before
> anything else, ideally a person who already knows how Austrian mid-market buyers decide.
>
> Two people I know there have done exactly that for a SaaS company your size.
>
> Want their anonymised profiles?
>
> {{senderFirstName}}

**Candidate side** (people at the company in the news): keep it quiet and neutral, never open with the deal
or the restructure; lead with the role you have.
**Avoid:** quoting a headcount you cannot source, treating news older than 30 days as news.

## 5) Before you show the drafts
Check every draft, then show the user each one beside its fact, link and date.

- [ ] Every fact is true, sourced and dated.
- [ ] The user's own instructions and saved preferences are applied where they differ from the defaults.
- [ ] Otherwise: trigger first and current (a live ad at any age, an event under 30 days old), its
      consequence next, one proof line, one easy ask.
- [ ] No template opener, no self-intro.
- [ ] Length, subject and layout match the user's preference or the defaults: short paragraphs with line
      breaks, the ask on its own line.
- [ ] Written in the target market's language (see [`recruiter-craft.md`](recruiter-craft.md) §A), with
      proper nouns as they appear on the profile.
- [ ] 2–3 versions of the first message for each message type, for one lead, each labelled with how it
      differs, and one question asking which the user prefers (unless they asked for a single version,
      gave a template, or nobody is there to ask).

## 6) The user's own templates and new use cases
- **A template the user or their team gives you replaces the example** for that use case. Keep its wording,
  fill it from the facts you found, and offer to save it to their knowledge base so it is used next time.
- **A new use case** gets the same fields as the ones above: **For**, **When** (the trigger and its
  source), **Shape**, one short example, **Follow-ups** and **Avoid**.

## Where the defaults come from
Interest-based asks beat meeting asks on cold first touches (Gong Labs). Cold emails of roughly 20–90 words
get the most replies, and plain text outperforms HTML (Hunter, State of Cold Email 2025). Recruiter messages
under 400 characters get the most replies (LinkedIn Talent Solutions). Candidate replies keep coming through
the fourth or fifth touch and flatten after that (Gem). The trigger → consequence → proof → ask shape follows
Josh Braun's cold email method.
