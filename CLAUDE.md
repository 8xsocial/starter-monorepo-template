@AGENTS.md

Everything above applies to any coding agent working in this repo. It lives in `AGENTS.md`,
not here, because `AGENTS.md` is the file every tool reads and this one is Claude Code's alone.
Don't put rules back into this file; add them to `AGENTS.md` so they reach every agent.

This file holds only what is specific to Claude Code.

## Skills in this repo

Committed under `.claude/skills/`, so every clone gets them:

| Skill          | Use it for                                                          |
| -------------- | ------------------------------------------------------------------- |
| `events`       | Registering and wiring analytics for a feature, before the feature  |
| `play-api`     | Implementing, extending or debugging the Play Stats API             |
| `admin`        | Adding or changing a screen in the admin panel                      |
| `spec`         | Research → `docs/*-requirements.md` + `docs/*-plan.md`, before code |
| `ship`         | Gates, a Conventional commit, the branch pushed, a PR, green CI     |
| `local-review` | Before every push: CI's exact gates, then a pass against the rules  |
| `store-review` | Before an OTA to production, a store build or a submission          |

`ship` never pushes to `main` and never merges on its own: it ends at a pull request with green
CI. An agent merges a pull request only when the person explicitly tells it to merge that pull
request. `ship` runs `local-review` for the gates and `store-review` when the app changed.

## MCP servers

None ship with the template. If your stats dashboard or email platform has an MCP server, add
it to a `.mcp.json` at the root. Have each read its token from your shell environment as
`${VAR}`: tokens are never in the repo, and never pasted into a conversation. A dashboard MCP
that can audit this app's live Play Stats API (non-negotiable 2) is the best source for its
contract.

## Hooks

`.claude/settings.json` configures these hooks and one permission rule:

- **`SessionStart`** runs `.claude/session-brief.py`, which puts this play's standing rules
  (the three non-negotiables: events first, the Play Stats API, money and entitlement on the
  server) and its two event registries into context at the top of every session.
- **`UserPromptSubmit`, `Stop` and `SessionEnd`** run `.claude/log-session.py`, which writes
  the session's log to `.claude-logs/` (see Session logs below). A second `SessionStart` hook
  points git at `.githooks` when the clone has no `core.hooksPath` yet.
- **Reading the real env files is denied** (`.env`, `.env.local`, `.env.*.local` and the
  per-environment names; `.env.example` stays readable), so secrets never reach the
  conversation. The deny list binds Claude Code's file-reading tools only: it does not stop a
  shell `cat`, `grep`, `head` or `source`. Never read a real env file by any means, and
  respect the same rule when staging files ([docs/rules/secrets.md](docs/rules/secrets.md)).

## Session logs

`.claude-logs/` is tracked, not gitignored — the transcript for the session
that produced a change belongs on the branch that ships it. Every agent logs
there (Claude Code, Codex, Cursor), each log's frontmatter naming it;
`.codex-logs/` holds older Codex logs and is tracked the same way. Stage them
immediately before every `git push`, separately from the code commit.
`.githooks/pre-push` refuses the push while either has uncommitted files; it
first backfills the sessions that ran in this checkout on this branch, and a
backfill error prints a warning rather than blocking. Skip it once with
`git push --no-verify`.

Written by `.claude/log-session.py`, the same file in every 8x repo (change it
in all of them or none), run by the hooks in `.claude/settings.json`,
`.codex/hooks.json` and `.cursor/hooks.json`. A log keeps the prompts, the
agent's text and each tool call by name and target, never a tool's output.
`python3 .claude/log-session.py --backfill` picks up sessions that were never
logged.
The pre-commit hook scans transcripts for secrets like any other file; if a real value
scrolled past, redact it in the transcript rather than allowlisting it
([docs/rules/secrets.md](docs/rules/secrets.md)).

The template repository logs its own sessions too. A new play deletes them in its first
setup step (README.md, "Renaming for your play"), so it starts with none.

## Memory

Claude Code also keeps its own memory outside the repo. Anything a future session or a
teammate's agent needs to know about this play goes in `docs/memory/` instead, in the format
`AGENTS.md` gives ("Project memory"), with its line in `docs/memory/MEMORY.md`. The
frontmatter's `metadata.type` values are Claude Code's memory types: `user` (who the people
are), `feedback` (how they want the work done), `project` (facts about this play), `reference`
(where to look things up).
