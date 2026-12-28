# Codex Quota

Ask Codex how much of your usage allowance remains and when each window resets in your local time. For longer jobs, choose a stopping point and ask for a handoff.

## Install

Copy this folder into your personal Codex skills directory as `codex-quota`. The default location is `~/.codex/skills/codex-quota/SKILL.md`. If you use a custom `CODEX_HOME`, use its `skills` directory. Start a new chat.

## Try it

> $codex-quota How much do I have left? Show both windows and local reset times.

> Use $codex-quota after each tested stage. If either window reaches 15% remaining or less, finish the current checkpoint, update STATE.md and stop.

## Requirements and privacy

Requires a signed-in Codex environment with the read-only `get_usage_limits` tool. Local reset times also require timezone information. Usage is shared across the account. Each check is a snapshot, so other sessions can change the result between checks.

The skill runs on demand. It has no background process, external service, API key or session-log reader. If the tool is unavailable, the skill cannot report live usage.
