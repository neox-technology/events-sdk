# Events SDK

Public shared libraries and client surface for **Events** (`neox-technology/events-sdk`). This repository is not the product Site overlay, Planner, or AppHost.

The Events product repository consumes this tree as a Git submodule (`src/sdk`). Prefer contributing from the product repository: commit here first, then update the product gitlink.

No SDK packages are published yet.

## Specs

See [`specs/README.md`](specs/README.md). Terminology: [`domain-glossary`](specs/features/domain-glossary.md). Repository identity: [`sdk-bootstrap`](specs/features/sdk-bootstrap.md).

## Greenfield status

| Area | Status |
|------|--------|
| `neox-rules.json` specs paths | Present ([`.cursor/rules/neox-rules.json`](.cursor/rules/neox-rules.json)) |
| Domain glossary | Defined ([`domain-glossary`](specs/features/domain-glossary.md)) |
| SDK bootstrap | Defined ([`sdk-bootstrap`](specs/features/sdk-bootstrap.md)) — no libraries yet |
| NuGet / client packages | Not started |
