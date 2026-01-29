# INIT-2026Q2-streaming — Streaming ASR (WebSocket или gRPC) для диктовки в реальном времени

## TL;DR
Добавить режим “диктовки”: клиент шлёт аудио чанками, получает частичные и финальные результаты. Это отдельный продуктовый слой поверх ASR-движка: сессии, backpressure, partials, timeouts, стабильность соединения.

## Problem / Why
- Для UX голосового ввода (особенно в вебе/десктопе) нужна обратная связь “прямо сейчас”.
- Batch API не даёт интерактивности и не подходит для диктовки команд/форм.

## Outcome
1) Новый streaming endpoint:
   - либо `WS /api/v1/asr/stream` (gateway-friendly),
   - либо `gRPC SpeechToTextStream` (backend-friendly),
   - допускается оба: внешний WS → внутренний gRPC.
2) Partial results (interim) + финальные сегменты.
3) Управление сессией: start → audio chunks → stop/cancel.
4) Политики: лимиты по длительности сессии, bitrate, concurrency.
5) Наблюдаемость по сессиям.

## In Scope
### Протокол/контракт (пример для WebSocket)
- Client → Server:
  - `start`: { sessionId?, languageHint, model, format, sampleRate, channels }
  - `audio`: binary chunk (или base64 в JSON, но лучше binary)
  - `stop`: завершить и финализировать
  - `cancel`: отменить (не сохранять)
- Server → Client:
  - `ack`: подтверждение старта/параметров
  - `partial`: { text, stability?, segmentId? }
  - `final`: { text, segments[] }
  - `error`: { code, message }

### Технические требования
- VAD (voice activity detection) как best effort: чтобы финализировать паузы (можно “простую” логику по тишине).
- Backpressure:
  - если клиент шлёт быстрее, чем обрабатываем → либо буфер, либо “slow down” сигнал.
- Таймауты:
  - idle timeout,
  - max session duration (например 2–5 минут на MVP streaming).

### Интеграция с текущим движком
- Либо прямой streaming-режим whisper (если реализуете),
- Либо pseudo-streaming: агрегируем чанки в короткие окна (например 1–2 сек) и прогоняем инкрементально (это проще, но может быть хуже по качеству).

## Out of Scope
- Диаризация в streaming.
- Word-level timestamps.
- Длинные “meeting transcription” 30–60 минут.

## Dependencies
- Стабильный batch ASR и infra (очереди/GPU).
- Решение по публичному протоколу (WS vs gRPC) и по gateway.

## Risks
- Нестабильность сетевых соединений (особенно мобилки) → нужна устойчивость.
- Стоимость и нагрузка: streaming часто “дороже” batch по compute.
- UX ожидания: “частичные результаты” могут прыгать → нужно правильно маркировать interim/final.

## Exit Criteria
### Must-have
1) Клиент может открыть сессию, отправить аудио чанки, получить partial и final.
2) Лимиты и timeouts работают (и не валят кластер).
3) p95 задержка partial результата в пределах договорённого окна (например <= 1–2 сек при нормальной нагрузке).
4) Метрики по сессиям: active sessions, errors, avg chunk processing time.

### Should-have
- Автоматическая финализация по паузам (простая VAD/timer).
- Простой демо-клиент (CLI или web page) для проверки.

## Suggested Epic breakdown
- EP-301 Contract: WS/gRPC schema + error model.
- EP-302 Session manager: state machine, limits, timeouts, auth.
- EP-303 Streaming pipeline: chunking, buffering, inference strategy.
- EP-304 Observability: session metrics + tracing.
- EP-305 Demo client + load test сценарии.

## Deliverables
- `docs/contracts/asr/streaming.*` (OpenAPI для WS описать можно через markdown/AsyncAPI — по вашей практике)
- ADR: выбор протокола (WS vs gRPC) и стратегия pseudo-streaming vs real streaming.
- Диаграмма sequence: client ↔ gateway ↔ streaming service ↔ inference.

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- Scope anchor: `docs/planning/initiatives/INIT-2026Q2-streaming.md` (этот документ)
