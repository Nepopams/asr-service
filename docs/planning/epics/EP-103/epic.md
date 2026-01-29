# EP-103 — Job Orchestration

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Tech stack: `docs/planning/strategy/tech-stack.md`
- DoR: `docs/_governance/dor.md`

## Epic Goal
Implement job queue infrastructure using Celery + Redis: job creation, status tracking, worker dispatch, retry policy, and status transitions (queued -> processing -> done/failed).

## Outcome
1. Celery task queue configured with Redis broker
2. Job creation from ingestion layer
3. Status tracking in PostgreSQL
4. Worker picks jobs and updates status
5. Retry policy for transient failures
6. GET endpoint returns current status

## In Scope
- Celery + Redis setup and configuration
- Job model: id, status, timestamps, metadata
- PostgreSQL schema for jobs table
- Status transitions: queued -> processing -> done/failed
- Idempotency-Key handling (dedupe)
- Retry policy (configurable retries, backoff)
- GET endpoint implementation

## Out of Scope
- Dead letter queue (should-have, not must-have)
- Priority queues
- Multi-worker scaling (works with single worker first)
- Actual transcription (EP-104)

## Dependencies
- EP-101 (Contract for status enum, response format)
- EP-102 (Ingestion layer creates jobs)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-301 | Setup Celery + Redis Infrastructure | Ready | Task queue, broker config |
| ST-302 | Implement Job Model and Status Tracking | Ready | PostgreSQL schema, transitions |
| ST-303 | Implement Idempotency-Key Handling | Ready | Dedupe duplicate submissions |

## Exit Criteria
1. Jobs can be created and queued
2. Workers receive jobs from queue
3. Status is tracked and retrievable via GET
4. Idempotency-Key prevents duplicate jobs
5. Failed jobs retry according to policy

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | Implements existing contract |
| adr_needed | lite | ADR-001 for queue choice (Redis + Celery) |
| diagrams_needed | sequence | Job flow diagram recommended |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Redis single point of failure | Medium | Acceptable for MVP, plan Sentinel for prod |
| Job state corruption | High | Transaction boundaries, idempotent operations |
