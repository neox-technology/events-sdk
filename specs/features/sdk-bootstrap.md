# SDK bootstrap

| Field | Value |
|-------|-------|
| Slug | `sdk-bootstrap` |
| Status | defined |
| Last code review | 2026-08-16 |

## Summary

Identifies the public **Events SDK** repository (`neox-technology/events-sdk`), hosts local feature specs, and records greenfield constraints: no libraries yet; when projects appear they follow the **product repository** stack; the public tree has no secrets. Git versioning is by tags (see `.skli/skli.json`).

## User scenarios

1. **Consumer clones this repository** — README and `specs/` describe what the Events SDK is and that packages are not published yet.
2. **Contributor works from the product repository** — edits land here via **submodule contribution**; this repo does not own AppHost or product solution registration.
3. **Agent documents an SDK feature** — reads `neox-rules.json` and every file under `specs/features/` before writing, per `.cursor/rules/specs-documentation.mdc`.

## Business rules

1. **Public identity** — remote is `neox-technology/events-sdk`; `{rootNamespace}` is `Neox.Events`; `{solutionSlug}` is `events-sdk`.
2. **Local specs** — feature specs live in this repository (`specs/features/`); the product repository does not own the SDK feature catalog.
3. **No libraries yet** — `{paths}` is empty until a `.csproj` / `.esproj` is added.
4. **Stack follows product** — when a project appears, `TargetFramework` and C# defaults (`Nullable`, `ImplicitUsings`) match the product repository; NuGet / Aspire package versions must not run ahead of the product.
5. **No secrets** — no credentials, secrets, or private métier internals unless they are intentionally the public SDK surface.
6. **Versioning** — project versioning is git tags (`versioning`: `tag` in `.skli/skli.json`).

## Dependencies

- [`domain-glossary`](domain-glossary.md) — **Events SDK**, **product repository**, **submodule contribution**
- [`.cursor/rules/neox-rules.json`](../../.cursor/rules/neox-rules.json) — `{rootNamespace}`, `{solutionSlug}`, `{specs.*}`

## Out of scope

- Implementing SDK libraries or public APIs
- Product AppHost, Site overlay, Planner, or métier features
- Product solution registration (`Neox.Events.slnx`) — owned by the product repository
- CI/CD of this public repository
- `Directory.Build.props` / Central Package Management

## Acceptance criteria

- [x] Repository identity (`events-sdk` / `neox-technology/events-sdk`) is documented
- [x] Local `specs/` and `neox-rules.json` exist
- [x] No SDK library projects yet (`{paths}` empty)
- [x] Stack-alignment and no-secrets rules are stated for when projects appear
- [x] Git tag versioning is recorded
- [ ] Every future `.csproj` / `.esproj` is listed in `{paths}` and follows the product TFM/defaults

## Terminology

See [`domain-glossary.md`](domain-glossary.md).

## Implementation notes

| Item | Path / note |
|------|-------------|
| Remote | `git@github.com:neox-technology/events-sdk.git` |
| Rules | `.cursor/rules/neox-rules.json`, `.cursor/rules/specs-documentation.mdc` |
| Specs index | `specs/README.md` |
| Skli | `.skli/skli.json` (`versioning`: `tag`) |
| Product consumption | Git submodule `src/sdk` in the product repository |
