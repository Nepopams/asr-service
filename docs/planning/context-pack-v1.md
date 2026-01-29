# ASR Context Pack v1

> Компактный контекст для декомпозиции эпиков и создания workpacks.
> Все факты взяты из репозиторных артефактов — ничего не придумано.

---

## 1. Product Goal (18 месяцев)

**Цель:** Единый сервис распознавания речи для всех продуктов компании (HomeTusk, TG-бот, другие клиенты).

**Pillars:**
1. Точность распознавания (Whisper, мониторинг WER)
2. Масштабируемость (GPU/CPU, async jobs, потоковая обработка)
3. Переиспользуемый контракт (REST/gRPC, OpenAPI, SDK)
4. Безопасность и приватность (шифрование, TTL, аутентификация)

**North Star Metric:** Latency < 3 сек для файлов до 60 секунд.

**Anti-scope:** Нет UI. Аудио не хранится дольше, чем нужно для обработки.

---

## 2. Roadmap (Now / Next / Later)

| Phase | Initiative | Описание |
|-------|------------|----------|
| **NOW** | INIT-2026Q1-asr-mvp | Batch API для аудио ≤60 сек, RU/EN, Whisper large-v3 |
| **NOW** | INIT-2026Q1-infra | Docker Compose MVP, очередь, хранилище, наблюдаемость |
| NEXT | INIT-2026Q2-streaming | WebSocket/gRPC для диктовки в реальном времени |
| NEXT | INIT-2026Q2-diarization | Разделение спикеров + таймкоды сегментов |
| LATER | Мультиязычность (ES, DE), tool-calling интеграция, TTS |

---

## 3. Current Scope Anchor (NOW — Q1 2026)

### Инициатива: INIT-2026Q1-asr-mvp

**Outcome:**
- Контейнеризованный сервис через Docker Compose (K8s-ready)
- REST endpoints: `POST /api/v1/asr/transcriptions`, `GET /api/v1/asr/transcriptions/{id}`
- Job-модель: queued → processing → done/failed
- Языки: RU, EN (languageHint + опционально auto)
- Модель: Whisper large-v3
- Нормализация: OGG/Opus, MP3, WAV, M4A → PCM/WAV 16k mono

**Ограничения MVP:**
- Длина аудио: ≤ 60 секунд
- Размер файла: ≤ 10 MB
- Приводим к mono 16k

**Non-goals MVP:**
- Streaming
- Диаризация
- Word-timestamps
- Языки кроме RU/EN

### Инициатива: INIT-2026Q1-infra

**Outcome:**
- `docker compose up` поднимает полный стек (api, worker, redis, postgres, minio)
- Celery + Redis для job processing
- MinIO для хранения аудио (dev), S3 (prod)
- Prometheus metrics, structured logs, OTLP tracing (опционально)

---

## 4. Нефункциональные требования (NFR)

### Latency & Performance
| Metric | Target | Source |
|--------|--------|--------|
| Latency (≤60s audio) | < 3 сек | product-goal.md |
| Success rate | ≥ 95% валидных файлов | MVP.md |
| WER (word error rate) | ≤ 15% на тестовом наборе | MVP.md |

### Limits
| Limit | Value | Source |
|-------|-------|--------|
| Max audio duration | 60 секунд | INIT-asr-mvp |
| Max file size | ~10 MB (конфигурируемо) | INIT-asr-mvp |
| Audio format | mono 16kHz PCM | INIT-asr-mvp |

### Privacy & TTL
| Data | TTL | Source |
|------|-----|--------|
| Аудио файлы | ≤ 7 дней (или не хранить) | MVP.md, INIT-asr-mvp |
| Текст результата | 30 дней или по флагу клиента | INIT-asr-mvp |
| Idempotency-Key | поддерживается | INIT-asr-mvp |

### Observability
- **Логи:** requestId/traceId + transcriptionId + latency + model
- **Метрики:** RPS, error rate, p95 latency, queue depth, GPU util, audio duration distribution
- **Трейсинг:** spans для ingestion/normalize/worker/inference/persist

---

## 5. Deployment Reality: Docker-first

```
Phase 1 (MVP):     Docker Compose (single host)
                   ├── asr-api (FastAPI)
                   ├── asr-worker (Celery)
                   ├── redis
                   ├── postgres
                   └── minio

Phase 2 (Scale):   Kubernetes (отложено)
```

**Важно:** Kubernetes НЕ является целью MVP. Архитектура K8s-ready (stateless, env config, разделение API/Worker), но деплой через Docker Compose.

**Tech Stack (зафиксирован в tech-stack.md):**
- Python 3.11+, FastAPI
- Celery + Redis
- Whisper large-v3
- FFmpeg для нормализации
- PostgreSQL (metadata), MinIO/S3 (audio)
- Prometheus, structlog, OpenTelemetry

---

## 6. API Contract (ожидаемый)

### Endpoints
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/asr/transcriptions` | Создать job транскрипции |
| GET | `/api/v1/asr/transcriptions/{id}` | Получить статус/результат |
| GET | `/healthz` | Health check |
| GET | `/readyz` | Readiness check |
| GET | `/metrics` | Prometheus metrics |

### Request (POST)
```
Content-Type: multipart/form-data
- file: audio file (OGG, MP3, WAV, M4A)
- languageHint: ru|en|auto
- timestamps: none|segments (MVP: none)
- punctuation: true|false (MVP: true)
- profanityFilter: off|mask (MVP: off)
Header: Idempotency-Key (optional)
```

### Response (GET)
```json
{
  "id": "uuid",
  "status": "queued|processing|done|failed",
  "text": "распознанный текст",
  "segments": [...],  // если timestamps=segments
  "model": "whisper-large-v3",
  "durationMs": 12345,
  "lang": "ru",
  "createdAt": "...",
  "finishedAt": "...",
  "error": null
}
```

### Error Codes
- 400 — невалидный запрос (длительность, формат)
- 413 — файл слишком большой
- 401/403 — auth errors
- 429 — rate limit exceeded

**Статус контракта:** НЕ СОЗДАН (Draft в contracts-index.md). OpenAPI файл `docs/contracts/asr/openapi.yaml` — отсутствует.

---

## 7. Open Decisions / Unknowns

| # | Вопрос | Статус | Блокирует |
|---|--------|--------|-----------|
| 1 | Точная схема OpenAPI (request/response fields) | Не зафиксирован | EP-101 (Contract) |
| 2 | Хранить ли аудио вообще? Или только в памяти? | Не зафиксирован | EP-105 (Persistence) |
| 3 | Конкретная политика TTL (24h audio, 30d text?) | Упоминается, но не формализовано | EP-105 |
| 4 | Auth механизм (API key, JWT, gateway?) | "Минимально — service token / API key" | EP-107 (Security) |
| 5 | Rate limiting (где? значения?) | Не зафиксирован | EP-107 |
| 6 | whisper vs faster-whisper | tech-stack.md: "openai-whisper или faster-whisper" | EP-104 (Inference) |
| 7 | GPU fallback на CPU — как именно? | Упоминается, не детализировано | EP-104, EP-202 |
| 8 | CI pipeline (GitHub Actions? другой?) | "Примитивный CI" | EP-201 |
| 9 | Тестовый набор аудио для WER | Упоминается, не создан | EP-106 |
| 10 | Конкретные error codes и messages | Не специфицированы | EP-101 |

---

## 8. Suggested First Epic: EP-101 — Contract & OpenAPI

### Почему первый?

1. **Contract-first principle** — зафиксировать API до начала реализации (CLAUDE.md: "contract-first for integrations")
2. **Нет зависимостей** — не требует инфраструктуры, кода, GPU
3. **Разблокирует клиентов** — HomeTusk и TG-бот могут начинать mock-интеграцию
4. **Разблокирует другие эпики** — EP-102..EP-107 зависят от контракта
5. **Быстрая верификация** — OpenAPI можно валидировать и документировать сразу

### Ожидаемые deliverables EP-101
- `docs/contracts/asr/openapi.yaml` — полная спецификация
- `docs/contracts/asr/errors.md` — коды ошибок, форматы, примеры
- Обновлённый `docs/_indexes/contracts-index.md`
- (опционально) ADR-001 если job-модель требует обоснования

### Flags для EP-101
- `contract_impact`: **yes** (это и есть контракт)
- `adr_needed`: **none** или **lite** (job-модель может быть очевидной)
- `diagrams_needed`: **none** (контракт = текст/yaml)

---

## Sources of Truth

- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- MVP scope: `docs/planning/releases/MVP.md`
- NOW initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Infra initiative: `docs/planning/initiatives/INIT-2026Q1-infra.md`
- Tech stack: `docs/planning/strategy/tech-stack.md`
- DoR: `docs/_governance/dor.md`
- DoD: `docs/_governance/dod.md`

---

*Context Pack v1 — 2026-01-29*
