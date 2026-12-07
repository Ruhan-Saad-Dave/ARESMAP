<div align="center">

# ARES — Astronaut Route & Exploration System

**Interactive Mars EVA Tactical Map, Any-Angle AI Route Planner, 3D Mars Globe & 360° Surface Explorer**

Built by team **Null Pointers in Space** for the **NASA International Space Apps Challenge 2026** (*Interplanetary Survival Guide: Martian Map*)

[![ARES CI](https://github.com/Ruhan-Saad-Dave/ARESMAP/actions/workflows/ci.yml/badge.svg)](https://github.com/Ruhan-Saad-Dave/ARESMAP/actions/workflows/ci.yml)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Three.js](https://img.shields.io/badge/Three.js-3D%20Globe%20%26%20Terrain-000000?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-2dsphere-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[**Live Demo**](https://ares-map.onrender.com/) · [**Walkthrough Video**](docs/media/ares_demo.mp4) · [**Architecture**](#system-architecture) · [**Benchmarks & Accuracy**](#performance--ground-truth-accuracy) · [**Scientific Citations**](docs/11_SCIENTIFIC_REFERENCES_AND_CITATIONS.md) · [**Quick Start**](#quick-start)

</div>

---

## Overview

Human exploration on Mars doesn't suffer from a lack of data — it suffers from fragmented, siloed mission archives. **ARES** unifies **10 NASA, USGS, and planetary science data sources & models** (NASA Mars Trek WMTS, USGS Astrogeology WMS, MOLA topography, THEMIS thermal mosaics, Curiosity & Perseverance rover archives, MEDA weather telemetry, MSL RAD radiation baselines, NASA DONKI space-weather feeds, and Mars24 ephemeris) into a single astronaut-ready tactical navigation and mission-planning system.

---

## Live Demo & Media

- **Live Web App:** https://ares-map.onrender.com/
- **Walkthrough Video:** [Watch Demo Video (MP4)](docs/media/ares_demo.mp4)
- **NASA Space Apps 2026 Project:** https://www.spaceappschallenge.org/2026/find-a-team/null-pointers-in-space/?tab=project

> [!NOTE]
> The live demo runs on **Render's free tier** (single worker, 512 MB RAM). Due to free-tier CPU/RAM limits and cold starts, heavy 3D chunk streaming and complex route requests run slower than local execution. For full sub-25 ms performance and fidelity, run ARES locally via Docker or Python (see [Quick Start](#quick-start)).

### Screenshots

| 3D Mars Globe | 2D Tactical Map & EVA Route | 360° Mars Street View |
| :---: | :---: | :---: |
| ![3D Mars Globe](docs/media/screenshots/01_3d_globe.png) | ![2D Tactical Map & EVA Route](docs/media/screenshots/02_2d_eva_route.png) | ![360° Mars Street View](docs/media/screenshots/03_3d_street_view.png) |

---

## System Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Interfaces"]
        WEB["Web Tablet UI (Leaflet 2D / Three.js 3D & 360°)"]
        FLT["Flutter Tablet App (ares_tablet)"]
    end

    subgraph Gateway["Backend API (FastAPI + Uvicorn)"]
        API["REST Gateway (/api/v1/*)"]
        CACHE["In-Memory Spatial LRU Cache (16.7x-175x speedup)"]
        EDAC["Space-Link EDAC (Hamming 7,4 + CRC-32)"]
    end

    subgraph Services["Scientific & Planning Engines"]
        ROUTE["EVA Routing (A* & Any-Angle Theta* + Supercover LOS)"]
        PHYS["Mars24 Timekeeping & MSL RAD Radiation Shielding"]
        ML["Diurnal Climate Predictor (10 RandomForest Models)"]
    end

    subgraph Data["Data Sources & Storage"]
        MONGO["MongoDB Atlas (2dsphere Features & MEDA Telemetry)"]
        NASA["NASA Mars Trek WMTS / USGS WMS / CCMC DONKI SEP"]
    end

    WEB --> API
    FLT --> API
    API --> CACHE
    API --> EDAC
    API --> ROUTE
    API --> PHYS
    API --> ML
    CACHE --> MONGO
    CACHE --> NASA
    PHYS --> NASA
```

---

## Performance & Ground-Truth Accuracy

Benchmarked locally on an **HP ZBook 15 G5** (Intel i7-8850H, 16 GB RAM, NVIDIA Quadro P2000) and evaluated against NASA reference standards ([full report](docs/10_BENCHMARK_AND_DEVICE_SPECS.md)):

| Metric / Evaluation | Observed Result | Benchmark / Reference |
|---|---|---|
| **Mars Timekeeping (J2000 MSD)** | **`0.000000 sols`** error | NASA Mars24 (`44796.0`) / Allison & McEwen (2000) |
| **Surface Radiation (Gale Crater)** | **`0.67 mSv/day`** (`0.00%` error) | Curiosity MSL RAD quiet-Sun baseline + live DONKI SEP |
| **Diurnal Climate ML Predictor** | **`7.39 °C`** Air Temp MAE (`6.75 ms`) | 63 Perseverance MEDA Sol 100 15-min telemetry buckets |
| **EVA Route Planning (`A*` / `Theta*`)** | **`12.92 ms`** (`32×32` A\*) · **`43.56 ms`** (`64×64` Theta\*) | **`6.8%` less elevation gain** via Theta\* on Gale corridor |
| **Terrain & Texture Caching** | **`22.62 ms`** grid (`16.7×`) · **`7.72 ms`** texture (`175×`) | `221 MB` backend RAM (`uvicorn`) |
| **Automated Test Coverage** | **`150` backend + `32` Flutter tests** | Unit, API, 3D chunk seams, & 120-case stress/security suite |

---

## Key Features

- **2D Tactical Mars Map (Leaflet · `IAU:49900`):**
  - Multi-spectral layer switching across **Mars Trek Viking Red**, **MOLA Elevation Heatmap**, **USGS MOLA + THEMIS Blend**, **USGS THEMIS Day IR**, plus high-res **Gale CTX (5.5 m)**, **Gale 1 m DEM**, **Jezero HiRISE (25 cm)**, and **Jezero DEM Mosaic**.
  - **Quick Jump & Custom Bookmarks:** Instant navigation to Mount Sharp, Gale Crater, Jezero Crater, Ares Vallis, Gusev Crater, Meridiani Planum, and Valles Marineris, plus MongoDB `2dsphere` vector layers (minerals, rover waypoints, THEMIS stamps).
- **Fail-Closed EVA Route Planning (`A*` & Any-Angle `Theta*`):**
  - Terrain-aware pathfinding with configurable distance budget, max slope (`°`), suit O₂ (`%`), reserve (`%`), and atmospheric conditions.
  - Conservative grid supercover line-of-sight checks (`NOT_VERIFIED` / `UNKNOWN_HOLD` fail-closed safety gating) and color-coded slope hazard legends (`< 15°` Safe, `15°–24.9°` Caution, `≥ 25°` Steep Hazard).
- **3D Mars Globe & 360° Street View (Three.js):**
  - **3D Mars Globe:** Interactive planetary sphere with synced MongoDB markers, dynamic regional texture LOD on zoom, and 2-click EVA route planning directly on the globe.
  - **5×5 Chunk-Streamed 3D Street View:** Zero-seam terrain streaming with photo-relief micro-depth, `Drone` / `Astronaut` / `Rover` / `Overview` cameras, `WASD`/Arrow controls, **Dust Fog**, rocket landing-site beacon, and mission-matched Curiosity/Perseverance photo lightbox galleries.
- **Live Planetary Telemetry, Space Weather & EDAC HUD:**
  - Real-time **Mars Clock** (`MY`, `Ls`, `MSD`, `MTC`, `LMST`, `LTST`, `OWLT`), **PLSS Life Support** monitor, **Orbital Relay** pass countdown, **Hamming(7,4)** single-bit error correction + **CRC-32** verification, and elevation-aware **MEDA** weather & **MSL RAD / NASA DONKI** radiation alerts.
  - Interactive **11-step `? Guide`** spotlight walkthrough for first-time users.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend & APIs** | Python 3.12, FastAPI, Uvicorn, Pydantic, HTTPX, Nginx |
| **Algorithms & ML** | A\*, Theta\* (Supercover LOS), NumPy, SciPy, scikit-learn (RandomForest), skops, Rasterio, Pillow, Hamming(7,4) EDAC |
| **Frontend (Web & Tablet)** | Vanilla JS (ES Modules), Three.js, Leaflet (`IAU:49900`), CSS3 Glassmorphic UI, Flutter (`ares_tablet/`) |
| **Data & Infrastructure** | MongoDB Atlas (`2dsphere` + Time-Series), NASA Mars Trek WMTS, USGS WMS, NASA DONKI, Docker Compose, GitHub Actions CI |

---

## Quick Start

### Option 1: Docker (Recommended)

```bash
cp .env.example .env          # Add your MongoDB Atlas / local MONGO_URI
docker compose up --build     # Starts FastAPI backend + Nginx gateway on port 8000
```
Open **http://127.0.0.1:8000/** in your browser.

### Option 2: Local Python Setup

```bash
python -m venv backend/.venv
# Windows PowerShell:
backend\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source backend/.venv/bin/activate

pip install -r requirements.txt
cp .env.example .env

cd backend
uvicorn app.main:app --host 127.0.0.1 --port 8000
```
Open **http://127.0.0.1:8000/** in your browser.

### Database Seeding (New Environments)

See **[docs/08_DATABASE_SETUP_AND_SEEDING.md](docs/08_DATABASE_SETUP_AND_SEEDING.md)** for full MongoDB Atlas / local Docker MongoDB setup:

```bash
python backend/push_to_mongo.py --dry-run
python backend/push_to_mongo.py --datasets all
```

---

## Running Tests

Run from the **`backend/`** directory:

```bash
cd backend
# Full 150-test suite (requires .env MongoDB connection & climate model artifact):
pytest tests -v

# Offline CI subset (no database or model files required — 20 tests):
pytest tests/test_astar.py tests/test_safety.py tests/test_mars_time.py tests/test_api.py -k "not climate" -v

# 120-case API stress, boundary, negative & security suite:
pytest tests/test_stress_100plus.py -v
```

---

## Project Structure

```text
ARES/
├── .github/workflows/      # GitHub Actions CI pipeline (ci.yml)
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routers (routes, map_data, maps, climate)
│   │   ├── schemas/        # Pydantic request/response models
│   │   ├── services/       # A*, Theta*, safety, Mars24 time, radiation, EDAC, climate
│   │   ├── db.py           # MongoDB client helper
│   │   └── main.py         # FastAPI app & static frontend mount
│   ├── tests/              # 150 automated tests (A*, safety, Mars time, 3D seams, stress)
│   ├── push_to_mongo.py    # Idempotent MongoDB seeding & 2dsphere index setup
│   └── push_to_supabase.py # Optional Supabase Storage & Postgres uploader
├── frontend/               # 2D Leaflet map, 3D Mars Globe, 360° Street View & 5×5 chunks
├── ares_tablet/            # Cross-platform Flutter tablet client + 32 widget/unit tests
├── data/                   # High-res local Mount Sharp & Jezero terrain metadata/tiles
├── nginx/                  # Reverse proxy gateway configuration
├── docs/                   # 11 technical specs, benchmarks, citations & demo media
├── Dockerfile
├── docker-compose.yml
├── render.yaml
├── LICENSE
└── .env.example
```

---

## Documentation & Scientific Citations

Full engineering blueprints and academic references live in **[docs/README.md](docs/README.md)**:

- [01 — System Architecture & Use Cases](docs/01_SYSTEM_ARCHITECTURE_AND_USE_CASES.md)
- [02 — Data Extraction, Processing & Contracts](docs/02_DATA_EXTRACTION_PROCESSING_AND_CONTRACTS.md)
- [03 — Backend FastAPI Specification](docs/03_BACKEND_API_SPECIFICATION.md)
- [04 — MongoDB Database Layout](docs/04_MONGODB_DATABASE_LAYOUT.md)
- [05 — Live MongoDB Data Reference](docs/05_LIVE_MONGODB_DATA_REFERENCE.md)
- [06 — Handoff & API Gateway Guide](docs/06_HANDOFF_AND_API_GATEWAY_GUIDE.md)
- [07 — 3D Terrain, Street View & 5×5 Chunks](docs/07_3D_TERRAIN_STREETVIEW_AND_CHUNKS.md)
- [08 — Database Setup & Seeding Guide](docs/08_DATABASE_SETUP_AND_SEEDING.md)
- [09 — Local Hosting & Cloudflare Tunnel Guide](docs/09_LOCAL_HOSTING_AND_CLOUDFLARE_TUNNEL.md)
- [10 — Local Server Performance, Device Specs & Accuracy](docs/10_BENCHMARK_AND_DEVICE_SPECS.md)
- [11 — Scientific Basis, Mathematical Formulas & Citations](docs/11_SCIENTIFIC_REFERENCES_AND_CITATIONS.md)
- [API Gateway Reference](docs/API_GATEWAY.md)

---

## License

Released under the **[MIT License](LICENSE)**. Planetary imagery, topography, telemetry, and space-weather data are credited to NASA, JPL-Caltech, USGS Astrogeology, and the original peer-reviewed authors listed in [11_SCIENTIFIC_REFERENCES_AND_CITATIONS.md](docs/11_SCIENTIFIC_REFERENCES_AND_CITATIONS.md).
