# Workpack: {ST-XXX} — {Story Title}

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Story spec: `docs/planning/epics/{EPIC_ID}/stories/{ST-XXX}.md`
- DoD: `docs/_governance/dod.md`
<!-- Conditional (include only if relevant): -->
<!-- - Contract: `docs/contracts/...` -->
<!-- - ADR: `docs/adr/ADR-XXX.md` -->
<!-- - Diagram: `docs/diagrams/...` -->

## Status
- [ ] Ready for Codex

## Outcome
{Что будет работать после выполнения этого workpack}

## Acceptance Criteria
1. {AC1 — конкретный, верифицируемый}
2. {AC2}
3. ...

## Files to Change

### Create
| Path | Purpose |
|------|---------|
| `src/...` | ... |

### Modify
| Path | What to change |
|------|----------------|
| `src/...` | ... |

### Do NOT Touch
- `src/...` — {причина}

## Implementation Plan (commit-sized steps)

### Step 1: {название}
- Что делаем: ...
- Файлы: ...
- Проверка: ...

### Step 2: {название}
- ...

## Verification Commands

```bash
# Unit tests
pytest tests/unit/ -v

# Integration tests
pytest tests/integration/ -v

# Lint
ruff check .

# Build
docker compose build

# Smoke test
docker compose up -d
curl http://localhost:8000/healthz
docker compose down
```

## Expected Results
- All tests pass
- Lint clean
- Service starts and responds to health check

## Tests to Write/Update
| Test file | What to test |
|-----------|--------------|
| `tests/unit/test_...py` | ... |

## DoD Checklist
- [ ] AC verified
- [ ] Tests written and passing
- [ ] Lint clean
- [ ] Docker build works
- [ ] Docs updated (if applicable)
- [ ] Review passed

## Risks
| Risk | Mitigation |
|------|------------|
| ... | ... |

## Rollback
{Как откатить изменения, если что-то пойдёт не так}

---

## Prompt Pack (после approval)
- `prompt-plan.md` — генерируется после approval workpack
- `prompt-apply.md` — генерируется после Codex PLAN phase
