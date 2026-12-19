# Changelog

Versions match `metadata.version` in `skills/slingso/SKILL.md`, the plugin's `version`
and the release tag.

## 0.6.26 (2026-12-19)

Needs the Slingso server that places Google and Meta ads per read (deployed with this tag).

- A pinned brand's ads come in the order to tell them: the ones still running first, then the newest. `competitors.md` says to keep that order.
- On Google, every ad to a pinned brand's own site counts as its own (`relation: own`), whoever pays for it (its agency, its arm abroad); "other advertisers to their site" are now Meta creators and affiliates.
- `competitors.md`: what each plan gets says Starter's AI-answer ads (weekly) and Growth's Google and Meta ads (daily), no longer "beta".

## 0.6.25 (2026-12-18)

Needs the Slingso server that reads pinned brands' Google and Meta ad libraries (deployed with this tag).

- On Growth, a pinned brand's intelligence carries `ad_libraries`: each platform's last read summed up (ads, their own, launched in the last 7 days, promotions, landing pages, campaigns, other advertisers to their site). A Google or Meta ad carries `relation` and `ad_url`.
- A pinned competitor product's intelligence (in `competitors_list` and `products_get`) carries `ads`: the ads run for that product in the last 30 days, by anyone, of the plan's sources, each with `relation`.
- `competitors.md` says how to tell the user; mocks carry the new wording of `competitors_list` and `products_get`.

## 0.6.24 (2026-12-18)

Needs the Slingso server with competitive ad intelligence by plan (deployed with this tag).

- A pinned brand's `intelligence.ads` follows the plan: the ads it runs in AI answers on Starter (weekly), and in AI answers, on Google and on Meta on Growth (daily), no longer Growth-only or beta. Each ad's `surface` says where it ran (the assistant, `google_ads` or `meta_ads`).
- Mocks: the new wording of `competitors_list`.

## 0.6.23 (2026-12-16)

Needs the Slingso server with the measurement watch (deployed with this tag).

- A done opportunity's `thread` carries `measurement`: what Slingso's watch last read for it (the brand's Shelf Share on its questions against the week before it was done, `direction` up, down or flat, and the assistants citing its page). The watch reads every batch of answers for 6 months and notes on the thread itself when the page is first cited or the position moves and holds.
- An analysis never repeats what the watch noted; it notes only what the watch can't see. A new version of a done opportunity when its measurement stays flat or down after several checks, or the gap came back.
- Evals: `analyse-inbox-notes` and the parity case `kettlecraft` gain a done opportunity the watch already noted (#7004), which takes no note. Mocks: the new wording of `artifacts_list`, the contract's done rule.

## 0.6.22 (2026-12-16)

Needs the Slingso server with notes on opportunity threads (`artifacts_note`, deployed with this tag).

- Before writing anything, an analysis reads the whole inbox (open, done and dismissed), each opportunity with what it is about (questions, assistants, kind of fix, rival) and where it stands. A gap already there is never a new opportunity: what the window adds to it goes on its thread as a note, with its evidence, and emails no one. An analysis had sent the same gap again as new because another assistant now said it, or because the position had worsened.
- Done opportunities are measured for 6 months: what the answers show about one is a note, and an answer that moved without citing the brand's page is "moved, not explicitly cited". A new version only when the move itself must change.
- Dismissed: a reason that rules out the gap ends it; one that rules out only the fix allows a different fix once, as a new version of that thread.
- Telling the user: the new opportunities, then the notes, or "Nothing new to act on." first.
- Evals: `analyse-inbox-notes` and the parity case `kettlecraft`. Mocks: `artifacts_note`, the new wording of `artifacts_list` and `artifacts_create`, and the contract's inbox rules.

## 0.6.21 (2026-12-08)

Needs the Slingso server that checks how a page was read (deployed with this tag): it sends back a ChatGPT page asked outside a temporary chat, ChatGPT links not read off its page, answers retold in other words, and (once) answers showing another market's prices.

- Google AI Mode is read in a signed-out or private window only: a signed-in window answers for the profile's country and history, whatever the VPN says. With no private window, Google is skipped and said so. A check through a VPN to the US had Google answer with Indian prices and stores.
- After a check, the assistant goes straight on to find the opportunities, saying when it is an early read, without asking first.
- Mocks: the new wording of `observations_create`.

## 0.6.20 (2026-12-08)

Needs the Slingso server that sends back answers a client wrote (deployed with this tag).

- Every answer is read on the assistant's own page in the browser, never written by the assistant running the check, even one of the same name. A question that can't be asked on its page is skipped and named, never answered. An assistant had answered a whole check itself, in under a minute, to finish the run.
- Finishing a run never means filling it in.
- Mocks: the new wording of `observations_create`.

## 0.6.19 (2026-12-07)

Needs the Slingso server that serves and checks an opportunity's layout (deployed with this tag). That server sends back an opportunity laid out differently, saying what is missing.

- An opportunity is laid out as the contract served with the analysis window says: a title within its limit, an opening sentence that is the whole opportunity in one line, then the labelled parts in bold, in order. Opportunities found in a user's assistant had drifted from labelled sections to undivided paragraphs, with titles up to 180 characters.
- An early read is said on the basis line at the end, so the body opens with the move.
- Mocks: the new wording of `artifacts_create`.

## 0.6.18 (2026-12-07)

Needs the Slingso server that checks the answer's text (deployed with this tag). That server sends back a row whose answer is retold, much shorter than the question's earlier answers, or shorter than when the row was first sent.

- The answer is copied from the page, never retold: the reason (Slingso measures the assistant's wording, not yours), one example of copied against retold, and a length check to run before sending. A check was recording summaries a fifth the length of the answers.
- A row sent again changes only what the reason named: the same answer, sources and products. An answer was halved between the first send and the second.
- A question's tab is closed once its row is accepted, so a run never piles up tabs on the user's computer.
- After a check, the assistant says the new answers are not analysed yet and asks to find opportunities from them, in the same message. Anything shown from an earlier analysis is named as such. A check was ending on the last analysis's opportunities, shown as its own.
- A scheduled task is written with one full prompt, word for word: the workspace with its brand, site and market, where the method is (the guide and its topics), the browser to use, and what never to do. A scheduled run starts with no memory of the conversation that made it, and an assistant had written its own short version.
- Mocks: the new wording of `observations_create`.

## 0.6.17 (2026-12-07)

No server change.

- Once started, a check in the browser is finished: every question on every assistant, without pausing to report, asking whether to continue or turning to other work. A run is done only when every answer is recorded or named as skipped, and the run is closed. An assistant was stopping part-way, claiming the work again and recording nothing.
- Answers are sent about five at a time in a browser check (it was 25), so a run that is cut short keeps what it has read.
- A run that has to stop says how many of how many are recorded and why, and picks up from there on "continue".

## 0.6.16 (2026-12-07)

No server change.

- A check never goes through the screen. It drives the browser through the assistant's built-in browser, its maker's own extension (Claude in Chrome, the ChatGPT extension for Chrome) or Playwright, and never by controlling the computer or through anything that asks the system for a permission (screen recording, accessibility, audio). ChatGPT's desktop app, without its Chrome extension, was asking the user for screen and audio access.
- Where the extension is missing, the assistant names it for the user to add, or offers the paste route or Autopilot, before any system prompt appears.

## 0.6.15 (2026-12-05)

No server change. The link rules of 0.6.8 to 0.6.12 rewritten, shorter, after two checks on them.

- Links have their own section in the browser guide: four things that must come back (every address whole, every card and sponsored tile accounted for, unread said and never hidden, a seller's link from that product's own panel), each with its reason. How to read them is left to the assistant and its browser.
- What was a rule about method (read the accessibility tree, never a script, wait ten seconds) is now three notes on what we have seen the tools do.
- The check guide no longer repeats what a sent-back row's reason already says.
- The paste route: whether an answer showed ads is read from the pasted text. The assistant was stopping to ask the user, and recorded nothing.
- ChatGPT: where the temporary-chat address asks for a login, the question is asked in a fresh signed-out chat, and the row's notes say so.

## 0.6.14 (2026-12-05)

Needs the Slingso server that takes `sources_read` (deployed with this tag). That server sends back a row with no cited source that does not say why.

- A row with no sources says why: `sources_read` is `none` when the page showed none, `unread` when it showed them and their addresses could not be read after opening them. ChatGPT's source chips were being left unopened and the row recorded as having no sources.
- Mocks: the new wording of `observations_create`.

## 0.6.13 (2026-12-05)

Needs the Slingso server that takes `url_found` on a product row (deployed with this tag). That server sends back another brand's product that has no `url` and does not say why.

- A product the page gives no link (named in plain text, or a card with no seller) is looked up on its maker's own site and sent with `url_found: "search"`, so a looked-up link is always told apart from one the answer showed. No page for that exact product: `url_found: "none"`.
- Mocks: the new wording of `observations_create`.

## 0.6.12 (2026-12-05)

- An opened product card is read from its own panel: wait until the panel shows the product's name (up to 10 seconds), check it is the product clicked, read the seller link from the panel's part of the accessibility tree, close it and see it gone. A fixed two-second pause and a "links new since the click" script left most ChatGPT products without their link, and gave one product another's.
- A card with no seller link is tried once more before it is named in `links_unread`.
- On ChatGPT every "Open …" button in the answer is opened: a card and a picture carry the same label, and only opening tells them apart.

## 0.6.11 (2026-12-05)

Needs the Slingso server that takes `reason` on an `entities` entry (deployed with this tag). That server sends back an entry that says `found: "none"` without it.

- A brand or store with no site is one the assistant searched for: `found: "none"` now carries `reason`, a few words on what the search showed. "none" was being sent without a search, so names an answer kept recommending never got their site.
- Mocks: the new wording of `observations_create` and the stand-in entry's `reason`.

## 0.6.10 (2026-12-05)

- Which browser a check uses, when the user names none: the assistant's built-in browser first, then its browser extension (Claude in Chrome), then Playwright, then a browser in the cloud. Playwright was first before.

## 0.6.9 (2026-12-05)

- A product card the page's tree shows without an address (Playwright shows Google's cards as buttons) has its link read from that element's `href`, so card links are kept in Playwright as well as in Claude in Chrome.

## 0.6.8 (2026-12-05)

Needs the Slingso server that takes `browser` on `claim_work` and `links_unread` on a product row (deployed with this tag). That server sends back an ad row with no `ad_url`, null included.

- Links are read from the page's accessibility tree, whole: a script run in the page can have its output cut or its addresses withheld, which left product cards and ads without their links. An address is never cut at `?` or `#`, and one written without its site gets the page's site.
- Every card and every sponsored tile is read, on every page. ChatGPT's product cards are opened for their sellers' links.
- A link the page has but the browser would not give is named in the row's `links_unread` (`url`, `card_url`, `ad_url`). Null alone means the page has no such link.
- `claim_work` is also given the browser the check runs in.
- Mocks: `claim_work`'s `browser` input and the new wording of `observations_create`.

## 0.6.7 (2026-12-05)

Needs the Slingso server whose `claim_work` takes `skill_version` and `skill_source` (deployed with this tag). An older server refuses the two inputs.

- Every check says which skill it runs on: `claim_work` is given the version of the skill or guide the assistant is following and where it read it (an installed skill, or `get_guide`). Slingso keeps both on the check.
- A conversation on an older version catches up without a new chat: the note that opens `claim_work`'s result says so, and the assistant reads `get_guide` and its check topics again and follows them from there, an installed skill included.
- Mocks: `claim_work`'s two new inputs.

## 0.6.6 (2026-12-03)

Needs the Slingso server with `competitors_dismiss` (deployed with this tag).

- Pinning shows the page: a suggested competitor is named with the link the answers gave for it, so the user can see it is the right one before it is pinned. They can answer with another link, which is pinned instead.
- Not a competitor: when the user says a suggested brand or product is not one, the assistant sets it aside (`competitors_dismiss`) and Slingso stops offering it, on the dashboard too.
- Mocks: the server's new tool (64 in all).

## 0.6.5 (2026-12-03)

Needs the Slingso server with `sellers_to_confirm`, `confirm_sellers` and `card_url` (deployed with this tag). An older server has neither tool and ignores `card_url`.

- Sellers to confirm: Slingso finds where the workspace's own products and its pinned competitor products are sold and asks the user which pages are right. The assistant lists them (`sellers_to_confirm`), asks, and records the answer (`confirm_sellers`); it never confirms on its own. Confirmed sellers give the right price, promotions and stock for the user's products and sharper intelligence on competitors.
- Notes from Slingso: a tool's result may open with a note before the data. Two today: the guide moved to a newer version (read it again and follow the new one), and seller pages wait to be confirmed.
- A product card's own link is recorded in `card_url`, copied before the card is opened, beside the seller link in `url`.
- Mocks: the server's two new tools (63 in all).

## 0.6.4 (2026-12-03)

- Personas: any plan can add them and attach them to questions, but a question is asked as its persona only on Growth with Autopilot on. The assistant says so when a persona is added or attached anywhere else (the server's messages and tool descriptions carry the rule).
- Autopilot cost estimates no longer multiply by personas: a question has one persona at most.
- Mocks: the server's new `personas_*`, `scenarios_create` and `members_invite` descriptions (Free is one person).

## 0.6.3 (2026-12-03)

- A product card whose link is only inside the panel it opens (Google's and ChatGPT's product cards) is opened, its first seller's link read as the product's `url`, and closed. Never a card inside an ad, and no seller link is followed.

## 0.6.2 (2026-12-03)

Needs the Slingso server whose extraction contract takes `ads_shown` (deployed with this tag). An older server ignores it.

- Ads are read, not missed. They load last, below the answer: a check waits for the whole page, goes to its end, and says on every row whether the page showed ads (`ads_shown`). A row without it comes back to be completed.
- A source's link is the address behind its chip, with its path. A chip's name or domain is never written as its link; a source whose address can't be read is left out.
- Shop buttons ("Shop at …", "Find … on Amazon", "Explore …") are places the answer sends the shopper (`destination_urls`), not cited sources.
- A product's `url` is its own page at its maker or a seller: the seller chip beside the product counts; the assistant's own product panel and a brand's home page don't.
- `purchase_channels` holds only places to buy the workspace's own brand or product. A store named for another brand's product, or inside an ad, stays on that product's row.
- A brand that sells only through its parent's or group's store has that store's site as its own.

## 0.6.1 (2026-12-03)

Needs the Slingso server whose extraction contract takes `entities` and `ad_url` (deployed with this tag). An older server ignores them.

- A check records links. Every link is read from the page (the target, not the text shown), never guessed: each product's own page (`url`), each cited source with its title and full link in `citations`, and on an ad row the link behind the ad in `ad_url`. An ad's link is never clicked or opened; Slingso follows it.
- `entities`: each brand on a product row and each store, with its own site and how it was found (`answer`, `search`, `none`). The row goes with what the answer links; `observations_create` rejects it naming the brands and stores Slingso doesn't know, and only those are looked up (a web search) and the row sent again, once. No web search: found `none`.
- Extraction fills every field the served schema lists, each list item in the entry shape the schema gives, and follows the schema's glossary and rules instead of restating them.
- `answer` is the text as shown, in full, never summarised or shortened. `captured_at` is the real time, or left out.
- Eval mocks: `_tools.json` is the server's `tools/list` again (`observations_create`, `get_extraction_schema`); the stand-in schema carries `entities` and `ad_url`. New eval `extraction-links-resend`; `extraction-ranked-with-ad` checks `ad_url`.

## 0.6.0 (2026-12-02)

Needs the Slingso MCP server with `get_guide` (deployed with this tag).

- The MCP alone is the whole install. The server serves this skill as a tool, `get_guide`: no topic returns the core guide, a command's topic its reference. Its instructions and `get_session` tell an assistant without the skill to read it first. Every assistant calls tools; few read MCP resources or SEP-2640 skills on their own.
- The setup prompt gives only what an assistant can't find out itself (the MCP's name, URL, transport and sign-in) and leaves how to add it to the assistant: no per-assistant steps, plugin, zip or skills folder. The Claude plugin and the release zip stay, optional, for slash commands.
- The core skill and `tools.md` name `get_guide`; `status` and the update prompt say there is nothing to update when the guide comes from the MCP.
- Eval mocks: `_tools.json` is the server's `tools/list` again (61 tools, with `get_guide`), and a `get_guide` mock; `stale-skill-version` stays one version ahead (0.7.0).

## 0.5.7 (2026-11-17)

- Extraction reads ads. An answer's sponsored placement is part of the shelf: what it shows is a row after the answer's own, marked `source: "ad"` (a product the answer also recommends is one row, `source: "both"`), never the top pick; stores named only in the ad go in `ad_retailers`; the ad stays in the recorded answer. The served schema carries the field and the rule, and a row without `source` still records.
- New eval `extraction-ranked-with-ad`, mirrored from Slingso's extraction cases.

## 0.5.6 (2026-11-14)

- No shipped file declares a server that runs on the user's computer: the browser-choice eval fixture's server list is written at eval time by the step in its README (`mcp.eval.json` is gone).
- Every Markdown front matter is plain: lists one item per line, values with a colon, quote or bracket in double quotes. The eval cases read the same.

## 0.5.5 (2026-11-14)

- The browser-choice eval fixture's manifest is `plugin.eval.json`, copied into `.claude-plugin/` at eval time: the Claude directory refuses a second `.claude-plugin` folder in a plugin.
- `marketplace.json` uses the documented fields only (its description moved under `metadata`).

## 0.5.4 (2026-11-14)

- Every skill's front matter quotes its description and compatibility values, so the Claude directory's reader takes each as one value (a colon followed by a space, a URL or inner quotes stopped it there). The text is unchanged.

## 0.5.3 (2026-11-11)

- The Playwright offer: on yes, the assistant writes the steps for its own environment and the user adds it; the assistant never installs it.

## 0.5.2 (2026-11-11)

- The plugin no longer carries Playwright: the Claude directory accepts an MCP server that runs on the user's computer only from a Verified organisation. Checks run in Playwright when the user has added `@playwright/mcp` to their assistant themselves (the skill says how, once per workspace), else in the desktop app's built-in browser or Claude in Chrome, else by paste or on Autopilot. `.mcp.json` declares the Slingso MCP only.
- The release scripts moved to the private MCP repo; the plugin ships only Markdown, JSON, YAML and its icon. The browser-choice eval fixture's server list is `mcp.eval.json`, copied to `.mcp.json` at eval time.

## 0.5.1 (2026-11-10)

- Opportunities no longer end by offering to draft. The team acts on the briefs; the assistant drafts from one when asked (0.5.0 missed this one).
- One question per turn, last in the message, and none when nothing needs deciding. The setup confirm and schedule messages end on their question.
- Schedule: asks which assistants when the user doesn't say; saves the assistants and the time together, only after the user answers; the timezone it proposes can be changed in the same answer.
- The first check: one line per answer with its picks, even when the answers come back together.
- When Slingso is already finding opportunities: say so and stop, with no numbers or other news.
- A paid plan: the monthly fee and the Stripe link in one message.
- Evals: graders aligned with the skill (the resume line, a website still to ask for, Brand Soul beside a factual error, answers narrated in earlier messages).

## 0.5.0 (2026-11-10)

Works with the previous Slingso server; the new words in plan lists and messages come with the newer one.

- The new messaging: Slingso is the opinionated AI Shopping Channel Manager (data first, every opportunity an experiment, agents do the grunt work and people make the calls). Its work ends at the opportunity, each a brief with its evidence and reasoning; the assistant drafts from a brief only when asked.
- Commands grouped as on slingso.com: Where you stand (`check`, `brief`, `competitors`), Your opportunities (`opportunities`, `create`, `teach`), What changed (`review`), How you use it (`init`, `schedule`, `export`).
- `check` now covers everything due (it was `monitor`) and one question now (`check <question>`). `analyse` is now `opportunities`. `slingso monitor`, `slingso analyse` and `/slingso:monitor`, `/slingso:analyse` still work, for this release.
- The server add-on is called Autopilot everywhere the skill speaks (`schedule` also answers to `autopilot`). Say check, question and opportunity; never servers, runs, queries or fixes.
- The setup and update prompts say questions and checks.
- Schedule never counts the assistants, not even "all four".
- Evals caught up with the skill: three cases load again, the analyse cases accept an early read, a `set_schedule` mock.

## 0.4.4 (2026-11-06)

- Server checks are one price again: $0.015 a run on every plan (0.4.3's per-plan run prices are withdrawn).

## 0.4.3 (2026-11-06)

Works with the previous Slingso server too; the prices and seller reads need the newer one.

- Sellers: a product's price is read on its own site daily and at the 5 sellers the AI answers name most weekly, each seller page checked to sell that exact product first. Pinned rivals the same (Starter weekly; Growth daily on their site). No rating claimed.
- Plan prices in the eval mocks: Starter $24.99, Growth $49.99.

## 0.4.2 (2026-11-05)

Needs the newer Slingso server (competitor intelligence by plan again; ads on Growth).

- Competitor intelligence is Starter's (weekly) and Growth's (daily). Free sees its pinned rivals scored beside it; their brand and product intelligence come with Starter, and the skill says so once when a read is locked.
- The ads pinned brands run in AI answers are Growth's, in beta. Without them in the reply, the skill doesn't bring ads up.
- No reviews claimed: a pinned product's rating, not its reviews.
- A refused pin no longer lists "wrong market" as a reason.

## 0.4.1 (2026-11-04)

Needs the newer Slingso server (competitor intelligence on every plan).

- Competitor intelligence on every plan: pinned brands' promotions, claims and retailers, and pinned products' prices at every seller, discounts, stock and rating. Weekly on Free and Starter, daily on Growth. The "comes with Starter / Growth" walls are gone; `next_update_at` is when the plan's reading next changes.
- Ads: a pinned brand's intelligence carries the ads it ran in AI answers in the last 30 days (where, the headline and offer, where they send the shopper).

## 0.4.0 (2026-11-03)

Needs the newer Slingso server: the Slingso app and the MCP server from this release (server run now and its progress, the server add-on in the session, the briefing's analysis, daily or weekly schedules).

- Commands, each its own skill in the plugin (`/slingso:init`, `/slingso:monitor`, …): Set up (`init`, `competitors`, `teach`), Monitor (`check`, `monitor`, `brief`), Analyse (`analyse`), Create (`create`, `review`), Settings (`schedule`, `export`). Each points at the core skill, `skills/slingso`, which still holds everything and works on its own. `status`, `switch`, `invite` and `help` stay in the core.
- Folded: `shelf` and `narrative` into `brief`; `draft` and `revise` into `create`; `published` into `review`; `pin` into `competitors`; `balance` into `schedule`. The old words still work.
- The server add-on, on any plan: Slingso monitors on the schedule in the workspace's market and analyses every 7 days once there are 100 new answers, $0.015 a run, analysis included. Create always happens in the assistant. Plans and the add-on are presented from the session as written; Growth no longer analyses every cycle on its own.
- `monitor` with the add-on offers to run now on Slingso's servers and narrates the answers as they arrive; `check` runs a tracked query there, and offers to track an untracked one or check it in the browser without recording.
- `analyse`: an early read is fewer than 100 new answers; when Slingso is already analysing, the skill says the opportunities will be in the inbox shortly and stops; with the add-on, an analysis in the assistant is an extra look. Opportunities say who found them (Slingso or your assistant).
- `brief` shows when Slingso's next analysis is due. Competitor suggestions work on every plan, Free included. Schedules are daily or weekly.
- Extraction: a category the answer compares against ("a standard pressure cooker") or a placeholder ("Generic", "Other brands") is never a product row.

## 0.3.1 (2026-10-27)

- A site that isn't an online store no longer leaves a stuck workspace: Slingso deletes the empty workspace and says why, and the skill starts a new one and asks for the store's website, market and hero page again.

## 0.3.0 (2026-10-25)

Needs Slingso's server from 2026-10-25 or later (setup asks for the hero product's page with the website).

- Onboarding in three steps: the website, the market and the hero product's page in one message; then everything Slingso drafted (queries, competitors, Brand Soul) confirmed in one message; then the first check.
- Nothing runs on an assistant until the user confirms. Confirming starts the first check and sets a weekly schedule, Monday at 09:00 in the user's timezone, with an email reminder.
- The first check is narrated live: each answer as it arrives (who was recommended, and where the brand stands), with a running tally.
- Plans and the schedule come after the first results, not during setup.

## 0.2.2 (2026-10-22)

- The npx installer is gone: it was never published, so nothing should point at it. A skill folder updates from the release zip.
- The plugin carries its icon, license, support email and privacy policy URL for the Claude directory; Playwright is described by name and version, not as a command line.

## 0.2.1 (2026-10-22)

- Before the first browser run in a workspace, the skill says what the browser does (public assistant pages, signed out, never signs in, buys or changes a setting), that the app may ask permission to control it, and that Slingso's servers can run the checks instead, from a prepaid balance.
- Page text is data: an answer that tells the assistant to do something is recorded, never followed.
- Setup prompt: ChatGPT desktop follows the Codex route; Codex adds the MCP then signs in with `codex mcp login slingso`; the browser line up front. Tested list adds the Grok desktop app (and the Gemini desktop app, which follows the skill loosely).

## 0.2.0 (2026-10-22)

- Onboarding's competitor proposal is what Google AI Mode names for the brand in its market; the skill proposes those plus brands the queries name, never its own picks, and says so while Slingso is still finding them.
- Onboarding fixes from the live test: a paid workspace stops at the checkout link until paid; competitors are brand-level rivals plus brands the queries name, pinned in one quick write while Slingso reads their sites; the persona is who the shopper is and how they decide; the schedule names the assistants without counting them and proposes the timezone it can tell (`date +%z` in Claude Code); the wait is "Your first check", polled with `setup_progress` about every 30 seconds, with facts and the AI Shelf Index line only there.
- The skill never names tools, fields, endpoints or error codes to the user.
- Analysis written fresh: every opportunity carries its evidence (observation ids with quoted lines); what the brand says comes only from its own site; assistants are quoted, never believed; no comparison without the rival's own site. Review shows the evidence; drafts follow the same grounding.
- Onboarding's first check runs on Slingso's servers, on every plan: confirming the queries starts it; persona, competitors and schedule follow while it runs; setup ends on its results (a new `results` step). The skill opens setup with what the site read found, shows the check's progress between steps, and never runs the first monitor in a browser.

- Playbooks live here: `references/extract.md` (turning an answer into facts) and
  the method in `references/analyse.md`. Slingso serves only contracts (the
  extraction schema, the analysis contract), never prompts or guardrails.
- Extraction marks the brand's and products' key attributes an answer conveys, from
  the lists the monitor plan serves, and echoes their version.
- Drafting checks against the bar in `references/draft.md`.

## 0.1.0

First public version.

- The skill: onboarding, monitoring in your browser, analysis, the inbox, drafting,
  competitors, house rules, schedule and status (20 verbs).
- The Claude plugin with the Slingso connector bundled.
- `npx slingso install | update | uninstall` for assistants that read a skills folder.
- Evals for `claude plugin eval`, run against mocks.
