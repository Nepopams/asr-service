# Tech Stack — ASR Service

## Выбранный стек

### Backend Service
| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | **Python 3.11+** | Экосистема ML/AI, Whisper native |
| Framework | **FastAPI** | Async, OpenAPI auto-gen, production-ready |
| Task Queue | **Celery + Redis** | Надёжная job processing, retry, monitoring |
| ASR Model | **Whisper large-v3** | Open-source, multilang, proven quality |
| Audio Processing | **FFmpeg** | Universal audio conversion |

### Infrastructure (MVP)
| Component | Choice | Rationale |
|-----------|--------|-----------|
| Containerization | **Docker Compose** | Простота, single-host MVP |
| Object Storage | **MinIO** (dev) / **S3** (prod) | S3-compatible, TTL support |
| Database | **PostgreSQL** | Metadata, job status, reliable |
| Queue Backend | **Redis** | Celery broker + result backend |

### Observability
| Component | Choice | Rationale |
|-----------|--------|-----------|
| Metrics | **Prometheus** | Industry standard |
| Logging | **structlog** → stdout | Container-native, JSON logs |
| Tracing | **OpenTelemetry** (optional MVP) | Correlation across services |

### Development
| Tool | Purpose |
|------|---------|
| `pytest` | Unit + integration tests |
| `ruff` | Linting + formatting |
| `black` | Code formatting (alt to ruff format) |
| `mypy` | Type checking (optional) |
| `docker compose` | Local development |

## Границы / Anti-scope

### Что НЕ используем в MVP
- **Kubernetes** — отложено до масштабирования (после Docker Compose работает)
- **Kafka** — overkill для MVP, Redis достаточно
- **GPU autoscaling** — manual scaling в MVP, автоскейлинг после K8s
- **gRPC** — REST first, gRPC опционально для streaming

### Технологические риски
| Risk | Mitigation |
|------|------------|
| Whisper GPU memory | Модель large-v3 требует ~10GB VRAM; fallback на CPU (медленнее) |
| FFmpeg edge cases | Whitelist форматов, тестовый набор аудио |
| Redis single point | Для MVP ok; prod — Redis Sentinel или managed |

## Версии (pinned)
```
python = ">=3.11,<3.13"
fastapi = ">=0.100"
celery = ">=5.3"
redis = ">=4.5"
openai-whisper = "latest" # или faster-whisper
ffmpeg = "6.x"
```

## Deployment Progression

```
Phase 1 (MVP):     Docker Compose (single host)
                   ├── asr-api (FastAPI)
                   ├── asr-worker (Celery)
                   ├── redis
                   ├── postgres
                   └── minio

Phase 2 (Scale):   Kubernetes (multi-node)
                   ├── GPU node pool
                   ├── HPA for workers
                   └── Managed services (RDS, ElastiCache)
```

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- MVP scope: `docs/planning/releases/MVP.md`
