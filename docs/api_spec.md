# Backend API Specification (Draft — Phase 2)

Planned local REST API built with **Python (FastAPI)** at `http://localhost:8000/api/v1`.  
Phase 1 local JSON files in `frontend/assets/data/` follow these exact object shapes so switching to the live API requires zero model rewrites.

## 1. Endpoints Overview

| Method | Endpoint | Description | Phase |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Check backend + MySQL connection status | Phase 2 |
| `GET` | `/api/v1/lines` | List all Sri Lanka Railways lines | Phase 2 |
| `GET` | `/api/v1/turns` | List train turns (filter by `line_id`, `train_type`, `q`) | Phase 2 |
| `GET` | `/api/v1/turns/{id}` | Get full turn details including formation strip | Phase 2 |
| `POST` | `/api/v1/turns` | Create a new train turn | Phase 2 |
| `GET` | `/api/v1/rolling-stock` | List locomotives & DMUs (filter by `category`, `q`) | Phase 2 |
| `GET` | `/api/v1/rolling-stock/{id}` | Get rolling stock detail + linked turns/photos | Phase 2 |
| `GET` | `/api/v1/carriages` | List all passenger carriage classes & special cars | Phase 2 |
| `GET` | `/api/v1/gallery` | List photos (filter by `line_id`, `turn_id`, `rolling_stock_id`, `carriage_class_id`) | Phase 2 |
| `POST` | `/api/v1/gallery` | Upload a photo (`multipart/form-data`) + metadata | Phase 2 |

## 2. Sample JSON Payloads

### Train Turn (`turns.json` / `GET /api/v1/turns`)
```json
{
  "id": "turn_1005",
  "train_number": "1005",
  "return_number": "1006",
  "name": "Podi Menike",
  "line_id": "main_line",
  "train_type": "Express",
  "frequency": "Daily",
  "origin": "Colombo Fort",
  "destination": "Badulla",
  "departure_time": "05:55",
  "arrival_time": "16:07",
  "key_stops": ["Colombo Fort", "Polgahawela", "Peradeniya", "Nawalapitiya", "Hatton", "Nanu Oya", "Haputale", "Ella", "Badulla"],
  "primary_rolling_stock_id": "s14",
  "formation": [
    { "position_order": 1, "carriage_class_id": "first_obs", "label": "1st Class Obs" },
    { "position_order": 2, "carriage_class_id": "first_ac", "label": "1st Class A/C" },
    { "position_order": 3, "carriage_class_id": "second_res", "label": "2nd Class Res" },
    { "position_order": 4, "carriage_class_id": "third_res", "label": "3rd Class Res" }
  ],
  "notes": "One of Sri Lanka's most famous scenic hill-country expresses."
}
```

### Rolling Stock (`rolling_stock.json` / `GET /api/v1/rolling-stock`)
```json
{
  "id": "m2",
  "class_code": "M2",
  "category": "Diesel-Electric Locomotive",
  "builder": "General Motors Diesel (Canada)",
  "country": "Canada",
  "year_introduced": 1954,
  "power_output": "1,425 hp (EMD 12-567C)",
  "max_speed_kmh": "100 km/h",
  "livery": "Classic SLR Blue / Maroon variants",
  "typical_lines": ["main_line", "coastal_line", "northern_line"],
  "notes": "Legendary Canadian-built locomotives; many units still active after 70 years."
}
```

### Carriage Class (`carriages.json` / `GET /api/v1/carriages`)
```json
{
  "id": "first_obs",
  "name": "1st Class Observation Saloon",
  "short_code": "1st OBS",
  "tier": "1st Class",
  "has_ac": false,
  "reservable": true,
  "seating_type": "Forward/rear facing upholstered seats with panoramic rear window",
  "amenities": ["Panoramic rear glass", "Overhead fans", "Reserved seating", "Washroom"],
  "reservation_notes": "Book up to 30 days in advance; sells out quickly on Up-Country trains.",
  "description": "Iconic observation coach positioned at the rear (or front) of Up-Country expresses."
}
```
