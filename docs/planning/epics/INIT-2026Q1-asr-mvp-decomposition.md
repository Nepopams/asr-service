# INIT-2026Q1-asr-mvp — Epic Decomposition Summary

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`

---

## Epic Overview

| Epic ID | Name | Stories | Status | Critical Path |
|---------|------|---------|--------|---------------|
| EP-101 | Contract & OpenAPI | 4 | Ready | **Yes** |
| EP-102 | Ingestion & Normalize | 3 | Ready | Yes |
| EP-103 | Job Orchestration | 3 | Ready | Yes |
| EP-104 | Whisper Inference | 2 | Partial (1 blocked) | Yes |
| EP-105 | Persistence & TTL | 3 | Partial (1 blocked) | No |
| EP-106 | Observability | 3 | Ready | No |
| EP-107 | Security Basics | 2 | Partial (1 blocked) | No |

**Total: 7 epics, 20 stories (17 ready, 3 need inputs)**

---

## Dependency Graph

```
                        EP-101 (Contract)
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
            EP-102 (Ingestion)   EP-107 (Security)
                    │
                    ▼
            EP-103 (Job Orchestration) ◄─── EP-105 (Persistence)
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
    EP-104 (Inference)   EP-106 (Observability)
```

### Critical Path
```
EP-101 → EP-102 → EP-103 → EP-104
```

### Parallel Streams (after EP-101)
- Stream A: EP-102 → EP-103 → EP-104 (core pipeline)
- Stream B: EP-105 (storage, can start with EP-103)
- Stream C: EP-106 (observability, can start with EP-103)
- Stream D: EP-107 (security, can start after EP-101)

---

## Story Readiness Report

### ✅ Ready (DoR passed) — 17 stories

| Story ID | Epic | Title |
|----------|------|-------|
| ST-101 | EP-101 | Define Core OpenAPI Schema |
| ST-102 | EP-101 | Define Error Codes and Response Format |
| ST-103 | EP-101 | Add OpenAPI Examples and Validation |
| ST-104 | EP-101 | Update Contracts Index |
| ST-201 | EP-102 | Implement File Upload Endpoint |
| ST-202 | EP-102 | Implement Audio Validation |
| ST-203 | EP-102 | Implement FFmpeg Normalization Pipeline |
| ST-301 | EP-103 | Setup Celery + Redis Infrastructure |
| ST-302 | EP-103 | Implement Job Model and Status Tracking |
| ST-303 | EP-103 | Implement Idempotency-Key Handling |
| ST-401 | EP-104 | Integrate Whisper Model Loading |
| ST-501 | EP-105 | Implement Object Storage Integration |
| ST-502 | EP-105 | Implement Result Persistence |
| ST-601 | EP-106 | Implement Structured Logging |
| ST-602 | EP-106 | Implement Prometheus Metrics |
| ST-603 | EP-106 | Implement Tracing Spans (Optional) |
| ST-702 | EP-107 | Implement Rate Limiting |

### ⚠️ Not Ready (Needs inputs) — 3 stories

| Story ID | Epic | Title | Blocker | Owner |
|----------|------|-------|---------|-------|
| ST-402 | EP-104 | Implement Transcription Worker | whisper vs faster-whisper | Architect |
| ST-503 | EP-105 | Implement TTL Cleanup Job | Exact TTL values | Product Owner |
| ST-701 | EP-107 | Implement API Key Authentication | Key storage mechanism | Architect/DevOps |

---

## Open Decisions

| # | Decision | Options | Recommendation | Owner | Blocks |
|---|----------|---------|----------------|-------|--------|
| 1 | Whisper library | openai-whisper / faster-whisper | faster-whisper (4x faster) | Architect | ST-402 |
| 2 | Audio TTL | 24h / 7d / configurable | 7 days (per MVP.md) | Product Owner | ST-503 |
| 3 | Text TTL | 30d / permanent / configurable | 30 days | Product Owner | ST-503 |
| 4 | API key storage | env / PostgreSQL / secrets manager | PostgreSQL (MVP) | Architect | ST-701 |

---

## Flags Summary (contract_impact / adr_needed / diagrams_needed)

| Epic | contract_impact | adr_needed | diagrams_needed |
|------|-----------------|------------|-----------------|
| EP-101 | **yes** | none | none |
| EP-102 | no | none | sequence (optional) |
| EP-103 | no | lite (queue choice) | sequence |
| EP-104 | no | lite (whisper choice) | none |
| EP-105 | no | lite (storage choice) | none |
| EP-106 | no | none | none |
| EP-107 | no | lite (auth choice) | none |

### Triggered Agents
- **contract-owner**: EP-101 (contract_impact=yes)
- **adr-designer**: EP-103, EP-104, EP-105, EP-107 (adr_needed=lite) — 4 ADR candidates
- **diagram-steward**: EP-102, EP-103 (optional sequence diagrams)

---

## Suggested Sprint 1 Scope

### Committed (EP-101 — Contract)
| Story ID | Title | Effort |
|----------|-------|--------|
| ST-101 | Define Core OpenAPI Schema | 1-2 days |
| ST-102 | Define Error Codes | 0.5-1 day |
| ST-103 | Add Examples and Validation | 0.5 day |
| ST-104 | Update Contracts Index | 0.5 day |

**Total: ~3-4 days**

### Stretch (EP-102 start)
| Story ID | Title | Effort |
|----------|-------|--------|
| ST-201 | File Upload Endpoint | 1 day |

### Rationale
- EP-101 blocks everything else
- Contract-first allows clients to start mock integration
- Low risk, well-defined scope
- Resolves open decision #1 (ADR for whisper choice) in parallel

---

## Next Steps

1. **Immediate:** Run `contract-owner` for EP-101 OpenAPI spec
2. **Resolve decisions:**
   - Architect: whisper vs faster-whisper (#1), API key storage (#4)
   - Product Owner: TTL values (#2, #3)
3. **Optional ADRs:**
   - ADR-001: Queue choice (Redis + Celery)
   - ADR-002: Whisper library choice
4. **Sprint planning:** Use `sprint-planner` with EP-101 stories

---

## File Structure Created

```
docs/planning/epics/
├── INIT-2026Q1-asr-mvp-decomposition.md  (this file)
├── EP-101/
│   ├── epic.md
│   └── stories/
│       ├── ST-101-core-openapi-schema.md
│       ├── ST-102-error-codes.md
│       ├── ST-103-examples-validation.md
│       └── ST-104-contracts-index.md
├── EP-102/
│   └── epic.md  (stories to be detailed)
├── EP-103/
│   └── epic.md
├── EP-104/
│   └── epic.md
├── EP-105/
│   └── epic.md
├── EP-106/
│   └── epic.md
└── EP-107/
    └── epic.md
```
