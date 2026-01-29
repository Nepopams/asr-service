# ST-104 — Update Contracts Index

## Epic
`docs/planning/epics/EP-101/epic.md`

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`

## User Story
As a developer or architect, I want the contracts index updated so that I can discover the ASR API contract easily.

## In Scope
- Update `docs/_indexes/contracts-index.md` with ASR contract entry
- Add links to openapi.yaml and errors.md
- Document contract version and status

## Out of Scope
- Other contracts (non-ASR)
- Contract versioning strategy (future epic)

## Acceptance Criteria
1. **Given** contracts-index.md, **When** updated, **Then** ASR section exists
2. **Given** ASR section, **When** reviewed, **Then** links to `docs/contracts/asr/openapi.yaml`
3. **Given** ASR section, **When** reviewed, **Then** links to `docs/contracts/asr/errors.md`
4. **Given** ASR entry, **When** reviewed, **Then** includes version (v1), status (Active), owner

## Test Scenarios
| Scenario | Input | Expected |
|----------|-------|----------|
| Index updated | contracts-index.md | ASR entry present |
| Links valid | ASR entry | openapi.yaml link works |

## Technical Notes
- Format: table with Contract, Version, Status, Path, Owner

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | yes | Updates contract registry |
| adr_needed | none | Administrative |
| diagrams_needed | none | N/A |

## Dependencies
- [x] ST-101, ST-102, ST-103 (contract files must exist)

## Risks
| Risk | Mitigation |
|------|------------|
| None significant | - |

## Effort Estimate
- Complexity: Low
- Estimate: 0.5 day

## DoR Checklist
- [x] AC конкретные и измеримые
- [x] In/Out scope явные
- [x] Flags заполнены
- [x] Dependencies идентифицированы
- [x] Нет блокирующих вопросов

## Status: READY
