# Save Fix Note

Document a system-administration or debugging fix that was just applied, as a structured markdown note, so it can be archived and searched later.

## Instructions

Capture the fix as a markdown document. Ask the user where to save it if not obvious from context — common targets include:

- A local Obsidian vault or notes directory.
- A Notion workspace (via Notion MCP) — ensure Notion-compatible markdown.
- A `fixes/` folder inside the current repository.
- Email to a dedicated logging address (via an email MCP such as Resend or Gmail).

Do not assume any of these are configured — check, or ask.

## Note template

```markdown
# <Title for the fix>

**Date:** <YYYY-MM-DD>
**System:** <OS / platform / environment>
**Category:** <e.g. GPU, networking, shell, container, CI>

## Problem

<What was broken. Symptoms, error messages, what the user was trying to do.>

## Root cause

<What was actually wrong, once diagnosed.>

## Fix

<Exact steps taken. Commands run (as fenced code blocks). Files modified.
Include rollback/undo steps if relevant.>

## Verification

<How success was confirmed.>

## References

<Links, docs, issues, related notes.>
```

## Guidelines

- Use the Time MCP (or ask the user) for the date — never guess.
- Prefer kebab-case filenames: `gpu-driver-rollback.md`, `nginx-502-after-upgrade.md`.
- Organise by topic folder when the target supports it (e.g. `GPU-Fixes/`, `Networking/`). If no folder fits, create one.
- Keep commands verbatim — they're the most valuable part of the note for future-you.
- No personal identifiers or secrets in the body unless the user explicitly asks.
