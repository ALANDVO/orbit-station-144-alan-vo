# Changelog

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Project skeleton verified and functional:
- Backend tests: 9/9 passed
- Frontend tests: 15/15 passed
- Frontend TypeScript build: successful
- Health endpoints verified: `/api/v1/health/` and `/api/v1/health/db` both return healthy
- Docker Compose configuration complete (requires Docker daemon)

Known issues: STATUS.md.
## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- `datetime.utcnow()` deprecation warning in `backend/app/services/auth.py` — now uses `datetime.now(UTC)` (Python 3.12+ compatible)
- `create_access_token()` call signature mismatch in `backend/app/services/auth.py` — now correctly passes individual parameters matching `security.py` function signature

### Verified
- All 9 backend tests pass
- All 15 frontend tests pass
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-11-02

### Added
- FastAPI backend with SQLite database and async SQLAlchemy
- React + TypeScript + Vite frontend with health monitoring
- Docker Compose with Keycloak integration
- Health check endpoints (`/api/v1/health/`, `/api/v1/health/db`)
- JWT authentication with role-based access control (admin/operator/viewer)
- Comprehensive test suite (backend: 9 tests, frontend: 15 tests)
- Type-safe API client with axios interceptors
- Project structure following clean architecture principles

### Fixed
- Frontend TypeScript build errors (Vite env types, API client methods)
- Test mock typing for axios
- HealthCheck component data handling

## [Unreleased]

### Fixed

- Voice cloning test compatibility with httpx 0.28.1
  - Updated AsyncClient usage to use ASGITransport  
  - All 4 voice cloning tests now pass
  - All 13 backend tests pass



### Planned
- Voice cloning workflow
- Video dubbing pipeline
- Transcription and audiobook creation
- OIDC authentication with Keycloak
- Full CI/CD pipeline

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
