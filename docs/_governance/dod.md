# Definition of Done (DoD) — ASR Service

Story считается завершённой, если выполнены все пункты ниже.

## Обязательные критерии (Must-have)

### 1. Код
- [ ] Все Acceptance Criteria выполнены и верифицированы
- [ ] Код написан, прошёл review (или self-review при solo work)
- [ ] Нет TODO/FIXME относящихся к этой story
- [ ] Type hints (Python) там, где уместно

### 2. Тесты
- [ ] Unit tests написаны и проходят: `pytest tests/unit/`
- [ ] Integration tests (если применимо): `pytest tests/integration/`
- [ ] Тесты покрывают happy path + основные edge cases
- [ ] Все тесты зелёные в CI (или локально при отсутствии CI)

### 3. Качество кода
- [ ] Linting пройден: `ruff check .` или `flake8`
- [ ] Formatting: `black --check .` или `ruff format --check .`
- [ ] Нет критических security warnings

### 4. Документация
- [ ] Если новый endpoint — OpenAPI spec обновлён (`docs/contracts/`)
- [ ] Если ADR требовался — ADR создан/обновлён (`docs/adr/`)
- [ ] Если диаграммы требовались — диаграммы обновлены (`docs/diagrams/`)
- [ ] README/inline comments при необходимости

### 5. Инфраструктура (если применимо)
- [ ] Docker image собирается: `docker compose build`
- [ ] Сервис запускается: `docker compose up`
- [ ] Health check проходит: `/healthz` или аналог

### 6. Governance
- [ ] Workpack checklist выполнен
- [ ] Evidence зафиксировано (ссылки на PR/commit/test output)
- [ ] GO от review gate (или обоснованный bypass)

## Рекомендуемые критерии (Should-have)

- [ ] Метрики/логи добавлены для новой функциональности
- [ ] Нет регрессий в существующих тестах
- [ ] Производительность не ухудшилась критично

## Verification commands (ASR-specific)

```bash
# Linting
ruff check . --fix
black --check .

# Tests
pytest tests/ -v

# Build
docker compose build

# Run
docker compose up -d
curl http://localhost:8000/healthz

# Cleanup
docker compose down
```

## Если story НЕ завершена

Пометить:
- Что именно не выполнено
- Блокирующие issues
- План устранения

---

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: текущий release или initiative
- DoR: `docs/_governance/dor.md`
