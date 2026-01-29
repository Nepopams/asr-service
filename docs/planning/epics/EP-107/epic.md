# EP-107 — Security Basics

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- DoR: `docs/_governance/dor.md`

## Epic Goal
Implement basic security: API key authentication and rate limiting to protect the service from abuse.

## Outcome
1. API key authentication for all endpoints (except health)
2. Rate limiting per API key
3. Proper 401/403/429 error responses
4. Audit logging for security events

## In Scope
- API key validation middleware
- Rate limiting (per key, configurable limits)
- 401 Unauthorized response
- 403 Forbidden response (invalid key)
- 429 Too Many Requests response
- Audit log entries for auth failures

## Out of Scope
- OAuth/JWT (future enhancement)
- API key management UI
- Key rotation automation
- IP-based blocking

## Dependencies
- EP-101 (Contract defines error responses)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-701 | Implement API Key Authentication | **Needs inputs** | Key storage mechanism? |
| ST-702 | Implement Rate Limiting | Ready | slowapi or custom |

## Exit Criteria
1. Requests without valid API key return 401
2. Rate exceeded requests return 429
3. Valid requests proceed normally
4. Auth failures logged

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | Implements contract error codes |
| adr_needed | lite | Auth mechanism choice |
| diagrams_needed | none | N/A |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Key leakage | High | Secure storage, rotation plan |
| Rate limit bypass | Medium | Multiple enforcement points |

## Open Questions (блокирует ST-701)
1. **Decision needed:** Where are API keys stored?
   - Options: env vars, PostgreSQL, external secret manager
   - Recommendation: PostgreSQL for MVP, external for prod
   - Owner: Architect/DevOps
