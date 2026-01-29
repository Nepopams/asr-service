# ST-102 — Define Error Codes and Response Format

## Epic
`docs/planning/epics/EP-101/epic.md`

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`

## User Story
As an API consumer, I want standardized error responses so that I can handle failures consistently and provide meaningful feedback to users.

## In Scope
- Create `docs/contracts/asr/errors.md` with error code documentation
- Add error response schemas to openapi.yaml
- Define HTTP status codes: 400, 401, 403, 404, 413, 429, 500, 503
- Define error response format: {code, message, details, requestId}
- Document specific error codes for:
  - Invalid audio format (400)
  - Audio too long (400)
  - File too large (413)
  - Unsupported language (400)
  - Authentication failures (401, 403)
  - Rate limit exceeded (429)
  - Transcription not found (404)
  - Internal errors (500)
  - Service unavailable (503)

## Out of Scope
- Implementation of error handling
- Localization of error messages
- Custom error codes beyond HTTP standard

## Acceptance Criteria
1. **Given** no errors.md, **When** ST-102 is complete, **Then** `docs/contracts/asr/errors.md` exists with all error codes
2. **Given** openapi.yaml, **When** updated, **Then** ErrorResponse schema defined with: code, message, details (optional), requestId
3. **Given** POST endpoint, **When** reviewed, **Then** responses include 400, 401, 413, 429, 500
4. **Given** GET endpoint, **When** reviewed, **Then** responses include 404, 500
5. **Given** errors.md, **When** reviewed, **Then** each error has: HTTP status, error code, description, example payload
6. **Given** validation errors, **When** documented, **Then** specific codes exist for: INVALID_FORMAT, AUDIO_TOO_LONG, FILE_TOO_LARGE, UNSUPPORTED_LANGUAGE

## Test Scenarios
| Scenario | Input | Expected |
|----------|-------|----------|
| Error schema exists | openapi.yaml | ErrorResponse component defined |
| 400 response documented | POST endpoint | 400 response with ErrorResponse |
| 413 response documented | POST endpoint | 413 response for file too large |
| Error codes documented | errors.md | All codes from AC listed |

## Technical Notes
- ErrorResponse schema:
  ```yaml
  code: string (e.g., "AUDIO_TOO_LONG")
  message: string (human-readable)
  details: object (optional, validation details)
  requestId: string (for tracing)
  ```
- Reference context-pack-v1.md section "Error Codes"

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | yes | Extends the contract |
| adr_needed | none | Standard error patterns |
| diagrams_needed | none | Text documentation |

## Dependencies
- [x] ST-101 (openapi.yaml must exist)

## Risks
| Risk | Mitigation |
|------|------------|
| Missing error cases | Review with implementation team |

## Effort Estimate
- Complexity: Low
- Estimate: 0.5-1 day

## DoR Checklist
- [x] AC конкретные и измеримые
- [x] In/Out scope явные
- [x] Flags заполнены
- [x] Dependencies идентифицированы
- [x] Нет блокирующих вопросов

## Status: READY
