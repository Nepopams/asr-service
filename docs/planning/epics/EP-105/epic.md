# EP-105 — Persistence & TTL

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- DoR: `docs/_governance/dor.md`

## Epic Goal
Implement storage layer for audio files and transcription results with TTL-based cleanup policy.

## Outcome
1. Audio files stored in MinIO/S3
2. Transcription results stored in PostgreSQL
3. TTL policy enforced (audio: <=7 days, text: configurable)
4. Cleanup job removes expired data

## In Scope
- MinIO/S3 client integration
- Audio upload/download from object storage
- PostgreSQL schema for transcription results
- TTL configuration (audio_ttl_days, text_ttl_days)
- Cleanup cron job or scheduled task
- Presigned URLs for internal audio access

## Out of Scope
- Client-facing presigned URLs for download
- Long-term archival
- Cross-region replication
- Encryption at rest (defer to infra)

## Dependencies
- EP-101 (Contract defines response fields)
- EP-103 (Job model stores result reference)
- INIT-2026Q1-infra (MinIO setup)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-501 | Implement Object Storage Integration | Ready | MinIO/S3 client |
| ST-502 | Implement Result Persistence | Ready | PostgreSQL schema |
| ST-503 | Implement TTL Cleanup Job | **Needs inputs** | TTL values not finalized |

## Exit Criteria
1. Audio files stored and retrievable
2. Results persisted with all contract fields
3. Expired data cleaned up automatically
4. No orphaned files

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | Implements existing contract |
| adr_needed | lite | Storage decision (ephemeral vs persistent) |
| diagrams_needed | none | Standard CRUD |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Storage costs | Medium | Aggressive TTL, monitoring |
| Data loss before processing | High | Only delete after job complete |

## Open Questions (блокирует ST-503)
1. **Decision needed:** Exact TTL values?
   - Current: audio <=7 days (MVP.md), text 30 days (INIT-asr-mvp suggests)
   - Need confirmation from Product Owner
