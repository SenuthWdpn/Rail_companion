# Software Requirements Specification (SRS)

**Project:** Rail Companion (Sri Lanka Railways Information App)  
**Repository:** `SenuthWdpn/Rail_companion`  
**Version:** 1.0  
**Platform:** Windows Desktop Application (Locally Hosted)

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for **Rail Companion**, a locally hosted desktop application serving as a structured reference and photo showcase for **Sri Lanka Railways (SLR)** — covering train routes & turns, rolling stock, passenger carriage classes, and a railfan picture gallery.

### 1.2 Target Users
- Rail enthusiasts and learners exploring Sri Lanka Railways operations and rolling stock.
- Local desktop users who want an offline/locally hosted catalog of SLR trains, classes, and photos.

### 1.3 Technology Stack
- **Frontend:** Flutter (Windows Desktop primary; cross-platform capable)
- **Backend (Phase 2):** Python (FastAPI REST API)
- **Database (Phase 2):** MySQL 8 (Local instance)

### 1.4 Delivery Phases
- **Phase 1 (MVP — Frontend First):** Complete Flutter desktop UI powered by structured local JSON data and local images via a clean Repository layer.
- **Phase 2 (Full-Stack Local):** Connect the Flutter app to a local Python FastAPI server and MySQL database, enabling in-app adding, editing, and photo uploads.

---

## 2. Functional Requirements

> **Priority Key:** `MVP` = Built in Phase 1 (Frontend) · `Phase 2` = Added with Python + MySQL backend

### 2.1 Train Routes & Turns (`FR-1`)
| ID | Requirement | Priority |
| :--- | :--- | :--- |
| **FR-1.1** | Display a browsable list of railway lines (Main, Coastal, Northern, Batticaloa, Kelani Valley) and train turns. | `MVP` |
| **FR-1.2** | Filter train turns by **railway line**, **train type** (Intercity, Express, Night Mail, Semi-Express, Slow), and search by **train number or name**. | `MVP` |
| **FR-1.3** | Selecting a train turn shows its full profile: train number (Up/Down pair), name, origin & destination, departure/arrival times, frequency (e.g., Daily, Weekends), and key stops. | `MVP` |
| **FR-1.4** | Each train turn detail view displays its typical **traction** (assigned locomotive or DMU power set) and **carriage formation** (visual strip of attached classes). | `MVP` |
| **FR-1.5** | Clicking a locomotive or carriage class inside a train turn navigates to its corresponding detail view. | `MVP` |

### 2.2 Rolling Stock (`FR-2`)
| ID | Requirement | Priority |
| :--- | :--- | :--- |
| **FR-2.1** | List SLR rolling stock categorized by type (**Diesel-Electric Locomotives** such as M2, M4, M6, M11 and **Power Sets / DMUs** such as S12, S13, S14). | `MVP` |
| **FR-2.2** | Filter rolling stock by category, builder/origin, or typical railway line. | `MVP` |
| **FR-2.3** | Selecting a rolling stock class displays its profile: class code, manufacturer, country of origin, year introduced, technical specs (engine/power/traction), livery notes, and typical routes/turns. | `MVP` |
| **FR-2.4** | Each rolling stock profile shows related photos from the gallery when available. | `MVP` |

### 2.3 Carriages & Passenger Classes (`FR-3`)
| ID | Requirement | Priority |
| :--- | :--- | :--- |
| **FR-3.1** | Provide a directory of SLR carriage types and passenger classes (1st Class Observation Saloon, 1st Class A/C, 1st Class Sleeping Berths, 2nd Class Reserved/Unreserved, 3rd Class Reserved/Unreserved, plus special cars such as Buffet/Guard vans). | `MVP` |
| **FR-3.2** | Selecting a class displays seating/berth layout info, amenities (A/C vs. fans, power outlets, washrooms, luggage space), reservation requirements, and notable trains carrying it. | `MVP` |
| **FR-3.3** | Provide a **side-by-side comparison table** of passenger classes to compare comfort, A/C availability, and reservation rules at a glance. | `MVP` |

### 2.4 Picture Gallery (`FR-4`)
| ID | Requirement | Priority |
| :--- | :--- | :--- |
| **FR-4.1** | Display a responsive grid of railway photographs. | `MVP` |
| **FR-4.2** | Filter photos by **railway line**, **train turn**, **rolling stock class**, **carriage class**, or **location** (e.g., Nine Arch Bridge, Demodara, Colombo Fort). | `MVP` |
| **FR-4.3** | Clicking a photo opens a **lightbox / full-view modal** showing the full image with title, location, tags, date (if known), and photographer credit/source. | `MVP` |
| **FR-4.4** | Allow uploading local images and attaching metadata/tags through the app, stored locally and indexed in MySQL. | `Phase 2` |

### 2.5 Navigation, Search & Local Management (`FR-5`)
| ID | Requirement | Priority |
| :--- | :--- | :--- |
| **FR-5.1** | Provide a persistent desktop navigation sidebar switching cleanly between **Home**, **Trains & Turns**, **Rolling Stock**, **Carriages & Classes**, and **Gallery**. | `MVP` |
| **FR-5.2** | The Home screen offers quick global search across turns, rolling stock, and classes, plus quick summary cards. | `MVP` |
| **FR-5.3** | Allow adding, editing, and deleting train turns, rolling stock entries, and carriage details via local management forms backed by Python + MySQL. | `Phase 2` |

---

## 3. Non-Functional Requirements

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-1** | **Local Hosting** | The entire system (Flutter UI, Python API, MySQL DB, and photo files) runs locally without external cloud servers. |
| **NFR-2** | **Usability** | Desktop-first layout supporting standard window sizes (1280x720 and above) with clear navigation and readable typography. |
| **NFR-3** | **Performance** | Filtering and searching local catalog items feels instantaneous (< 200 ms for starter datasets), and gallery thumbnails load smoothly. |
| **NFR-4** | **Maintainability** | The Flutter frontend separates UI widgets from data access (Repository pattern) so switching from Phase 1 local JSON to Phase 2 REST API requires no UI rewrites. |
| **NFR-5** | **Data Integrity & Attribution** | MySQL tables enforce foreign-key relationships between lines, turns, rolling stock, classes, and photos. Gallery entries include an attribution/credit field. |

---

## 4. Out of Scope (Version 1)
- Live GPS train tracking or real-time SLR delay feeds.
- Online ticket booking, seat reservation transactions, or payment gateways.
- Multi-user authentication, public accounts, or cloud deployment.

---

## 5. Future Enhancements (Post-MVP)
- **Line & Elevation Schematic:** Interactive route strip highlighting major stations, tunnels, and elevation milestones (e.g., Pattipola Summit at 1,898 m).
- **Personal Spotting Log:** Check off trains ridden and locomotives spotted.
- **Light / Dark Theme Toggle:** Switch between a heritage light theme and a dark mode.
