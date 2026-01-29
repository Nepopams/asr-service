# EP-102 — Ingestion & Normalize

## Sources of Truth
- Product goal: `docs/planning/strategy/product-goal.md`
- Scope anchor: `docs/planning/releases/MVP.md`
- Initiative: `docs/planning/initiatives/INIT-2026Q1-asr-mvp.md`
- Contract: `docs/contracts/asr/openapi.yaml` (after EP-101)
- DoR: `docs/_governance/dor.md`

## Epic Goal
Implement the audio ingestion layer: receive uploaded files, validate format/size/duration, normalize to PCM 16kHz mono via FFmpeg, and prepare for queue submission.

## Outcome
1. POST endpoint accepts multipart/form-data uploads
2. Validates: file size (<=10MB), duration (<=60s), format (OGG, MP3, WAV, M4A)
3. Normalizes audio to PCM WAV 16kHz mono
4. Returns proper error responses for invalid input
5. Stores normalized audio for worker processing

## In Scope
- File upload handling (multipart/form-data)
- Format validation (whitelist: OGG/Opus, MP3, WAV, M4A)
- Size validation (<=10MB configurable)
- Duration extraction and validation (<=60s)
- FFmpeg normalization pipeline (-> PCM 16kHz mono)
- Temporary storage of normalized audio
- Error responses per contract (400, 413)

## Out of Scope
- audioUrl parameter (deferred to post-MVP)
- Streaming ingestion
- Audio quality enhancement/denoising
- Queue submission (EP-103)

## Dependencies
- EP-101 (Contract must be finalized)
- EP-105 partially (storage interface, but can use temp files initially)

## Stories

| Story ID | Title | Status | Notes |
|----------|-------|--------|-------|
| ST-201 | Implement File Upload Endpoint | Ready | POST handler, basic validation |
| ST-202 | Implement Audio Validation | Ready | FFprobe for metadata |
| ST-203 | Implement FFmpeg Normalization Pipeline | Ready | OGG/MP3/WAV/M4A -> PCM 16k mono |

## Exit Criteria
1. POST endpoint accepts file uploads and returns transcriptionId
2. Invalid files rejected with proper error codes
3. Audio normalized successfully for all supported formats
4. Unit tests cover happy path and error cases

## Flags
| Flag | Value | Notes |
|------|-------|-------|
| contract_impact | no | Implements existing contract |
| adr_needed | none | FFmpeg is standard choice |
| diagrams_needed | sequence | Optional: ingestion flow diagram |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| FFmpeg edge cases | Medium | Strict format whitelist, test samples |
| Large file memory | Medium | Streaming to disk, size limits |
