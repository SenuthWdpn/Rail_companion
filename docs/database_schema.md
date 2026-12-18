# Database Schema & Data Model (MySQL 8)

This schema defines the relational model used by **Phase 2 (MySQL)** and mirrored 1:1 by the **Phase 1 Flutter JSON models**.

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    RAILWAY_LINES ||--o{ TRAIN_TURNS : runs_on
    ROLLING_STOCK ||--o{ TRAIN_TURNS : typical_traction
    TRAIN_TURNS ||--o{ TURN_FORMATIONS : has_consist
    CARRIAGE_CLASSES ||--o{ TURN_FORMATIONS : carriage_type
    RAILWAY_LINES ||--o{ GALLERY_PHOTOS : taken_on
    TRAIN_TURNS ||--o{ GALLERY_PHOTOS : depicts
    ROLLING_STOCK ||--o{ GALLERY_PHOTOS : features
    CARRIAGE_CLASSES ||--o{ GALLERY_PHOTOS : shows

    RAILWAY_LINES {
        varchar id PK
        varchar name
        varchar terminus_start
        varchar terminus_end
        int length_km
        varchar gauge
        text description
    }

    ROLLING_STOCK {
        varchar id PK
        varchar class_code
        varchar category
        varchar builder
        varchar country
        int year_introduced
        varchar power_output
        varchar max_speed_kmh
        varchar livery
        text notes
    }

    CARRIAGE_CLASSES {
        varchar id PK
        varchar name
        varchar short_code
        varchar tier
        boolean has_ac
        boolean reservable
        varchar seating_type
        varchar amenities
        text description
    }

    TRAIN_TURNS {
        varchar id PK
        varchar train_number
        varchar return_number
        varchar name
        varchar line_id FK
        varchar train_type
        varchar frequency
        varchar origin
        varchar destination
        varchar departure_time
        varchar arrival_time
        json key_stops
        varchar primary_rolling_stock_id FK
        text notes
    }

    TURN_FORMATIONS {
        int id PK
        varchar turn_id FK
        int position_order
        varchar carriage_class_id FK
        varchar label
    }

    GALLERY_PHOTOS {
        varchar id PK
        varchar title
        varchar image_path
        varchar location
        varchar taken_date
        varchar credit
        varchar line_id FK
        varchar turn_id FK
        varchar rolling_stock_id FK
        varchar carriage_class_id FK
        text caption
    }
```

## 2. Draft MySQL 8 DDL

```sql
CREATE DATABASE IF NOT EXISTS rail_companion
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE rail_companion;

CREATE TABLE railway_lines (
    id VARCHAR(32) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    terminus_start VARCHAR(100) NOT NULL,
    terminus_end VARCHAR(100) NOT NULL,
    length_km INT NOT NULL,
    gauge VARCHAR(50) DEFAULT '1,676 mm (Broad Gauge)',
    description TEXT
);

CREATE TABLE rolling_stock (
    id VARCHAR(32) PRIMARY KEY,
    class_code VARCHAR(16) NOT NULL UNIQUE,
    category ENUM('Diesel-Electric Locomotive', 'DMU Power Set', 'Diesel-Hydraulic Locomotive') NOT NULL,
    builder VARCHAR(120) NOT NULL,
    country VARCHAR(80) NOT NULL,
    year_introduced INT,
    power_output VARCHAR(80),
    max_speed_kmh VARCHAR(40),
    livery VARCHAR(120),
    typical_lines JSON,
    notes TEXT
);

CREATE TABLE carriage_classes (
    id VARCHAR(32) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    short_code VARCHAR(20) NOT NULL,
    tier ENUM('1st Class', '2nd Class', '3rd Class', 'Special') NOT NULL,
    has_ac BOOLEAN NOT NULL DEFAULT FALSE,
    reservable BOOLEAN NOT NULL DEFAULT FALSE,
    seating_type VARCHAR(120),
    amenities JSON,
    reservation_notes VARCHAR(255),
    description TEXT
);

CREATE TABLE train_turns (
    id VARCHAR(32) PRIMARY KEY,
    train_number VARCHAR(16) NOT NULL,
    return_number VARCHAR(16),
    name VARCHAR(120) NOT NULL,
    line_id VARCHAR(32) NOT NULL,
    train_type ENUM('Intercity', 'Express', 'Night Mail', 'Semi-Express', 'Slow') NOT NULL,
    frequency VARCHAR(60) NOT NULL,
    origin VARCHAR(100) NOT NULL,
    destination VARCHAR(100) NOT NULL,
    departure_time VARCHAR(20) NOT NULL,
    arrival_time VARCHAR(20) NOT NULL,
    key_stops JSON,
    primary_rolling_stock_id VARCHAR(32),
    notes TEXT,
    CONSTRAINT fk_turn_line FOREIGN KEY (line_id) REFERENCES railway_lines(id),
    CONSTRAINT fk_turn_stock FOREIGN KEY (primary_rolling_stock_id) REFERENCES rolling_stock(id)
);

CREATE TABLE turn_formations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    turn_id VARCHAR(32) NOT NULL,
    position_order INT NOT NULL,
    carriage_class_id VARCHAR(32) NOT NULL,
    label VARCHAR(80),
    CONSTRAINT fk_form_turn FOREIGN KEY (turn_id) REFERENCES train_turns(id) ON DELETE CASCADE,
    CONSTRAINT fk_form_class FOREIGN KEY (carriage_class_id) REFERENCES carriage_classes(id)
);

CREATE TABLE gallery_photos (
    id VARCHAR(32) PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    image_path VARCHAR(255) NOT NULL,
    location VARCHAR(120),
    taken_date VARCHAR(32),
    credit VARCHAR(120) NOT NULL DEFAULT 'Local Collection',
    line_id VARCHAR(32),
    turn_id VARCHAR(32),
    rolling_stock_id VARCHAR(32),
    carriage_class_id VARCHAR(32),
    caption TEXT,
    CONSTRAINT fk_photo_line FOREIGN KEY (line_id) REFERENCES railway_lines(id) ON DELETE SET NULL,
    CONSTRAINT fk_photo_turn FOREIGN KEY (turn_id) REFERENCES train_turns(id) ON DELETE SET NULL,
    CONSTRAINT fk_photo_stock FOREIGN KEY (rolling_stock_id) REFERENCES rolling_stock(id) ON DELETE SET NULL,
    CONSTRAINT fk_photo_class FOREIGN KEY (carriage_class_id) REFERENCES carriage_classes(id) ON DELETE SET NULL
);
```
