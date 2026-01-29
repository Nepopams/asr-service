# INIT-2026Q1-infra — Инфраструктура ASR: Docker Compose MVP → Kubernetes ready

## TL;DR
Поднять "скелет" инфраструктуры для ASR-сервиса: **Docker Compose для MVP** (single-host), с чистой архитектурой готовой к миграции в Kubernetes позже. Очередь, объектное хранилище, наблюдаемость, безопасная конфигурация.

## Problem / Why now
- ASR — тяжёлая штука: CPU+GPU, очереди, хранение артефактов, ретраи.
- Без инфраструктурного MVP "продуктовый" MVP будет хрупким прототипом.
- **Docker-first**: быстрый старт без overhead Kubernetes; миграция в K8s — Phase 2.

## Outcome
1) ASR сервис запускается через **Docker Compose** (single-host MVP).
2) Архитектура **K8s-ready**: разделение API/Worker, stateless services, config через env.
3) Очередь для jobs: **Redis + Celery** (выбор зафиксирован в tech-stack.md).
4) Объектное хранилище: **MinIO** (dev) / S3 (prod) + TTL/retention.
5) Наблюдаемость:
   - метрики Prometheus,
   - логи (stdout → JSON structured),
   - (опционально) трейсинг (OTLP).
6) CI: сборка образа, линт/тесты, публикация (dev окружение минимум).

## In Scope
### Контейнеризация и релизный пайплайн
- Dockerfile (multi-stage, slim runtime).
- Версионирование образов.
- Конфигурация через env (12-factor ready).
- Docker Compose для локальной разработки и MVP деплоя.
- Примитивный CI pipeline (build/test/push).

### Docker Compose (MVP)
- `docker-compose.yml` с сервисами: api, worker, redis, postgres, minio.
- Health checks для всех сервисов.
- Volume mounts для persistence (dev).
- GPU passthrough через nvidia-docker (если GPU доступен).
- Отдельные контейнеры: API vs Worker.

### Kubernetes (Phase 2 — после MVP)
- Deployment/Service/Ingress манифесты.
- GPU node pool + scheduling.
- HPA для workers.
- *Отложено до стабилизации Docker Compose MVP.*

### Очередь и обработка
- Отдельный worker, который читает очередь и пишет результат.
- Retry policy:
  - transient errors → retry N раз,
  - hard fail → `failed`.
- Dead-letter queue (если технологически доступно) или отдельный статус.

### Хранилище
- Object storage:
  - upload аудио (если вы храните),
  - промежуточные файлы normalize,
  - TTL cleanup job.
- Metadata store:
  - Postgres/SQLite (dev) / Postgres (prod) или другой store.
  - Минимальная схема: jobs, status, timestamps, lang, model, error.

### Observability
- Prometheus metrics endpoint `/metrics`.
- Корреляция: requestId/traceId пробрасывается API → worker.
- Dashboards (минимум): throughput, latency, error rate, queue depth, worker time.

### Безопасность
- Secrets management (минимум): API keys, DB creds, S3 creds.
- Network egress ограничения (если требуются).
- Rate limits (на gateway или в сервисе).

## Out of Scope
- Streaming инфраструктура (сессии/WS/gRPC, sticky routing) — это `INIT-2026Q2-streaming`.
- Диаризация pipeline — это `INIT-2026Q2-diarization`.
- Мультикластер/мультирегион/DR — позже.

## Decision points (зафиксировать в ADR при необходимости)
1) Выбор очереди (Redis/Rabbit/Kafka) и почему.
2) Храним ли аудио вообще? (и если да — где/как/TTL)
3) Postgres vs другой store.
4) GPU autoscaling подход (HPA на кастомных метриках / cluster autoscaler).

## Risks
- GPU autoscaler может “не успевать” → очередь растёт → задержки.
- Дорогие ошибки конфигурации (неправильные limits/requests).
- Security: утечки аудио/текста при логировании.

## Exit Criteria
### Must-have
1) `docker compose up` поднимает полный стек (API + worker + redis + postgres + minio).
2) Воркеры реально получают jobs из очереди и завершают их.
3) Есть базовые метрики и логи.
4) GPU inference работает (если GPU доступен; fallback на CPU).
5) Secrets через `.env` файл (не в репо).

### Should-have
- Автоочистка TTL (cron container или script).
- Минимальный health dashboard.
- Helm/Kustomize манифесты для Phase 2 (K8s).

## Suggested Epic breakdown
- EP-201 Container & CI: Dockerfile (api + worker) + build pipeline.
- EP-202 Docker Compose: полный стек для локальной разработки и MVP.
- EP-203 Queue setup: Redis + Celery + мониторинг глубины очереди.
- EP-204 Storage setup: MinIO + TTL policy + credentials.
- EP-205 Observability: metrics/logging/tracing endpoints.
- EP-206 (Phase 2) K8s manifests: Helm/Kustomize для production.

## Deliverables
- `docker-compose.yml` + `docker-compose.override.yml` (dev)
- `Dockerfile` (multi-stage)
- `.env.example` (template для secrets)
- `docs/adr/ADR-001-queue-choice.md` (Redis + Celery rationale)
- `docs/diagrams/c4-container.puml` (минимальная C4 контейнерка)
- (Phase 2) `deploy/helm/asr/*` или `deploy/kustomize/*`

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- Scope anchor: `docs/planning/initiatives/INIT-2026Q1-infra.md` (этот документ)
