# EP-104 — Whisper Inference

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Tech stack: `docs/planning/strategy/tech-stack.md`
- DoR: `docs/_governance/dor.md`

## Epic Goal
Integrate Whisper large-v3 model for transcription: load model, process audio, extract text, handle language hints, and manage GPU/CPU execution.

## Outcome
1. Whisper large-v3 model loaded and ready
2. Transcription worker processes normalized audio
3. Language hint respected (ru/en/auto)
4. Results include: text, duration, detected language
5. GPU execution with CPU fallback

## In Scope
- Whisper large-v3 model integration (openai-whisper or faster-whisper)
- Model loading and caching
- Transcription execution
- Language hint parameter handling
- GPU inference (nvidia-docker)
- CPU fallback when GPU unavailable
- Timeout handling for inference
- Result extraction (text, lang, duration)

## Out of Scope
- Word-level timestamps (non-goal per initiative)
- Diarization (INIT-2026Q2-diarization)
- Custom vocabulary/prompting
- Model fine-tuning
- segments field population (MVP: timestamps=none only)

## Dependencies
- EP-103 (Job orchestration dispatches to inference)
- EP-102 (Normalized audio available)
- Infra: GPU availability (INIT-2026Q1-infra)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-401 | Integrate Whisper Model Loading | Ready | Model init, caching |
| ST-402 | Implement Transcription Worker | **Needs inputs** | Decision: whisper vs faster-whisper |

## Exit Criteria
1. Model loads successfully (GPU or CPU)
2. Audio transcribed with text output
3. Language detection works for ru/en
4. Inference completes within timeout
5. Integration tests pass with sample audio

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | Implements existing contract |
| adr_needed | lite | ADR for whisper vs faster-whisper choice |
| diagrams_needed | none | Internal implementation |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| GPU memory (10GB VRAM) | High | Document requirements, test on target hardware |
| Inference timeout | Medium | Configurable timeout, job failure handling |
| Model download size (~3GB) | Low | Pre-download in Docker image |

## Open Questions (блокирует ST-402)
1. **Decision needed:** openai-whisper vs faster-whisper?
   - faster-whisper is 4x faster but different API
   - Recommendation: faster-whisper for latency goals
   - Owner: Architect
