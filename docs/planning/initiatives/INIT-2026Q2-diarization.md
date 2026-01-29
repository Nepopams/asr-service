# INIT-2026Q2-diarization — Диаризация + таймкоды (segments/words)

## TL;DR
Добавить “кто сказал” и “когда сказал”: diarization (speaker turns) + timestamps. Это резко повышает ценность для “заметок”, “голосовых сообщений”, “созвонов”, но требует аккуратной архитектуры и честных ограничений.

## Problem / Why
- Без диаризации длинные записи теряют структуру, особенно при нескольких спикерах.
- Таймкоды нужны для UX: подсветка, кликабельные сегменты, синхронизация с аудио.

## Outcome
1) Поддержка diarization (speaker turns) для batch режима (первым делом).
2) Поддержка timestamps:
   - segment timestamps (start/end),
   - (опционально) word timestamps.
3) Расширение `GET /transcriptions/{id}`: возвращать `segments[]` со спикером.
4) Документированные ограничения качества (шум, перекрывающиеся голоса, музыка).

## In Scope
### Данные и контракт
- Новый параметр запроса:
  - `diarization=true|false`
  - `timestamps=segments|words|none`
- Расширение ответа:
  - `segments[]`: { startMs, endMs, speaker, text, confidence? }
  - при `words`: `words[]`: { startMs, endMs, word, speaker? } (speaker на словах — сложнее; MVP можно без speaker на words)

### Архитектура пайплайна (batch)
1) Normalize audio (как в MVP).
2) VAD (разбиение на участки речи) — улучшает diarization.
3) Diarization model:
   - выдаёт speaker turns (S1, S2, …).
4) ASR inference:
   - либо сначала ASR → потом align к diarization,
   - либо diarization→chunk→ASR по кускам (обычно проще маппить).
5) Alignment:
   - сегменты текста связываются со speaker turns.
6) Persist.

### Качество (MVP правила)
- Не обещаем “идентификацию личности”, только “Speaker 1/2/3”.
- Перекрывающиеся голоса: best effort, возможны ошибки.
- Минимальная длительность для diarization (например > 20 сек), иначе не включаем.

## Out of Scope
- Streaming diarization.
- Speaker identification (“это Вася/Петя”).
- Сильная шумоподавляющая DSP обработка.
- Суперточные word-level speaker labels (можно позже).

## Dependencies
- Стабильный batch pipeline и хранение сегментов.
- Модель/библиотека diarization (выбор надо зафиксировать, учесть лицензии и GPU/CPU требования).
- Нужна стратегия тестовых датасетов/аудио примеров (хотя бы внутренний набор).

## Risks
- Лицензии/веса моделей diarization (нужно проверить совместимость с вашим деплоем).
- Ресурсная нагрузка возрастёт (diarization может быть тяжёлым).
- Пользовательские ожидания “магически идеально” → важно описать ограничения.

## Exit Criteria
### Must-have
1) При `diarization=true` сервис возвращает segments со speaker labels (S1..Sn).
2) `timestamps=segments` возвращает start/end на сегментах.
3) Есть тестовые кейсы минимум на 2 спикера (хотя бы 5–10 файлов) и измеримые результаты (пусть даже qualitative).
4) В наблюдаемости видно влияние diarization на время обработки.

### Should-have
- Word timestamps (если реально вытягивается без сильного риска).
- Простая оценка качества (например DER приблизительно) — optional.

## Suggested Epic breakdown
- EP-401 Contract changes: diarization/timestamps flags + response schema.
- EP-402 Diarization engine: выбор/интеграция модели + VAD.
- EP-403 Alignment: связывание turns ↔ текст.
- EP-404 Performance: оптимизация, batching, GPU/CPU профили.
- EP-405 Tests & dataset: набор аудио, regression тесты.
- EP-406 Observability: метрики времени diarization/alignment.

## Deliverables
- `docs/contracts/asr/diarization.md` (или OpenAPI extensions)
- ADR: выбор diarization модели/подхода (chunk-first vs align-after).
- Диаграмма: pipeline (activity diagram) и C4 component diagram для worker.

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Roadmap: `docs/planning/strategy/roadmap.md`
- Scope anchor: `docs/planning/initiatives/INIT-2026Q2-diarization.md` (этот документ)
