# ST-103 — Add OpenAPI Examples and Validation

## Epic
`docs/planning/epics/EP-101/epic.md`

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`

## User Story
As an API consumer, I want realistic examples in the OpenAPI spec so that I can understand expected payloads without trial-and-error.

## In Scope
- Add request examples for POST /api/v1/asr/transcriptions
- Add response examples for all status values (queued, processing, done, failed)
- Add error response examples
- Add validation rules (minLength, maxLength, pattern, enum constraints)
- Configure spectral rules for OpenAPI linting

## Out of Scope
- Mock server setup
- SDK generation
- Postman collection

## Acceptance Criteria
1. **Given** POST endpoint, **When** reviewed, **Then** has example request with sample file reference
2. **Given** GET response, **When** status=done, **Then** example includes text, durationMs, finishedAt
3. **Given** GET response, **When** status=failed, **Then** example includes error field with code/message
4. **Given** languageHint parameter, **When** validated, **Then** enum constraint enforced (ru|en|auto)
5. **Given** id parameter, **When** validated, **Then** format: uuid
6. **Given** openapi.yaml, **When** `spectral lint` run, **Then** 0 errors, warnings documented

## Test Scenarios
| Scenario | Input | Expected |
|----------|-------|----------|
| Examples present | openapi.yaml | Each endpoint has example |
| UUID format | id path param | format: uuid |
| Enum validation | languageHint | enum defined |
| Spectral passes | openapi.yaml | 0 errors |

## Technical Notes
- Use OpenAPI `example` and `examples` keywords
- Add `.spectral.yaml` config if custom rules needed
- Examples should be copy-pasteable for testing

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | yes | Enriches contract |
| adr_needed | none | Standard practice |
| diagrams_needed | none | N/A |

## Dependencies
- [x] ST-101 (schema must exist)
- [x] ST-102 (error schemas must exist)

## Risks
| Risk | Mitigation |
|------|------------|
| Examples become stale | Include in CI validation |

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
