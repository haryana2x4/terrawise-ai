# Security Architecture & DPDP Compliance

## 1. Authentication & Sessions

- **Password Hashing:** Argon2id (`argon2-cffi`, `memory_cost=32768`, `time_cost=2`) with fallback to PBKDF2-HMAC-SHA256 (`600,000` iterations, 16-byte random salt).
- **Brute-Force Protection:** Accounts lock for 15 minutes (`HTTP 423 ACCOUNT_LOCKED`) after 5 consecutive failed logins; IP-based sliding-window rate limiting blocks credential stuffing (`HTTP 429`).
- **JWT & Refresh Rotation:** Short-lived HS256 access tokens (30 minutes) paired with SHA-256 hashed refresh tokens grouped by `family_id`. Presenting a previously rotated token revokes the entire family (`HTTP 401 REFRESH_TOKEN_REUSE`).

## 2. Object-Level Authorization

- Parcel, crop history, field observation, assistant conversation, and credential card endpoints call `check_object_ownership(owner_farmer_id)` and return `HTTP 403 FORBIDDEN_OWNERSHIP` on cross-account access attempts.

## 3. Encryption at Rest & Secret Handling

- Sensitive PII columns (`Farmer.mobile_encrypted` and `Parcel.survey_number_encrypted`) are encrypted at rest with Encrypt-then-MAC (`SHA-256 CTR` + `HMAC-SHA256`) derived from `SECRET_KEY`.
- External API keys (`GEMINI_API_KEY`, `OPENAI_API_KEY`, `AGMARKNET_API_KEY`) remain strictly server-side.

## 4. SSRF & XXE Controls

- `validate_outbound_url()` restricts outbound backend requests to an explicit host allowlist (`api.open-meteo.com`, `power.larc.nasa.gov`, `rest.isric.org`, `api.data.gov.in`, `generativelanguage.googleapis.com`, `api.openai.com`), returning `HTTP 403 SSRF_BLOCKED` otherwise.
- KML and GeoJSON boundary uploads are capped at 2 MB and reject XML `<!DOCTYPE` and `<!ENTITY` declarations (`HTTP 400 XXE_BLOCKED`).

## 5. India DPDP Act 2023 Controls

- **Consent:** First-login privacy notice in Marathi, Hindi, and English (`POST /api/v1/auth/consent`, stored in `Farmer.consent_accepted_at`).
- **Data Export:** Complete JSON archive via `GET /api/v1/farmers/me/export`.
- **Account Erasure:** Self-service deletion via `DELETE /api/v1/farmers/me` with an entry recorded in `AuditLog`.
