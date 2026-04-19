# Environment Docs Workspace

This workspace stores documentation about a computing environment — hardware, OS, installed tooling, policies, and notable changes — so an AI agent operating on that system has clear, selective context.

Provisioned from the `technical-docs` Claude Code plugin (`environment-docs` variant).

## Layout

```
env-docs/
  for-agent/       # context an AI agent should read before working
  for-human/       # summaries and update notes intended for the user
  rules.md         # guidelines for what goes where
system-metadata.json  # optional machine-readable system facts
```

## Conventions

### Human → Agent (`env-docs/for-agent/`)

Examples of content the user drops here for the agent:

- Hardware reports, benchmarks, GPU capability notes.
- System update policies the agent should enforce.
- Filesystem structure guidelines.

### Agent → Human (`env-docs/for-human/`)

Examples of content the agent writes here for the user:

- Notes about environment changes it has performed.
- Major package installations and their outcomes.
- Issues identified for later remediation.

### Formatting rules

- Markdown is the default format. Use JSON only for structured data.
- Keep the context pool selective — no raw log dumps.
- Timestamp every doc. Filename suffix: `-YYMMDD` (e.g. `gpu-report-260419.md`). In-document: italicised date under the title, e.g. `_19-Apr-2026_`.

### Scope

This workspace is for documenting **the environment**, not specific projects running on it. Project docs live with their projects.

## Plugin commands that apply

- `/technical-docs:document-stack` — capture installed tooling.
- `/technical-docs:save-fix-note` — archive environment fixes.
- `/technical-docs:clean-markdown` — tidy notes.
- The `doc-writer` agent — for larger audits.
