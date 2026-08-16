# Glossary — Events SDK

| Field | Value |
|-------|-------|
| Slug | `domain-glossary` |
| Status | defined |
| Last code review | 2026-08-16 |

## Summary

Terminology authority for the public **Events SDK** repository. Terms describe this repo and how it relates to the **product repository**. Domain métier terms (venues, ticketing, overlay UI) are not defined here.

## Terminology

| Term | Definition |
|------|------------|
| **Events SDK** | This public Git repository (`neox-technology/events-sdk`). Shared libraries and client surface for Events. Not the product Site overlay, Planner, or AppHost. |
| **product repository** | The Events product Git repository that consumes this repo as a Git submodule (`src/sdk`). Stack alignment and solution registration are owned there. |
| **submodule contribution** | The preferred workflow: commit in this repository first, then update the gitlink in the **product repository**. |

## Out of scope

- Product métier glossary (Organization, Venue, Event, Ticket, Site overlay, Planner, and related terms)
- Aspire AppHost / delivery environment terms
- Cross-cutting Neox IDE/guideline terms (plugin, skill, pack)
- Redefining terms inside feature specs without updating this file

## Acceptance criteria

- [x] **Events SDK** is defined as this public repository (not overlay / Planner / AppHost)
- [x] **product repository** and **submodule contribution** are defined
- [x] Métier product terms are excluded from this glossary

## Dependencies

- [`sdk-bootstrap`](sdk-bootstrap.md) — repository identity that consumes these terms (this file remains the terminology authority)

## Terminology

This file is the terminology authority for the Events SDK repository. Do not redefine these terms elsewhere in this repo without updating this file first.
