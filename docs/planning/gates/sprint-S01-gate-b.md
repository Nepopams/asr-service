# Gate B: Sprint S01 Commitment

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Sprint doc: `docs/planning/sprints/sprint-S01.md`
- DoR: `docs/_governance/dor.md`
- Contract: `docs/contracts/asr/openapi.yaml` ✅

---

## Gate Ask

**Утвердить Sprint Goal и committed scope для Sprint S01.**

---

## Sprint Goal

> Построить работающий pipeline от загрузки аудио до постановки в очередь:
> файл загружается → валидируется → нормализуется → создаётся job.

**Outcome:** `POST /api/v1/asr/transcriptions` принимает аудиофайл и возвращает `transcriptionId` со статусом `queued`.

---

## Committed Scope Summary

| Story ID | Epic | Title | DoR Status | Effort |
|----------|------|-------|------------|--------|
| ST-201 | EP-102 | Implement File Upload Endpoint | ✅ Ready | 1d |
| ST-202 | EP-102 | Implement Audio Validation | ✅ Ready | 1d |
| ST-203 | EP-102 | Implement FFmpeg Normalization | ✅ Ready | 1d |
| ST-301 | EP-103 | Setup Celery + Redis Infrastructure | ✅ Ready | 1d |

**Total: 4 stories, ~4 days effort**

---

## Stretch Scope

| Story ID | Epic | Title | DoR Status | Effort |
|----------|------|-------|------------|--------|
| ST-302 | EP-103 | Implement Job Model and Status Tracking | ✅ Ready | 1d |
| ST-601 | EP-106 | Implement Structured Logging | ✅ Ready | 0.5d |

---

## Out of Scope (explicit)

| What | Why | When |
|------|-----|------|
| GET endpoint | Depends on ST-302 | Sprint S02 |
| Whisper inference (EP-104) | Core pipeline first | Sprint S02 |
| Persistence (EP-105) | Core pipeline first | Sprint S02 |
| Security (EP-107) | MVP can work without initially | Sprint S02 |
| Idempotency-Key | Nice-to-have | Sprint S02 |

---

## Dependencies Check

| Dependency | Status | Blocker? |
|------------|--------|----------|
| EP-101 Contract (OpenAPI) | ✅ Done | No |
| FFmpeg in Docker | ✅ Available | No |
| Redis image | ✅ Available (docker hub) | No |
| Python 3.11+ | ✅ Available | No |
| Whisper decision | ⚠️ Open | No (not in S01) |
| TTL values | ⚠️ Open | No (not in S01) |
| API key storage | ⚠️ Open | No (not in S01) |

**No blockers for S01 scope.**

---

## Risks Assessment

| Risk | Likelihood | Impact | Mitigation | Status |
|------|------------|--------|------------|--------|
| FFmpeg format edge cases | Medium | Medium | Format whitelist, test samples | Accepted |
| Celery/Redis setup issues | Low | High | Health checks, docker-compose | Accepted |
| Memory on large files | Medium | Medium | Stream to disk | Accepted |
| Scope creep | Low | Medium | Strict out-of-scope list | Accepted |

---

## Capacity Confirmation

| Metric | Value |
|--------|-------|
| Available capacity | 5 days |
| Buffer (20%) | 1 day |
| Effective capacity | 4 days |
| Committed load | 4 days (4 stories) |
| Stretch load | 1.5 days (2 stories) |

**Assessment:** Committed scope fits within capacity. Stretch is realistic if no blockers.

---

## DoR Verification

All committed stories have:
- [x] Clear AC (acceptance criteria)
- [x] In/Out scope defined
- [x] Flags filled (contract_impact, adr_needed, diagrams_needed)
- [x] Dependencies identified
- [x] Test scenarios described
- [x] No blocking questions

---

## Missing Inputs

**None for S01 committed scope.**

Open decisions (не блокируют S01):
- whisper vs faster-whisper → нужно для S02
- TTL values → нужно для S02
- API key storage → нужно для S02

---

## Success Criteria

Sprint считается успешным если:

1. **Must achieve:**
   - `POST /transcriptions` returns 202 with transcriptionId
   - Invalid files return proper 400 errors (format, size, duration)
   - Celery worker starts and receives tasks
   - docker-compose up works

2. **Should achieve:**
   - Audio normalized to WAV 16kHz mono
   - All unit tests pass
   - ST-302 (Job Model) if time allows

3. **Won't achieve (OK):**
   - GET endpoint
   - Actual transcription
   - Persistence
   - Authentication

---

## Decision Required

- [ ] **APPROVE** — proceed with Sprint S01 as defined
- [ ] **ADJUST** — modify scope (specify changes)
- [ ] **BLOCK** — resolve issues first (specify blockers)

---

## Approval

| Role | Name | Decision | Date |
|------|------|----------|------|
| Product Owner | | | |
| Tech Lead | | | |

---

## Post-Approval Actions

After Gate B approval:
1. Create workpacks for each committed story (ST-201, ST-202, ST-203, ST-301)
2. Generate Codex prompts (PLAN → APPLY)
3. Begin implementation

---

## Next Sprint Preview (S02)

Likely scope:
- ST-302: Job Model and Status Tracking
- ST-303: Idempotency-Key
- ST-401, ST-402: Whisper inference
- GET endpoint implementation
- ST-601: Structured Logging (if not done in S01)
