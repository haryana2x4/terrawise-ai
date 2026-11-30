# Kshetra — System Architecture

Kshetra is an agricultural decision support platform built for smallholder farmers and agricultural extension officers in **Ahilya Nagar** and **Nashik**, Maharashtra.

## 1. Layered System Architecture

```mermaid
flowchart TD
    subgraph Client["Frontend PWA (React + TypeScript + Recharts + Leaflet + Service Worker)"]
        LoginUI["Login, Install/QR Modal & Public /status"]
        FarmerUI["FarmerHome + PrecisionAnalyticsPanel (FAO-56 / 48h Spray / SoilGrids)"]
        MapUI["FarmMap (Esri Satellite / Street / Topo / WGS84 / KML)"]
        ChatUI["AssistantChat (Krishi Mitra + Voice)"]
        AdminUI["AdminPortal (40-Farmer Cap + Officer Map + 7/12 Verify + PDF/CSV)"]
    end

    subgraph API["Flask API Layer (backend/app/api/v1)"]
        AuthRoutes["/api/v1/auth/* (JWT + Refresh Rotation)"]
        ParcelRoutes["/api/v1/parcels/* (Ownership Checked)"]
        AdviceRoutes["/api/v1/advice, /climate, /soil, /water, /markets"]
        BotRoutes["/api/v1/assistant/* (Rate Limited)"]
        AdminRoutes["/api/v1/admin/* & /reports/*"]
    end

    subgraph Services["Domain Services (backend/app/services)"]
        GeoSvc["GeoValidationService (RFC 7946 + WGS84 vs UTM 43N)"]
        AdviceSvc["AdviceAndRiskService (0-100 Suitability + VPD/GDD/RSHI + IPM)"]
        BotSvc["AssistantService (Prompt Guard + Provider Adapter)"]
        CardSvc["CredentialCardService (A6 / A4 Devanagari PDF)"]
    end

    subgraph Repos["Transactional Repositories (backend/app/repositories)"]
        FarmerRepo["FarmerRepository (BEGIN IMMEDIATE 40-Farmer Cap)"]
        ParcelRepo["ParcelRepository (BEGIN IMMEDIATE <=2% Overlap)"]
        TeleRepo["TelemetryRepository & CommunityRepository"]
    end

    subgraph Integrations["External Integrations (backend/app/integrations)"]
        OpenMeteo["Open-Meteo IFS/GFS"]
        SoilGrids["ISRIC SoilGrids v2.0"]
        Agmarknet["Agmarknet (data.gov.in)"]
        LLMs["Gemini / OpenAI / Local Grounded Engine"]
    end

    Client --> API
    API --> Services
    Services --> Repos
    Services --> Integrations
```

## 2. Database Schema

```mermaid
erDiagram
    FARMER ||--o{ PARCEL : owns
    FARMER ||--o{ REFRESH_TOKEN : holds
    FARMER ||--o{ ASSISTANT_MESSAGE : converses
    FARMER ||--o{ FIELD_OBSERVATION : logs
    PARCEL ||--o{ CROP_HISTORY : rotates

    FARMER {
        int id PK
        string farmer_id UK
        string name
        string role
        string password_hash
        boolean must_change_password
        string district
        string taluka
        string village
        string mobile_encrypted
        datetime consent_accepted_at
        datetime locked_until
    }

    PARCEL {
        int id PK
        string farmer_id FK
        string name
        string survey_number_encrypted
        text geojson
        float area_acres
        float area_gunthas
        float centroid_lat
        float centroid_lon
        string soil_type
        string irrigation_source
        boolean land_verified
    }

    ASSISTANT_MESSAGE {
        int id PK
        string farmer_id FK
        string role
        text content
        string language
        string provider
        int tokens_used
        int feedback_rating
        datetime created_at
    }

    WEATHER_SNAPSHOT {
        int id PK
        string lat_grid
        string lon_grid
        string source_name
        text payload_json
        datetime fetched_at
    }
```

## 3. Core Invariants

1. **No Synthetic Fallback Telemetry:** Missing telemetry values are wrapped via `safe_value()` so `None` renders as `"No data"` (`"माहिती नाही"` / `"कोई जानकारी नहीं"`) rather than `0`, and each metric carries source attribution and a UTC timestamp.
2. **Atomic 40-Farmer Cap:** `FarmerRepository.create_farmer_atomic()` acquires a write lock (`BEGIN IMMEDIATE` on SQLite / `SELECT ... FOR UPDATE` on PostgreSQL) before counting active accounts and inserting a new farmer.
3. **Dual-CRS Geodesic Polygon Validation:** `GeoValidationService` validates RFC 7946 winding order, minimum 0.5m vertex spacing, district containment inside Ahilya Nagar or Nashik, and cross-checks WGS84 ellipsoid geodesic area against UTM Zone 43N (`EPSG:32643`) projected area (`< 0.5%` divergence).
