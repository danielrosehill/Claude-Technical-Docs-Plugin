# API Reference Workspace

This workspace holds structured API/SDK reference documentation — endpoint specs, request/response schemas, auth flows, and client examples.

Provisioned from the `technical-docs` Claude Code plugin (`api-reference` variant).

## Layout

```
overview.md            # API overview, base URL, versioning, auth model
auth.md                # authentication flows, token lifetimes, scopes
endpoints/             # one file per endpoint or logical group
  <resource>.md
schemas/               # request/response object definitions
examples/              # end-to-end usage examples (curl, JS, Python, etc.)
changelog.md           # API-level changelog
errors.md              # error codes, shapes, retry guidance
```

## Per-endpoint template

```markdown
# METHOD /path

Short description of what the endpoint does.

## Auth

Required scopes / auth method.

## Request

| Param | In | Type | Required | Description |
|-------|----|----|----------|-------------|
| ...   | query/body/path | ... | yes/no | ... |

### Example request

```http
POST /v1/resource
Authorization: Bearer <token>
Content-Type: application/json

{ "field": "value" }
```

## Response

Status codes and response shape.

### Example response

```json
{ "id": "abc", "field": "value" }
```

## Errors

| Code | Meaning | Recovery |
|------|---------|----------|
| 400  | ...     | ...      |
```

## Writing style

- Source of truth is the code/OpenAPI spec — do not paraphrase behaviour.
- Use tables for parameter lists.
- Every endpoint must include at least one worked example.
- Version every breaking change in `changelog.md`.

## Plugin commands that apply most

- `/technical-docs:create-reference`
- `/technical-docs:create-changelog`
- `/technical-docs:clean-markdown`
- `/technical-docs:format-links`
- The `doc-writer` agent for bulk endpoint authoring.
