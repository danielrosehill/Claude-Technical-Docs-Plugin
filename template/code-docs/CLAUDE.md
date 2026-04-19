# Code Docs Workspace

This workspace documents a codebase — README drafts, architecture notes, module-level reference docs, tech-stack capture, and changelogs.

Provisioned from the `technical-docs` Claude Code plugin (`code-docs` variant).

## Layout

```
stack/          # tech-stack capture (one file per layer: frontend, backend, infra, etc.)
evaluations/    # technology evaluations, comparison notes, ADRs
reference/      # module / class / function reference material
architecture/   # system diagrams and high-level design notes
CHANGELOG.md    # project changelog (populated via /technical-docs:create-changelog)
README.md       # workspace readme (this file's sibling)
```

## Writing style

- Neutral, factual tone. No promotional language.
- Short sentences. Concrete examples.
- Fenced code blocks with language hints.
- Kebab-case filenames.
- Do not invent APIs or behaviour — read the source.

## Plugin commands that apply most

- `/technical-docs:create-readme` / `/technical-docs:update-readme`
- `/technical-docs:create-reference`
- `/technical-docs:document-stack`
- `/technical-docs:create-changelog`
- `/technical-docs:create-docs-folder`
- `/technical-docs:clean-markdown`
- The `doc-writer` agent for multi-file work.
