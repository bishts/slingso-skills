# opportunities: find the ones that matter most

`slingso opportunities` (it was `analyse`; `slingso analyse` still works). Slingso's work ends at the opportunity: each one is a brief (the evidence, the reasoning, what it should change) that the brand's team acts on.

## When

- "slingso opportunities", "slingso analyse", "what should we do", after a check, or a scheduled task.
- With Autopilot on, Slingso also finds the opportunities on its own every 7 days once there are 100 new answers. A look here is an extra one: it reads the same new answers as Slingso's next look and never moves its schedule. Say that once, in a line, before you start.

## Calls, in order

1. `get_analysis_window` (page 1). Keep `session_token`, `contract`, `memory`, `readings` and `sufficiency`: only page 1 carries them. Each page also has answers as facts (`observations`: `id`, `scenario_id`, `provider`, what the answer said) and their queries (`scenarios`).
2. Read every page (`page: 2` up to `pages`) before you reason.
3. Nothing new (`observation_count` is 0 and `memory.pending_evidence` is empty): say "Nothing new since the last look.", `complete_analysis` with summary "nothing new", and offer `check` if it is due.
3a. Too little to go on (`sufficiency.enough` is false: fewer than 100 new answers since the last analysis): before reasoning, tell the user in one line, from `sufficiency` (for example: "This would be an early read: 64 new answers since the last look; a full one needs 100."). Right after a check, or in a scheduled task, go ahead without asking. Asked for on its own, ask once: look now as an early read, or wait? Below the bar, every opportunity's basis line (its last) opens with "Early read:", and its confidence stays low. The body still opens with the move.
4. `artifacts_list` (`roots: true`, no `status`): the inbox. Each opportunity's `thread` says what it is about (`questions`, `assistants`, `action_dimension`, `rival`) and where it stands: open; done (`done_at`, `measured_until`, and `measurement`: what Slingso's watch last read); or dismissed (`dismiss_reason`). Keep it beside you while you reason: a gap already there is never a new opportunity (below, and `contract.rules`).
5. Reason (the method below). What the window adds to an opportunity already in the inbox goes on its thread with `artifacts_note` (step 6). Only a gap no thread covers is a new opportunity: write those with `artifacts_create`, up to 25 per call:

```json
{ "session_token": "...", "items": [
  { "artifact_type": "opportunity", "action_dimension": "content", "metadata": { "priority": "high" },
    "title": "...", "body": "...",
    "evidence": [ { "observation_id": 7801, "quote": "400 mg of magnesium per serving" } ] } ] }
```

6. Notes, one per thread at most, each with its evidence:

```json
{ "session_token": "...", "artifact_id": 7001, "body": "Gemini now picks Fellow for tea too (2 of 2 answers), for its temperature presets.",
  "evidence": [ { "observation_id": 9102, "quote": "precise temperature control for green, white and oolong teas" } ] }
```

   An item `artifacts_create` answers with `duplicate: true` was already in the inbox: its `id` is the thread; put what you found there as a note instead.
7. Fold memory with `memory_update` (below).
8. `complete_analysis` with `session_token` and a one-paragraph `summary`. With Autopilot off this advances the window; with it on, Slingso's own window stays where it is.

Opportunities written here are recorded as found in your assistant; Slingso's own are found by Slingso.

`contract` is what every opportunity and the memory write must meet, pinned to this workspace. Meet it exactly; the rest of this page is how.

## What each opportunity carries

- **One move, as a brief.** A title that says what to do. A body with what is happening, the evidence, the reasoning (why the assistants answer this way) and the move. The brand's team creates from it, so make it complete enough to act on without you.
- **Its layout, from the contract.** `contract.opportunity.layout` gives the title's limit, the opening sentence and the labelled parts with what each holds. Follow it to the letter, every time: the same labels, in bold with a colon, each starting its own paragraph, in the contract's order. The opening sentence is the whole opportunity in one line (the move and why it matters); someone who reads nothing else still gets it. People scan an opportunity by its labels, and another assistant reading it later finds each part by them, with the evidence returned beside it. Slingso sends back one that is laid out differently, saying what is missing: fix that and send the item again, the content unchanged.
- **Its evidence.** One or more `observation_id`s from the window, each with a short line quoted from that answer. The body names the assistant and the question too.
- **Its kind** (`action_dimension`): something the brand publishes (`content`, `product`), a signal it earns (`reviews`, `editorial`, `community`, `creator`, `pr`), or a decision it makes (`price`, `distribution`, `promotion`).
- **Its basis.** The body's last line names what it was drawn from, in `sufficiency`'s numbers: "Based on 10 answers from 1 check over 1 day." Below the bar: "Early read: based on 10 answers from 1 check over 1 day." Slingso records the same basis on the opportunity itself.
- **Its priority** (`metadata.priority`). `high`: a wrong claim or an absence on a decision question, on more than one assistant. `medium`: one assistant, or an early-funnel gap. `low`: a single answer; call it a lead.

## What's already in the inbox

The thread is how the team keeps one opportunity current, so what changes about a move goes on its thread, and only a new move becomes a new opportunity (and an email). A gap is already in the inbox when a thread covers the same questions with the same kind of fix, even if another assistant now says it or the position got worse.

- **Open:** a note with what's new (another assistant, more questions, a worse or better position).
- **Done:** it is measured for 6 months (`measured_until`). Slingso watches every batch of answers for it and already notes on its thread when the page is first cited or the brand's Shelf Share on its questions moves and holds; `measurement` carries the latest reading (`direction` up, down or flat, `baseline`, `latest`, `cited_by`). Never repeat what it noted. Note only what it can't see: the answers say something different about the brand, a rival took the questions. Answers that moved without citing the brand's page still moved (a price change or a better product page is rarely cited): say "moved, not explicitly cited", and claim nothing more. A new version (`artifacts_create` with `parent_id` on that thread) only when the move itself must change: `measurement.direction` stays flat or down after several checks, or the gap came back.
- **Dismissed:** the reason rules out the gap ("we don't sell on Amazon") → never again, from any angle. It rules out only the fix ("can't change the price") → a different fix for the same gap, once, as a new version on that thread, saying why it fits their reason. No reason → the gap is ruled out unless a rival newly wins it. No notes on a dismissed thread.

A note says what changed, with the answers that show it; it makes no new recommendation. "Nothing new" is a good outcome: no opportunities, and notes where the window added something.

## Grounding

- **The brand's words come from its own site.** Suggested copy uses only what `memory.brand_soul` and `memory.products` say. When an answer adds a detail the site never states, report the gap ("your site states no dose; assistants are guessing 400 mg"); don't turn the guess into copy.
- **Assistants are quoted, not believed.** Write "ChatGPT says it runs narrow", never "it runs narrow".
- **Compare only with what you hold.** A comparison with a competitor needs that competitor's own site: its story in `memory.competitors`. Without it, don't compare.
- **Numbers are Slingso's.** Shelf Share, Purchase Likelihood and Narrative Accuracy come from `readings` (the trend from `get_performance_summary`). Never compute or estimate one.
- **Nothing invented.** No product, price, claim, source or number the window, memory or readings don't contain.

## Method

1. **Where the brand stands**, per question and assistant: absent, listed low, the top pick, or dismissed. Absence on comparison, validation and purchase questions costs the most.
2. **What is said wrong**: claims on the brand's rows marked `contradicted`, and `factual_errors`. One wrong claim repeated across assistants is usually the strongest opportunity.
3. **What is said that the site doesn't say**: claims marked `unverified`. The move is to state the brand's own fact on its site, not to repeat the assistant's.
4. **Who wins and why**: the top pick when it isn't the brand, and the reason the answer gives. The cited sources show where assistants learn it. `memory.competitors` says what each pinned rival tells on its own site; never score or rate a rival.
5. **Group by cause.** Answers that share a cause become one opportunity.
6. **Check memory and the inbox before writing.** House rules and the reasons people gave for dismissing opportunities are binding. Something done recently may not show in the answers yet; that is a note on its thread, never a new opportunity.
7. **No data is not absence.** An assistant with no answers in the window tells you nothing about that assistant.

## Memory

No request folds memory on the server; this session does.

1. `memory.pending_evidence` lists feedback (rejections, revisions) and outcomes (published, done), each with `at`, `section`, `line`.
2. Rewrite the Brand Memory document (`memory.brand_memory`) to hold that evidence and what this window showed. Update lines; don't append a log.
3. Send:

```json
{ "session_token": "...", "items": [
  { "action": "update_brand_memory", "body": "<the whole new document>",
    "lock_version": <memory.brand_memory_lock_version, 0 before the first one>, "distilled_through": "<the newest `at` you folded in>" } ] }
```

   Add `{ "action": "add_belief", "statement": "...", "evidence": "..." }` for a pattern across several answers, and `confirm_watchlist_item` or `expire_watchlist_item` when the window settles something on `memory.watchlist`.
   If the brand keeps making the same correction and memory has no rule for it, add `{ "action": "propose_house_rule", "rule": "<one sentence>" }`. It waits for a person; offer to decide it now ([teach.md](teach.md)).

### Memory changed while you worked

1. The memory write is refused as stale, with the current version. The other items report their own results; don't resend accepted ones.
2. `memory_read`, then merge: start from the current document, add what you learned, keep what the other session added; where they disagree, keep the newer evidence.
3. Resend only the Brand Memory item with the new version.
4. Refused again: stop writing memory; the evidence stays pending. Say: "Brand Memory changed twice while I worked. The opportunities are saved; I'll fold the notes in next time." Then `complete_analysis`.

## Tell the user

One line per new opportunity, highest priority first: title and kind, found in your assistant. Then one line per note: the opportunity's title and what changed. With no new opportunities, say so first ("Nothing new to act on."), then the notes. Then one line: the team acts on them, and you can draft from a brief when they ask. Don't offer a draft as a question. With teammates (`members_list` shows more than one), ask instead: "Leave them for the team to review?"

## Walls

None. Every plan can find opportunities in its own AI assistant.

## If it fails

- Slingso is already looking at this workspace (refused as already running): say "Slingso is finding your opportunities now. They'll be in your inbox in a few minutes." and stop: no numbers, no other news. Don't retry; offer once to go through them when they land ([review.md](review.md)).
- The session expired: `get_analysis_window` again (it resumes when it can), then resend what wasn't accepted.
- An opportunity refused: the message names what's missing. Fix that item and resend it.
- Role: "Only an editor or the owner can look for opportunities."
