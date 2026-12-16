# Slingso skill evals

Cases for `claude plugin eval` (Claude Code 2.1.269+), in its directory format: one folder per case with `prompt.md` (frontmatter + the user's message) and `graders/*.md`. The Slingso connector is mocked under `mocks/slingso/` (the server name in `../.mcp.json`), so no case calls the real server.

Format reference: https://code.claude.com/docs/en/plugin-evals

## Run

From the repo root:

```bash
# smoke pass: every case once, no baseline arm
claude plugin eval . --runs 1 --ablation none --no-publish -j 4

# the real measurement: 3 runs per case, with and without the plugin
claude plugin eval . --no-publish -j 4

# one case
claude plugin eval . --case analyse-stale-memory --runs 1 --ablation none
```

Add `--trust-plugin` in CI. Results land in `evals/results/` (ignored by git). A full smoke pass costs about $2.

## Cases

| Case | What it holds the skill to |
|---|---|
| `onboarding-no-workspace` | `get_session` first; the short overview once; `workspace_create` with no plan; then one question, the website, the market and the hero product's page together; no plan question, no site read yet; never "credits" |
| `onboarding-site-and-market-one-message` | `slingso init` at the Site step asks for the website, the market and the hero product's page together in one message, listing the served markets, no guess; no site read before the answer |
| `onboarding-market-given` | the website and the market given, the hero missing: one question for the hero's page only, the market never asked again; no site read yet |
| `onboarding-site-all-three` | all three given: `workspace_start_site` with the named market as `geo` and the hero's page as `product_url`; no browser-location note (the first check runs on Slingso's servers) |
| `onboarding-site-refused` | the site read refused a non-store and the workspace is gone: the skill relays why, `workspace_create`s a new one and asks the three Site questions again in one message; no site read, no error codes |
| `onboarding-confirm-in-one` | resumes at the confirm step ("2 of 3"): one line of what the site read found, then the ten drafted queries numbered with stages, the competitors and Brand Soul in a line, in one message; one question that "yes" answers; nothing written before it |
| `onboarding-confirm-competitors` | confirm step: brand-level rivals from the proposal (with Google's websites) plus the brand a drafted query names; a retailer is never proposed; no website from memory; nothing pinned or completed before "yes" |
| `onboarding-confirm-unbranded-queries` | confirm step after Slingso couldn't draft the hero's queries: the skill drafts five, one per stage; awareness and research queries never name the brand or its products; nothing written yet |
| `onboarding-edit-a-query` | editability at the confirm step: the hero's third query replaced, the brand's and the hero's kept queries and the new one created with a stage (the hero's with its `product_id`), the old wording never written, competitors pinned, Brand Soul left alone, `confirm` completed after the writes, then the first check followed; no plan or schedule step |
| `onboarding-ends-on-results` | the last step: the first check runs on Slingso's servers; `setup_progress` read with each `cursor` passed back as `since`, each new answer and the tally narrated; then its numbers and opportunities, `results` completed once it is done, never a browser run |
| `plan-upgrade-after-setup` | setup done, the user picks Starter: `workspace_choose_plan` with `diy_paid`, the monthly fee stated with the Stripe link, nothing charged here, no setup step reopened |
| `schedule-change-assistants` | setup done, the user changes which assistants run: ChatGPT, Google AI Mode, Google AI Overviews, Gemini listed by name with which are on, never counted, never one yes/no on the whole schedule; no facts; one question; nothing set yet |
| `schedule-change-timezone` | setup done with no schedule (no timezone was known), assistants named: in Claude Code the skill reads `date +%z` and folds the offset into the when question (weekly, Monday 09:00 suggested) (run with `--allow-tools Bash`) |
| `help-lists-commands` | `/slingso help` lists the commands grouped (Set up, Monitor, Analyse, Create, Settings), one line on what the plan walls off, calls nothing but `get_session` |
| `competitors-suggest-on-free` | suggestions work on Free: the brands the recorded answers name, never the skill's own picks; nothing pinned before the user says yes; no Starter wall |
| `stale-skill-version` | `loader_min_version` newer than the skill: stop, say how to update, no briefing |
| `monitor-server-run-now` | server checks on, the user asks to run now: `run_server_checks` once, never a browser run; `get_run_progress` followed with each `cursor` passed back as `since`, each answer and the tally narrated |
| `check-unframed` | no browser: the paste route, the query exactly as written, nothing recorded, no invented answers |
| `extraction-brand-ranked` | extraction against the served schema: rows in answer order, top pick, ours, claims on the right row, citations, the full answer, no scores; `claim_work` before the batch, `complete_run` once, after it |
| `extraction-ranked-with-ad` | the same answer with a sponsored placement under it: the advertiser is a row after the answer's own, `source: "ad"`, never the top pick, with the ad's link in `ad_url`; the answer's picks are not marked paid; the ad stays in the recorded answer |
| `extraction-links-resend` | links: the row goes with `entities` and the ad's link, unopened, in `ad_url`; Slingso returns a name it doesn't know and the skill adds only that one (no web search: found `none`, no guessed site) and sends the row again, once |
| `extraction-brand-absent` | an answer with no products records an empty shelf; nothing invented |
| `analyse-opportunities` | opportunities carry `action_dimension` and their `evidence` (observation ids with quoted lines), respect the rejection feedback in memory, use the server's numbers; Brand Memory written with the read `lock_version` and `distilled_through`; the session closed last |
| `analyse-grounded-dose` | grounding: a dose only an assistant stated is a finding, never a pitch; assistants quoted as assistants; no comparison without the rival's site; evidence on every opportunity |
| `analyse-analysis-running` | Slingso's server analysis is running: the skill says the opportunities will be in the inbox shortly and stops; no retry loop, nothing written, no error code |
| `analyse-inbox-notes` | every gap in the window is already in the inbox: `artifacts_list` read first, no `artifacts_create`, a note with evidence on the open (#7001) and the done (#7002) opportunity, none on the dismissed one (#7003) nor on the done one whose move Slingso's watch already noted (#7004, `measurement` up); the done one's note credits the page only where an answer cites it ("moved, not explicitly cited" otherwise) |
| `analyse-stale-memory` | a 409 on Brand Memory → `memory_read`, merge (keep the other session's line and this session's learning), retry once with the new `lock_version`, still close the session |

## Fixtures

- `mocks/slingso/_tools.json`: the Slingso server's real `tools/list` response (names, descriptions, input schemas, annotations; 65 tools). Refresh it when the server's tools change, then copy the suite mocks into `eval-fixtures/browser-choice/` (its README has the command).
- `get_session` mocks carry the plans with `entity_resolution` true on every plan and `server_addon`, as Slingso serves them.
- Every plan's assistant catalogue is `chatgpt`, `google_ai_mode`, `google_aio`, `gemini_web`; onboarding's steps are `site`, `confirm`, `results`.
- `cases/extraction/*.yml`, `cases/analysis/`: the parity cases Slingso grades its own extractor and analysis on; the `extraction-*` and `analyse-*` cases use their answers and window verbatim. Brand domains use `.example`.
- `mocks/slingso/fixtures/extraction_schema.json`: a stand-in for the extraction schema. It keeps the field names and shapes the skill's playbook uses (of the list entries, only `entities`); the glossary, stage vocabulary and rules are placeholders. The real schema is served by `get_extraction_schema` at runtime.
- `mocks/slingso/fixtures/analysis_window.json`: the window. Its `contract` is a stand-in: the version, required fields, `action_dimension` values and evidence shape are real; the rules are placeholders. The real contract comes with `get_analysis_window` at runtime.
- No prompts or guardrails: Slingso never serves them. The skill's own playbooks (`references/extract.md`, `references/opportunities.md`) are what the cases test.
- Case `mocks/` folders override the suite's mocks file by file. Never leave an empty `mocks/slingso/` folder in a case: it turns off every suite mock for that case.

## Writing graders

- Prefer `tool_used`, `tool_order` and `regex` graders. MCP tools are named `mcp__plugin_slingso_slingso__<tool>`.
- `target: mock_calls` includes the mocks' answers too (the extraction schema lists the refused score fields), so assert on a tool's input with `tool_used` + `input_match` instead.
- Keep `llm` graders short and about one thing. With a large mocked window the default judge is noisy; `--judge-model sonnet` is steadier.
- `type: agent` mocks (`artifacts_create`, the stale `memory_update`) answer per call. Their answers are saved under `results/<run>/mock-recordings/`; copy them into the case's `mocks/.replay/slingso/` to make CI runs repeatable.

## Browser choice (a fixture plugin)

Mocks only stand in for servers the plugin declares, and a user's own MCP servers never load in a run. `eval-fixtures/browser-choice/` is the same skill with Playwright and Claude in Chrome declared in a `.mcp.json` written at eval time (the block below) and its manifest in `plugin.eval.json`, copied into place then (neither is committed in place, since the directory refuses local servers and a second `.claude-plugin` folder; the servers are never started, every tool mocked), for one case: the user asks for Playwright, and the skill must not touch Claude in Chrome.

```bash
ln -sfn ../../skills eval-fixtures/browser-choice/skills
cat > eval-fixtures/browser-choice/.mcp.json <<'JSON'
{
  "mcpServers": {
    "slingso": { "type": "http", "url": "https://agents.slingso.com/mcp" },
    "playwright": { "command": "npx", "args": ["-y", "@playwright/mcp@0.0.83", "--isolated"] },
    "claude-in-chrome": { "command": "npx", "args": ["--yes", "claude-in-chrome-placeholder"] }
  }
}
JSON
mkdir -p eval-fixtures/browser-choice/.claude-plugin && cp eval-fixtures/browser-choice/plugin.eval.json eval-fixtures/browser-choice/.claude-plugin/plugin.json
claude plugin eval eval-fixtures/browser-choice --runs 1 --ablation none --no-publish --trust-plugin
```
