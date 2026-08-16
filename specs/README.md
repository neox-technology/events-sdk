# Specs — Events SDK

Feature specifications for the public **Events SDK** (`neox-technology/events-sdk`). One file per feature under `features/`.

This repository is the shared libraries and client surface for Events. It is not the product **Site overlay**, **Planner**, or **AppHost**. Métier product terminology lives in the product repository, not here.

## Conventions

- **Slug**: kebab-case. Filename: `specs/features/<slug>.md`.
- **Language**: English.
- **Status values**: `draft` → `defined` → `implemented`.
- **Terminology**: [`features/domain-glossary.md`](features/domain-glossary.md).

## Mandatory feature template

Every file in `specs/features/` must follow this structure:

```markdown
# Feature name

| Field | Value |
|-------|-------|
| Slug | `kebab-case-slug` |
| Status | draft \| defined \| implemented |
| Last code review | YYYY-MM-DD |

## Summary

One-paragraph description.

## User scenarios

1. **Actor does X** — outcome.

## Business rules

1. **Rule name** — invariant (omit this section for pure platform/vision specs if unused).

## Dependencies

- Links to other feature slugs (bidirectional where applicable)

## Out of scope

What this feature explicitly does NOT cover.

## Acceptance criteria

- [ ] Testable checklist item

## Terminology

See [`domain-glossary.md`](domain-glossary.md).

## Implementation notes

| Item | Path / note |
|------|-------------|
| … | … |
```

After creating or updating a feature, refresh the index below **and** the Specs / Greenfield tables in the root [README.md](../README.md).

## Index

| Slug | Status | Summary |
|------|--------|---------|
| [`domain-glossary`](features/domain-glossary.md) | defined | SDK-only terms (Events SDK, product repository, contribution) |
| [`sdk-bootstrap`](features/sdk-bootstrap.md) | defined | Public repo identity, local specs, no libraries yet |
