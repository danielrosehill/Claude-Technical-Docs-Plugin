# What This Folder Is For

This folder stores environment documentation: a simple structure intended to give an AI agent basic contextual data about the environment in which it is operating.

The folder has two subfolders: `for-agent/` and `for-human/`.

- The user populates `for-agent/` with context for the agent (hardware specs, system benchmarks, policies, etc.).
- The agent populates `for-human/` with context for the user (change notes, install outcomes, issues to remediate).

## Markdown is the default

Markdown is preferred for readability. Use JSON for structured machine-readable data. Avoid storing lengthy logs — keep the context pool selective and thin.

## Example Docs: Human to Agent

- Hardware reports.
- System update policies for the agent to enforce.
- Filesystem structure guidelines.

## Example Docs: Agent to Human

- Notes about updates the agent has performed.
- Major package installations and their outcomes.
- Identified issues for later remediation.

---

## Formatting process

### Timestamps

Always timestamp environment docs, both in filenames and within documents.

Filenames: suffix with a hyphen and a short date, e.g. `coderules-080725.md`.

Documents: italicised date under the title, e.g. `_08-Aug-2025_`.

### Scope

This workspace documents the **environment** — not specific projects that happen to be deployed on it. Project docs belong with their projects.
