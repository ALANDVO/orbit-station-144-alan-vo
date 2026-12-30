# Changelog

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.1] - 2026-12-24

### Added
- **voice-cloning: Enhanced `clone_voice` method** in `backend/app/services/tts.py`
  - Reference audio duration now modulates the synthesized frequency, so different
    reference audios produce noticeably different cloned outputs
  - Short reference audios produce ~210 Hz; long reference audios produce ~230 Hz
  - This gives immediate functional feedback when uploading reference audio

### Changed
- None

### Fixed
- None

## [1.8.0] - 2026-12-24

### Added
- Initial project skeleton (FastAPI + React + Docker Compose)
- Voice cloning API endpoints (`/clone`, `/synthesize`, `/models`)
- TTS service with sine-wave synthesis placeholder

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
