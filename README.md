# Rail Companion — Sri Lanka Railways Desktop App

A locally hosted desktop reference and railfan showcase for **Sri Lanka Railways (SLR)** — featuring train routes & turns, rolling stock profiles, carriage & passenger class guides, and a filterable photo gallery.

## Tech Stack
| Layer | Technology | Phase |
| :--- | :--- | :--- |
| **Frontend** | Flutter (Windows Desktop primary, cross-platform ready) | Phase 1 (MVP) |
| **Backend** | Python (FastAPI) | Phase 2 |
| **Database** | MySQL 8 | Phase 2 |

## Repository Structure
```text
Rail_companion/
├── docs/          # SRS, architecture, MySQL schema, API spec, UI guide
├── frontend/      # Flutter desktop application
├── backend/       # Python FastAPI REST API (Phase 2)
└── database/      # MySQL schema & seed scripts (Phase 2)
```

## Documentation
- [Software Requirements Specification (SRS)](docs/requirements.md)
- [System Architecture & Workflow](docs/architecture.md)
- [Database Schema & Data Model (MySQL)](docs/database_schema.md)
- [Backend API Specification (Draft)](docs/api_spec.md)
- [UI Screen Map & Visual Guide](docs/ui_guide.md)

## Roadmap
- [x] Project setup & core documentation
- [ ] Phase 1: Flutter Desktop MVP (Train Turns, Rolling Stock, Carriages & Classes, Photo Gallery) with local JSON data
- [ ] Phase 2: Python FastAPI backend + MySQL database + in-app photo upload & CRUD management
- [ ] Phase 3: Line elevation schematics, personal spotting log, and theme polish
