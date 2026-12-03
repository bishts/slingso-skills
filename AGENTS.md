# AGENTS.md

Instructions for coding agents (and people) changing this repo.

## What lives here

The Slingso skill, its playbooks and how it ships. Three layers: this repo is public
(the skill and the playbooks for the work the user's Claude does itself:
`references/extract.md`, `references/opportunities.md`); the connector serves contracts and
data (the extraction schema, the analysis contract, the workspace's records and
numbers); Slingso's method (server prompts, guardrails, metric formulas, calibration)
never leaves Slingso and never comes here.

## Rules

- `skills/slingso/` is the one source: the core skill, with every command's full
  reference. Never copy it per assistant; add a manifest instead (`.claude-plugin/`,
  `openai/`).
- Every other folder in `skills/` is a command skill (`skills/check/` …; `skills/monitor/` and `skills/analyse/` are aliases kept for one release): frontmatter
  `name` equal to the folder, a description that names Slingso and the command, and a
  thin body that points at the core skill and its reference, both as a relative link and
  as `skill://slingso/…` (the MCP server serves each folder as `skill://<name>/`, where a
  relative link across skills doesn't resolve). Never copy rules into them.
- Tool names and arguments must match the server's `tools/list`
  (`evals/mocks/slingso/_tools.json` holds the current one).
- Never write a number the server computes (Shelf Share, Narrative Accuracy, Purchase
  Likelihood) into the skill, an example or an eval as something the skill works out.
- Never put a Slingso prompt, guardrail or formula in this repo, or a paraphrase of one.
  Playbooks are written fresh against the contracts and graded by the same parity
  cases as Slingso's own executors (`evals/cases/`).
- Copy is short: the smallest thing that lets the user act. Rules belong in the error
  that fires, not up front.
- Only Markdown, text, JSON, YAML and the icon, and only the HTTP server in
  `.mcp.json`. The Claude directory refuses a script, a file that starts with `#!` or an
  MCP server that runs on the user's computer from an organisation it hasn't Verified.
  Release tooling lives in `bishts/slingso-mcp` (`scripts/skills/`); Playwright is the
  user's own server, never declared here.

## Releasing

1. Bump `metadata.version` in `skills/slingso/SKILL.md` (and the "This skill is
   version" line), every command skill's `metadata.version`, `references/status.md`,
   `version` in `.claude-plugin/plugin.json` and `openai/plugin.json` together.
2. `../slingso-mcp/scripts/skills/build-zip.sh --check` (it refuses mismatched versions,
   a command skill whose name isn't its folder, and broken links in the core skill).
3. Run the evals: `claude plugin eval . --runs 1 --ablation none --no-publish`.
4. Update `CHANGELOG.md`, tag `vX.Y.Z`, attach the zip to the GitHub release.
5. Write the tag into `../slingso-mcp/deploy/skills_version` and push it with the
   matching MCP change.

The Slingso server serves the tag in that file, so a tag reaches users when the MCP
server is next deployed.

## Keep in sync with Slingso and the MCP server

This repo, the Slingso app (Rails, the `/internal/mcp` API) and the MCP server
(`bishts/slingso-mcp`) ship as one product and must always match:

- A change to a tool's name, input or behaviour lands in all three in the same piece
  of work: Rails, the MCP server's tool schema and description, and every reference
  here that uses it (plus `evals/mocks/slingso/_tools.json`).
- When the skill changes, cut a release tag. The MCP server serves the skill from the
  tag named in its `deploy/skills_version`, so a change reaches no one until that file
  names the new tag and the server is deployed.
- Deploy order: Rails, then the MCP server (its deploy installs the pinned tag).
- A release that needs a newer server says so at the top of its changelog entry.

## Tests

- `claude plugin validate .`
- Evals: see [evals/README.md](evals/README.md).
