# Claude build logs

This folder fills itself. The hooks in [`.claude/settings.json`](../.claude/settings.json),
[`.codex/hooks.json`](../.codex/hooks.json) and [`.cursor/hooks.json`](../.cursor/hooks.json)
run [`.claude/log-session.py`](../.claude/log-session.py), the same logger every 8x
repo uses, after every prompt and reply. It writes one timestamped markdown log
per session here: the prompts, the agent's text, each tool call by name and
target, and the replies, never a tool's output.

You do two things:

1. **Approve the hooks once.** Claude Code asks you to trust the project hooks
   the first time; Codex runs them once you trust them with `/hooks`.
2. **Keep this folder committed and push it.** `.githooks/pre-push` refuses a
   push while a log here is uncommitted (skip once with `git push --no-verify`),
   so the logs land on GitHub next to the changes they describe.

The template's own logs are deleted when a play is set up (the root README,
"Renaming for your play"); this README stays.

## Author attribution

Each log is stamped with an author, resolved in this order:

1. the `CLAUDE_LOG_AUTHOR` environment variable, if set;
2. your repo's `git config user.name`;
3. `unknown`.

Set your git `user.name` (which you should anyway) and your logs are attributed
automatically — nothing to edit.

## Backfilling

To generate logs for past sessions that don't have one yet:

```bash
python3 .claude/log-session.py --backfill          # skips sessions already logged
python3 .claude/log-session.py --backfill --force  # rewrites logs that exist
```
