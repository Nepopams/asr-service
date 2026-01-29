# EP-101 — Contract & OpenAPI

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- DoR: `docs/_governance/dor.md`
- DoD: `docs/_governance/dod.md`

## Epic Goal
Define and document the complete REST API contract for ASR service before any implementation begins. This enables contract-first development, allows clients to start mock integration, and unblocks all downstream epics.

## Outcome
1. OpenAPI 3.0 specification at `docs/contracts/asr/openapi.yaml`
2. Error codes documentation at `docs/contracts/asr/errors.md`
3. Updated contracts index at `docs/_indexes/contracts-index.md`
4. Validated schema (linting, examples)

## In Scope
- POST /api/v1/asr/transcriptions request/response schema
- GET /api/v1/asr/transcriptions/{id} request/response schema
- Health endpoints schema (/healthz, /readyz, /metrics)
- All request parameters (languageHint, timestamps, punctuation, profanityFilter)
- Idempotency-Key header specification
- Error response format and codes (400, 401, 403, 413, 429, 500)
- Content-Type specifications (multipart/form-data)
- Status enum (queued, processing, done, failed)

## Out of Scope
- Implementation code
- Streaming endpoints (INIT-2026Q2-streaming)
- Diarization fields (INIT-2026Q2-diarization)
- SDK generation (later epic)
- Authentication implementation (EP-107)

## Dependencies
- None (this is the first epic)

## Stories

| Story ID | Title | Status | Blocks |
|----------|-------|--------|--------|
| ST-101 | Define Core OpenAPI Schema | Ready | ST-102, ST-103, ST-104 |
| ST-102 | Define Error Codes and Response Format | Ready | EP-102..EP-107 |
| ST-103 | Add OpenAPI Examples and Validation | Ready | - |
| ST-104 | Update Contracts Index | Ready | - |

## Exit Criteria
1. `docs/contracts/asr/openapi.yaml` exists and passes `spectral lint`
2. All endpoints have request/response examples
3. Error codes are documented with HTTP status mapping
4. Contracts index is updated

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | yes | This IS the contract |
| adr_needed | none | Job-model is standard pattern |
| diagrams_needed | none | Contract is text/yaml |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Schema changes during implementation | Medium | Lock schema after EP-101 approval, use ADR for changes |
| Missing edge cases | Low | Review with client teams (HomeTusk, TG-bot) |
