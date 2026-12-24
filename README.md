# Kshetra (क्षेत्र)

Agricultural decision support platform built by **Team Infinity** for smallholder farmers and agricultural extension officers in **Ahilya Nagar** and **Nashik**, Maharashtra.

> **NASA Space Apps Challenge 2026 (Team Infinity — Galactic Problem Solver):** Provisional Rank **#8** out of **73 scored teams** (83 total) — `73 / 100` (`20 / 20` Validity, `19 / 20` Creativity) · Official **Galactic Problem Solver** Certificate (Nov 14–15, 2026).

## Key Features

- **Satellite GIS & 7/12 Parcel Mapping:** Interactive Leaflet map (`Esri World Imagery`, `OSM`, `OpenTopoMap`) with draggable vertices, 29-taluka quick jump, GeoJSON export, up to 4 parcels per farmer, RFC 7946 winding validation, dual-CRS area cross-checking (`WGS84` vs `UTM Zone 43N / EPSG:32643`, `< 0.5%` divergence), `<= 2%` cross-parcel overlap guard, and transactional 40-farmer cap.
- **Agronomy Telemetry & Water Budgets:** Fetches weather from Open-Meteo, soil properties from ISRIC SoilGrids v2.0, and market prices from Agmarknet (`data.gov.in`) behind an SSRF allowlist, retry/circuit-breaker layer, and database snapshot cache. Computes FAO-56 parcel water budgets, 48-hour spray safety windows, dew point, VPD, GDD, RSHI, and 5-factor crop suitability scores with Recharts visualizations and IPM/KVK guidance.
- **Krishi Mitra Assistant (Marathi / Hindi / English):** Grounds responses in each farmer's parcel geometry, soil type, irrigation source, weather, and crop suitability via Gemini, OpenAI, or a local deterministic agronomic fallback, with Web Speech voice output and `/api/v1/assistant/translate`.
- **Credential Cards & DPDP Compliance:** Printable A6 single and A4 batch PDF credential cards with Devanagari typography (`NotoSansDevanagari`), field-level PII encryption, first-login consent, JSON data export, and account deletion.
- **PWA, Windows Launcher & Android Build Kit:** Offline-capable React PWA, compiled Windows launcher (`packaging/windows/`, `release/Kshetra-Desktop.exe`), and Capacitor/TWA Android setup (`mobile/`).

## Running Locally

### Option 1: Single-command launcher

```bash
python start.py
```

`start.py` generates a local `.env` if absent, verifies Python and Node dependencies, and starts both backend and frontend servers.

### Option 2: Run backend and frontend separately

```bash
# Backend
cd backend
python -m pip install -r requirements.txt
export FLASK_APP=wsgi.py          # Windows PowerShell: $env:FLASK_APP = "wsgi.py"
python -m flask doctor
python -m flask create-admin --admin-id ADMIN --name "Kshetra Agricultural Officer"
python wsgi.py

# Frontend (second terminal)
cd frontend
npm install
npm run dev
```

## Testing

```bash
python -m pytest -v
python scripts/check_no_demo.py
```

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — System layers, database schema, and core invariants
- [DEPLOY.md](DEPLOY.md) — Environment setup, Docker Compose, Caddy/Nginx, and backups
- [SECURITY.md](SECURITY.md) — Authentication, authorization, encryption, SSRF/XXE, and DPDP controls
- [docs/openapi.json](docs/openapi.json) — OpenAPI specification
- [mobile/BUILD_APK.md](mobile/BUILD_APK.md) — Android APK packaging steps

## Competition Score Breakdown (Team Infinity — NASA Space Apps 2026)

| Criterion | Score |
| :--- | :---: |
| Impact | `13 / 20` |
| Creativity | `19 / 20` |
| Validity | `20 / 20` |
| Relevance | `9 / 20` |
| Presentation | `12 / 20` |
| **Total (Rank #8 / 73)** | **`73 / 100`** |


### Team Infinity at NASA Space Apps Challenge 2026, Nagpur

![Team Infinity at NASA Space Apps Challenge 2026, Nagpur](./docs/nasa_space_apps_2026_team_infinity.jpg)

### Official Certificate — Galactic Problem Solver

![NASA Space Apps Challenge 2026 — Galactic Problem Solver Certificate (Aryan Ramdinesh Kurmi)](./docs/nasa_galactic_problem_solver_2026.jpg)

*Presented to **Aryan Ramdinesh Kurmi** by the 2026 NASA Space Apps Challenge (signed by Marc Kuchner, Program Scientist, NASA Space Apps Challenge · November 14–15, 2026).*

## License

MIT — see [LICENSE](LICENSE).
