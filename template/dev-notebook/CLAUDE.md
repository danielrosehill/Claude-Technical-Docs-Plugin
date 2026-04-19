# Developer Reference Notebook

This workspace is a structured developer reference notebook — a centralised location for documentation, code examples, technical learnings, and reference materials accumulated during development work.

This is not a project repository. It is a personal knowledge base for technical reference material, provisioned from the `technical-docs` Claude Code plugin (`dev-notebook` variant).

## Content Types

### Entries (`entries/`)

General-purpose notebook entries organised into topic subfolders. Each entry is a standalone markdown file covering a single topic, technique, or concept. Create subfolders by theme as needed (e.g. `entries/networking/`, `entries/python/`, `entries/devops/`).

### Snippets (`snippets/`)

Reusable code snippets and short code examples. Each snippet file should include the language, a brief description of what it does, and the code itself inside fenced code blocks with syntax highlighting.

### References (`references/`)

Links, cheat sheets, comparison tables, and external reference compilations. Aggregated reference documents rather than narrative entries.

## Writing Style

- Neutral, matter-of-fact tone.
- Always use fenced code blocks with language identifiers for code.
- Use section headers to structure longer entries.
- No emojis.
- Include enough context that the entry makes sense months later.
- Prefer completeness over brevity — a reference note that omits critical details is useless.

## Entry Format

```markdown
# Title

Brief description of what this entry covers.

## Context

Why this is useful or when you would need this.

## Content

The main body — explanations, code, configuration, etc.

## Notes

Caveats, gotchas, or additional context.
```

## Organisation Rules

1. One topic per file.
2. Descriptive kebab-case filenames (e.g. `setting-up-systemd-timers.md`).
3. Create subfolders by theme under `entries/`.
4. No orphan files — every file belongs in `entries/`, `snippets/`, or `references/`.
5. Date entries when time-sensitive.

## Plugin commands that apply

- `/technical-docs:save-fix-note` — archive a fix as a structured note.
- `/technical-docs:clean-markdown` — tidy existing markdown.
- `/technical-docs:convert-to-markdown` — bring in content from other formats.
- The `doc-writer` agent — drive multi-step notebook curation.
