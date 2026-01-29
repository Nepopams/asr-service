# EP-106 — Observability

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- DoR: `docs/_governance/dor.md`

## Epic Goal
Implement observability stack: structured logging, Prometheus metrics, and optional tracing for monitoring service health and performance.

## Outcome
1. Structured JSON logs with requestId/transcriptionId correlation
2. Prometheus metrics endpoint (/metrics)
3. Key metrics: RPS, latency p50/p95/p99, error rate, queue depth
4. Optional: OpenTelemetry tracing spans

## In Scope
- structlog configuration for JSON logging
- Request ID generation and propagation
- Prometheus metrics (FastAPI integration)
- Metrics: http_requests_total, http_request_duration, transcription_duration, queue_depth, errors_total
- /metrics endpoint
- Log correlation: requestId -> transcriptionId -> worker

## Out of Scope
- Dashboards (Grafana setup is infra)
- Alerting rules
- Log aggregation (ELK/Loki is infra)
- APM integration

## Dependencies
- EP-103 (Queue metrics depend on job orchestration)
- INIT-2026Q1-infra (Prometheus scraping)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-601 | Implement Structured Logging | Ready | structlog + requestId |
| ST-602 | Implement Prometheus Metrics | Ready | FastAPI + custom metrics |
| ST-603 | Implement Tracing Spans (Optional) | Ready | OpenTelemetry basic |

## Exit Criteria
1. Logs are JSON structured with correlation IDs
2. /metrics endpoint returns Prometheus format
3. Key metrics are exposed
4. Latency can be measured per stage

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | /metrics is utility endpoint |
| adr_needed | none | Standard observability |
| diagrams_needed | none | N/A |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| Metric cardinality explosion | Low | Limit labels |
| Logging overhead | Low | Async logging, sampling |
