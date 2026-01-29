# Sprint S01 — Core Pipeline Foundation

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Tech stack: `docs/planning/strategy/tech-stack.md`
- DoR: `docs/_governance/dor.md`
- DoD: `docs/_governance/dod.md`
- Contract: `docs/contracts/asr/openapi.yaml` ✅

---

## Sprint Goal

**Построить работающий pipeline от загрузки аудио до постановки в очередь**:
файл загружается → валидируется → нормализуется → создаётся job в очереди.

К концу спринта: `POST /api/v1/asr/transcriptions` принимает аудиофайл и возвращает `transcriptionId` со статусом `queued`.

---

## Capacity Note

- Участники: 1 разработчик (Codex)
- Рабочих дней: 5 (1 неделя)
- Буфер на непредвиденное: 20%
- Эффективная capacity: ~4 дня

---

## Scope

### Committed (must-deliver)

| Story ID | Epic | Title | Effort | Status |
|----------|------|-------|--------|--------|
| ST-201 | EP-102 | Implement File Upload Endpoint | 1d | Ready |
| ST-202 | EP-102 | Implement Audio Validation | 1d | Ready |
| ST-203 | EP-102 | Implement FFmpeg Normalization Pipeline | 1d | Ready |
| ST-301 | EP-103 | Setup Celery + Redis Infrastructure | 1d | Ready |

**Total committed: ~4 days**

### Stretch (if time allows)

| Story ID | Epic | Title | Effort | Status |
|----------|------|-------|--------|--------|
| ST-302 | EP-103 | Implement Job Model and Status Tracking | 1d | Ready |
| ST-601 | EP-106 | Implement Structured Logging | 0.5d | Ready |

### Out of Scope (explicit deferral)

- ST-303 (Idempotency-Key) — Sprint S02
- ST-401, ST-402 (Whisper inference) — Sprint S02
- ST-501, ST-502, ST-503 (Persistence) — Sprint S02
- ST-701, ST-702 (Security) — Sprint S02
- GET endpoint implementation — Sprint S02 (после ST-302)
- Health endpoints — Sprint S02

---

## Sprint Backlog Details

### ST-201: Implement File Upload Endpoint

**Goal:** POST /api/v1/asr/transcriptions принимает multipart/form-data

**Acceptance Criteria:**
1. FastAPI endpoint принимает file upload
2. Параметры languageHint, timestamps, punctuation, profanityFilter парсятся
3. Возвращает 202 с transcriptionId (пока mock UUID)
4. Возвращает 400 если file отсутствует

**Files to create:**
- `src/api/routes/transcriptions.py`
- `src/api/schemas/transcription.py`
- `src/main.py` (FastAPI app)

**Verification:**
```bash
curl -X POST http://localhost:8000/api/v1/asr/transcriptions \
  -F "file=@test.ogg" \
  -F "languageHint=ru"
# Expected: 202 {"id": "uuid", "status": "queued", ...}
```

---

### ST-202: Implement Audio Validation

**Goal:** Валидация формата, размера и длительности аудио

**Acceptance Criteria:**
1. Проверка MIME type (OGG, MP3, WAV, M4A)
2. Проверка размера <= 10 MB
3. Извлечение длительности через ffprobe
4. Проверка длительности <= 60 сек
5. Правильные коды ошибок: INVALID_FORMAT, FILE_TOO_LARGE, AUDIO_TOO_LONG

**Files to create:**
- `src/services/audio_validator.py`
- `src/core/exceptions.py`

**Verification:**
```bash
# Too long audio
curl -X POST ... -F "file=@long_audio.mp3"
# Expected: 400 {"code": "AUDIO_TOO_LONG", ...}

# Invalid format
curl -X POST ... -F "file=@video.mp4"
# Expected: 400 {"code": "INVALID_FORMAT", ...}
```

---

### ST-203: Implement FFmpeg Normalization Pipeline

**Goal:** Конвертация любого входного формата в PCM WAV 16kHz mono

**Acceptance Criteria:**
1. FFmpeg pipeline: input → PCM WAV 16kHz mono
2. Поддержка OGG/Opus, MP3, WAV, M4A
3. Output сохраняется во временный файл
4. Cleanup временных файлов после обработки

**Files to create:**
- `src/services/audio_normalizer.py`

**Verification:**
```bash
# Unit test
pytest tests/unit/test_audio_normalizer.py -v

# Manual: проверить что output = WAV 16kHz mono
ffprobe output.wav
```

---

### ST-301: Setup Celery + Redis Infrastructure

**Goal:** Celery worker может получать tasks из Redis

**Acceptance Criteria:**
1. docker-compose.yml с redis сервисом
2. Celery app настроен с Redis broker
3. Worker запускается и подключается к Redis
4. Test task успешно выполняется

**Files to create:**
- `docker-compose.yml` (redis service)
- `src/worker/celery_app.py`
- `src/worker/tasks.py` (placeholder transcribe task)

**Verification:**
```bash
# Start stack
docker compose up -d redis
celery -A src.worker.celery_app worker --loglevel=info

# Send test task
python -c "from src.worker.tasks import test_task; test_task.delay()"
# Expected: task executes in worker logs
```

---

## Dependencies

| Dependency | Type | Status | Owner |
|------------|------|--------|-------|
| EP-101 Contract | Internal | ✅ Done | - |
| FFmpeg binary | External | Available in Docker | DevOps |
| Redis | Infrastructure | docker-compose | DevOps |
| Python 3.11+ | Environment | Available | DevOps |

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| FFmpeg edge cases with formats | Medium | Medium | Strict format whitelist, test samples |
| Celery/Redis connection issues | Low | High | Health checks, retry logic |
| Large file memory consumption | Medium | Medium | Stream to disk, not memory |
| Docker setup delays | Low | Medium | Pre-build images, docker-compose ready |

---

## Definition of Done (Sprint level)

- [ ] POST /transcriptions returns 202 with transcriptionId
- [ ] Invalid files return proper 400 errors
- [ ] Audio normalized to WAV 16kHz mono
- [ ] Celery worker receives tasks from Redis
- [ ] All unit tests pass
- [ ] docker-compose up starts required services
- [ ] Code reviewed (or self-reviewed)

---

## Demo Plan

**What to demonstrate:**
1. `docker compose up` starts the stack
2. Upload valid audio → get 202 + transcriptionId
3. Upload invalid format → get 400 INVALID_FORMAT
4. Upload too long audio → get 400 AUDIO_TOO_LONG
5. Show normalized audio output (WAV 16kHz mono)
6. Show Celery worker logs receiving task

**Demo environment:** Local Docker Compose

---

## Retrospective Template

### What went well
-

### What could improve
-

### Action items
- [ ]

---

## Artifacts to Produce

| Artifact | Path | Story |
|----------|------|-------|
| FastAPI app | `src/main.py` | ST-201 |
| Transcription routes | `src/api/routes/transcriptions.py` | ST-201 |
| Request/Response schemas | `src/api/schemas/transcription.py` | ST-201 |
| Audio validator | `src/services/audio_validator.py` | ST-202 |
| Exceptions | `src/core/exceptions.py` | ST-202 |
| Audio normalizer | `src/services/audio_normalizer.py` | ST-203 |
| Celery app | `src/worker/celery_app.py` | ST-301 |
| Celery tasks | `src/worker/tasks.py` | ST-301 |
| Docker Compose | `docker-compose.yml` | ST-301 |
| Unit tests | `tests/unit/test_*.py` | All |
