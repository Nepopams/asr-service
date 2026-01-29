# ST-101 — Define Core OpenAPI Schema

## Epic
`docs/planning/epics/EP-101/epic.md`

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Context pack: `docs/planning/context-pack-v1.md`

## User Story
As an API consumer (HomeTusk, TG-bot), I want a documented OpenAPI schema for the ASR service so that I can understand the request/response format and start mock integration.

## In Scope
- Create `docs/contracts/asr/openapi.yaml` with OpenAPI 3.0 spec
- Define POST /api/v1/asr/transcriptions endpoint
  - multipart/form-data request (file, languageHint, timestamps, punctuation, profanityFilter)
  - Idempotency-Key header
  - 202 Accepted response with transcriptionId and status
- Define GET /api/v1/asr/transcriptions/{id} endpoint
  - Path parameter: id (UUID)
  - 200 OK response with full TranscriptionResult schema
- Define health endpoints (/healthz, /readyz)
- Define /metrics endpoint (Prometheus format)
- Define all DTOs: TranscriptionRequest, TranscriptionResult, HealthResponse

## Out of Scope
- Error response schemas (ST-102)
- Examples and validation (ST-103)
- Implementation code
- Authentication headers (EP-107, referenced but not detailed)

## Acceptance Criteria
1. **Given** no existing OpenAPI file, **When** ST-101 is complete, **Then** `docs/contracts/asr/openapi.yaml` exists
2. **Given** OpenAPI file, **When** validated with `spectral lint`, **Then** no errors (warnings acceptable)
3. **Given** POST endpoint schema, **When** reviewed, **Then** includes all parameters from INIT-2026Q1-asr-mvp: languageHint (ru|en|auto), timestamps (none|segments), punctuation (boolean), profanityFilter (off|mask)
4. **Given** GET response schema, **When** reviewed, **Then** includes: id, status, text, segments, model, durationMs, lang, createdAt, finishedAt, error
5. **Given** status field, **When** reviewed, **Then** enum contains: queued, processing, done, failed
6. **Given** Idempotency-Key header, **When** reviewed, **Then** defined as optional string header on POST
7. **Given** health endpoints, **When** reviewed, **Then** /healthz and /readyz defined with simple status response

## Test Scenarios
| Scenario | Input | Expected |
|----------|-------|----------|
| Schema validation | openapi.yaml | spectral lint passes |
| POST endpoint defined | openapi.yaml | Path /api/v1/asr/transcriptions with POST method exists |
| GET endpoint defined | openapi.yaml | Path /api/v1/asr/transcriptions/{id} with GET method exists |
| Required fields present | TranscriptionResult schema | id, status are required |
| Language enum valid | languageHint parameter | enum: [ru, en, auto] |

## Technical Notes
- Use OpenAPI 3.0.3 specification
- File location: `docs/contracts/asr/openapi.yaml`
- Reference INIT-2026Q1-asr-mvp.md section "API / контракт" for field definitions
- Status enum matches job-model: queued -> processing -> done/failed

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | yes | This creates the contract |
| adr_needed | none | Standard REST patterns |
| diagrams_needed | none | Schema is self-documenting |

## Dependencies
- [ ] None (first story)

## Risks
| Risk | Mitigation |
|------|------------|
| Schema drift during implementation | Lock schema after approval, require ADR for changes |

## Effort Estimate
- Complexity: Medium
- Estimate: 1-2 days

## DoR Checklist
- [x] AC конкретные и измеримые
- [x] In/Out scope явные
- [x] Flags заполнены
- [x] Dependencies идентифицированы
- [x] Нет блокирующих вопросов

## Status: READY
