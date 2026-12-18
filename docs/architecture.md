# System Architecture & Workflow

## 1. High-Level Architecture

Rail Companion is designed as a **locally hosted desktop application** built in two clean phases so the Flutter UI can be developed and enjoyed immediately, then connected to a Python + MySQL backend with minimal friction.

```mermaid
flowchart LR
    subgraph Desktop["Windows PC (Localhost)"]
        UI["Flutter Desktop UI\n(Screens & Widgets)"]
        Repo["RailRepository Interface"]
        Mock["Phase 1: LocalJsonRepository\n(assets/data/*.json)"]
        ApiClient["Phase 2: HttpApiRepository\n(http://localhost:8000)"]
        FastAPI["Python FastAPI Backend"]
        MySQL[("MySQL 8 Database")]
        Media["Local Image Storage"]

        UI --> Repo
        Repo -. "Phase 1" .-> Mock
        Repo -. "Phase 2" .-> ApiClient
        ApiClient --> FastAPI
        FastAPI --> MySQL
        FastAPI --> Media
    end
```

## 2. Why the Repository Pattern Matters
- UI screens **never** read JSON files or call `http.get(...)` directly.
- Screens only depend on an abstract `RailRepository` interface returning typed Dart models (`RailwayLine`, `TrainTurn`, `RollingStock`, `CarriageClass`, `GalleryPhoto`).
- **Phase 1:** `LocalJsonRepository` loads bundled JSON files from `frontend/assets/data/`.
- **Phase 2:** `HttpApiRepository` calls the local Python FastAPI server using the exact same JSON schema defined in [api_spec.md](api_spec.md).

## 3. Repository Layout

```text
Rail_companion/
├── docs/
│   ├── requirements.md        # Software Requirements Specification (SRS)
│   ├── architecture.md        # System architecture & development workflow
│   ├── database_schema.md     # MySQL ER diagram & DDL
│   ├── api_spec.md            # Planned FastAPI REST endpoints & payloads
│   └── ui_guide.md            # Desktop screen map & visual design guide
├── frontend/                  # Flutter Desktop App
│   ├── assets/
│   │   ├── data/              # Curated Phase 1 JSON dataset
│   │   └── images/            # Local gallery & placeholder assets
│   └── lib/
│       ├── models/            # Dart data classes (1:1 with MySQL/API)
│       ├── repositories/      # RailRepository + LocalJsonRepository (+ future API)
│       ├── screens/           # Home, Turns, Rolling Stock, Carriages, Gallery
│       ├── widgets/           # Reusable cards, formation strip, lightbox
│       └── theme/             # Heritage SLR colors & typography
├── backend/                   # Phase 2: Python FastAPI server
└── database/                  # Phase 2: MySQL SQL schema & seed scripts
```

## 4. Git Workflow
- Keep `main` clean and working at every commit.
- Use small, clear commits (e.g., `docs: add SRS and schema`, `feat(frontend): add train turns screen`).
- Keep secrets (`.env`, MySQL passwords) out of Git via `.gitignore`.
