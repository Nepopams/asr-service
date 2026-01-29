# INIT-2026Q1-asr-mvp — ASR MVP: batch API (<=60s) на Whisper large-v3

## TL;DR
Сделать первый рабочий ASR-сервис как переиспользуемую capability: REST API для транскрипции коротких аудиофайлов (до 60 сек), RU/EN, с job-моделью (queued → processing → done/failed), хранением результатов и минимальной операционкой (логирование/метрики/трейсы).

## Problem / Why now
- Нужен базовый голосовой ввод (HomeTusk) и повторное использование (TG-бот, другие клиенты).
- Без единого контракта каждый клиент станет “мини-FFmpeg + мини-Whisper”, что быстро превратится в хаос.
- MVP нужен, чтобы зафиксировать: контракт, формат данных, политику хранения, NFR и эксплуатационную модель.

## Outcome (что будет на выходе)
1) написать “работающий контейнеризованный сервис, разворачиваемый через Docker Compose (single-host), подготовленный к переносу в Kubernetes позже”.
2) REST endpoint:
   - `POST /api/v1/asr/transcriptions`
   - `GET  /api/v1/asr/transcriptions/{id}`
3) Поддержка RU/EN (languageHint + автоопределение опционально).
4) Модель: Whisper **large-v3** (точка расширения на другие модели/провайдеры).
5) Нормализация аудио (OGG/Opus, MP3, WAV, M4A → единый PCM/WAV 16k mono).
6) База метаданных/результатов + политика TTL (аудио и/или текст).
7) Идемпотентность (Idempotency-Key).

## In Scope
### API / контракт
- Job-based модель (даже если “быстро”): создание транскрипции возвращает `transcriptionId` и начальный `status`.
- Параметры:
  - `languageHint`: `ru|en|auto` (MVP: ru/en, auto можно как “best effort”)
  - `timestamps`: `none|segments` (MVP: none; segments опционально)
  - `punctuation`: `true|false` (MVP: true)
  - `profanityFilter`: `off|mask` (MVP: off)
- Ответ `GET` содержит:
  - `status`, `text`, `segments[]` (если включено), `model`, `durationMs`, `lang`, `createdAt`, `finishedAt`, `error`.

### Ограничения MVP
- Длина аудио: **<= 60 секунд**.
- Размер файла: например <= 10MB (точное значение — в конфиге).
- Одноканальное/стерео: приводим к mono 16k.

### Обработка
- Вход: `multipart/form-data` (upload) + (опционально позже) `audioUrl` (presigned).
- Внутри: ingestion → normalize → enqueue job → worker → whisper → persist result.

### Безопасность / приватность
- Auth: минимально — service token / API key (зависит от вашего gateway).
- Политика хранения:
  - аудио: TTL (например 24 часа) или вообще не хранить (если всё в памяти/временное хранилище).
  - текст: TTL (например 30 дней) или постоянное хранение только по флагу клиента.

### Наблюдаемость
- Логи: requestId/traceId + transcriptionId + latency + model.
- Метрики:
  - RPS, ошибки по кодам, p95 latency по endpoint’ам,
  - время очереди и обработки,
  - GPU util (если доступно),
  - длительность аудио распределение.
- Трейсинг (минимум): span’ы ingestion/normalize/worker/inference/persist.

## Out of Scope (Non-goals)
- Streaming (живой диктант).
- Диаризация.
- Word-timestamps.
- Сложная мультиязычность и кастомные словари.
- “Распознавание всего мира” (шумоподавление, эхокомпенсация, wake-word) — позже.

## Dependencies / Assumptions
- Infra-инициатива `INIT-2026Q1-infra` поставляет: контейнеризацию, очередь, объектное хранилище/TTL, GPU-узлы, autoscaling.
- Есть выбранный способ секретов (K8s secrets / external secret manager).
- Есть базовый gateway/ingress (или напрямую сервис).

## Risks (ROAM-lite)
- **R**: GPU capacity / отсутствие узлов → деградация, очередь растёт. (Mitigate: лимиты/квоты, HPA, backpressure)
- **R**: “FFmpeg-зоопарк” форматов → падения/время нормализации. (Mitigate: строгий whitelist, тестовые образцы)
- **A**: privacy/retention (голос = чувствительные данные) → риск хранения. (Mitigate: TTL по умолчанию, минимизация хранения)
- **M**: качество RU/EN на шумных аудио → жалобы. (Mitigate: честные ограничения, бета-статус, метрики качества)

## Exit Criteria (критерии закрытия инициативы)
### Must-have
1) `POST` принимает файл и возвращает `transcriptionId` в 95% валидных кейсов.
2) `GET` возвращает `done` и `text` для валидного входа (RU/EN).
3) Ограничения по длительности/размеру enforced (400/413 с понятным текстом ошибки).
4) Идемпотентность: повторный `POST` с тем же `Idempotency-Key` не создаёт новый job.
5) Базовые метрики/логи/трейсы доступны в окружении (dev/prod).

### Should-have
- Нормальная обработка OGG/Opus (как TG voice note) как “первый приоритет”.
- Health endpoints `/healthz`, `/readyz`.

## Suggested Epic / Story breakdown (для epic-decomposer)
- EP-101 Contract & OpenAPI: схема запросов/ответов, ошибки, лимиты.
- EP-102 Ingestion & Normalize: принятие файла, ffmpeg pipeline, валидация.
- EP-103 Job orchestration: очередь, воркеры, статусы, retry policy.
- EP-104 Whisper inference: обвязка модели large-v3, конфиги, timeouts.
- EP-105 Persistence & TTL: хранение результатов/метаданных, политика очистки.
- EP-106 Observability: метрики/логи/трейсы, dashboards (минимум).
- EP-107 Security basics: auth, rate limiting, audit fields.

## Deliverables (артефакты)
- `docs/contracts/asr/openapi.yaml` (или ваш путь в contracts).
- ADR (если нужно): выбор job-модели, выбор хранения аудио/TTL, выбор очереди.
- Диаграмма: C4 контейнерная (ASR API, queue, storage, worker, GPU node pool).

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- Scope anchor: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md` (этот документ)
