# Diagrams Index — ASR Service

Архитектурные диаграммы (diagrams as code).

## C4 Model

| Level | Diagram | Path | Status |
|-------|---------|------|--------|
| Context | ASR System Context | `docs/diagrams/c4-context.puml` | Draft |
| Container | ASR Containers | `docs/diagrams/c4-container.puml` | Draft |

## Sequence Diagrams

| Flow | Path | Status |
|------|------|--------|
| Batch transcription | `docs/diagrams/seq-batch-transcription.puml` | Draft |

## Deployment Diagrams

| Environment | Path | Status |
|-------------|------|--------|
| Docker Compose (dev) | `docs/diagrams/deploy-docker-compose.puml` | Draft |

---

## Rendering

Диаграммы написаны на PlantUML. Для рендеринга:
- VS Code extension: PlantUML
- CLI: `plantuml docs/diagrams/*.puml`
- Online: https://www.plantuml.com/plantuml/

---

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Diagram files: `docs/diagrams/**`
