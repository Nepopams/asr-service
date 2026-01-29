# Definition of Ready (DoR) — ASR Service

Story считается готовой к разработке, если выполнены все пункты ниже.

## Обязательные критерии (Must-have)

### 1. Чёткий scope
- [ ] In-scope и Out-of-scope описаны явно
- [ ] Acceptance Criteria (AC) — конкретные, измеримые условия приёмки
- [ ] Нет "скрытых" требований ("и ещё...")

### 2. Sources of Truth указаны
- [ ] Ссылка на scope anchor: release (`docs/planning/releases/*.md`) или initiative (`docs/planning/initiatives/*.md`)
- [ ] Ссылка на epic/story spec в `docs/planning/epics/`
- [ ] (если применимо) Ссылки на contracts / ADR / diagrams

### 3. Технический контекст
- [ ] Понятно, какие файлы/модули затрагиваются (или хотя бы направление)
- [ ] Зависимости на другие stories/epics явно указаны
- [ ] Нет блокирующих вопросов к PO/Architect

### 4. Флаги (для conditional artifacts)
Заполнены флаги:
- [ ] `contract_impact`: yes/no
- [ ] `adr_needed`: none/lite/full
- [ ] `diagrams_needed`: none/c4/sequence/deployment

### 5. Тестируемость
- [ ] Описаны ключевые test scenarios или примеры
- [ ] Известно, как верифицировать AC (команды/проверки)

## Рекомендуемые критерии (Should-have)

- [ ] Story оценена (effort/complexity)
- [ ] Риски идентифицированы (хотя бы кратко)
- [ ] Примеры данных/payload если применимо

## Tech stack checklist (специфично для ASR)

### Backend (Python/FastAPI)
- [ ] Понятно, какой endpoint/handler затрагивается
- [ ] Понятны зависимости (Whisper, FFmpeg, etc.)
- [ ] Интеграции (queue, storage) описаны

### Infra (Docker Compose / Kubernetes)
- [ ] Понятно, какие контейнеры/сервисы затрагиваются
- [ ] Если новый сервис — есть Dockerfile или описание
- [ ] Secrets / env vars описаны

### Тестирование
- [ ] Unit tests (pytest) + integration tests описаны
- [ ] Команды запуска: `pytest`, `docker compose up`, etc.

## Если story НЕ готова

Пометить статус **Needs inputs** и указать:
- Какие вопросы требуют ответа
- Кто должен ответить (PO, Architect, DevOps)
- Блокирующие зависимости

---

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: текущий release или initiative
- DoD: `docs/_governance/dod.md`
