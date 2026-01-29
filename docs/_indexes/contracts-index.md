# Contracts Index — ASR Service

API контракты и схемы данных.

## REST API

| Contract | Path | Version | Status | Owner |
|----------|------|---------|--------|-------|
| ASR Batch API | [`docs/contracts/asr/openapi.yaml`](../contracts/asr/openapi.yaml) | v1 | **Active** | ASR Team |
| ASR Error Codes | [`docs/contracts/asr/errors.md`](../contracts/asr/errors.md) | v1 | **Active** | ASR Team |

### ASR Batch API Overview

**Endpoints:**
- `POST /api/v1/asr/transcriptions` — создать транскрипцию
- `GET /api/v1/asr/transcriptions/{id}` — получить статус/результат
- `GET /healthz` — liveness probe
- `GET /readyz` — readiness probe
- `GET /metrics` — Prometheus metrics

**Key Features:**
- Job-модель: `queued` → `processing` → `done` | `failed`
- Языки: ru, en, auto
- Лимиты: ≤60 сек, ≤10 MB
- Idempotency-Key support
- Форматы: OGG/Opus, MP3, WAV, M4A

## Event Schemas (AsyncAPI / JSON Schema)

| Schema | Path | Status |
|--------|------|--------|
| *(не требуется для MVP)* | - | - |

## DTO / Internal Contracts

| Contract | Path | Status |
|----------|------|--------|
| *(внутренние DTO определены в OpenAPI)* | - | - |

---

## Validation

```bash
# Lint OpenAPI with Spectral
npx @stoplight/spectral-cli lint docs/contracts/asr/openapi.yaml

# Alternative: swagger-cli
npx swagger-cli validate docs/contracts/asr/openapi.yaml
```

---

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Contract files: `docs/contracts/**`
