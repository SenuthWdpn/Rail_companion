# UI Screen Map & Visual Guide

## 1. Desktop Navigation Layout

Designed desktop-first (1280x720+) with a persistent left **NavigationRail / Sidebar** and a scrollable main content pane:

```text
+--------------------+------------------------------------------------------+
|  RAIL COMPANION    |  Page Header + Search / Quick Filter Bar             |
|  Sri Lanka Railways|------------------------------------------------------|
|                    |                                                      |
|  [Home]            |  Main Content Area                                   |
|  [Trains & Turns]  |  (Cards Grid / Master-Detail Split / Comparison /    |
|  [Rolling Stock]   |   Gallery Lightbox)                                  |
|  [Carriages]       |                                                      |
|  [Gallery]         |                                                      |
|                    |                                                      |
|  (Phase 2: Manage) |                                                      |
+--------------------+------------------------------------------------------+
```

## 2. Screen Map

1. **Home Dashboard**
   - Hero banner with global quick search across train turns, rolling stock, and carriage classes.
   - Summary KPI tiles (Lines, Train Turns, Rolling Stock, Carriage Classes, Gallery Photos).
   - Featured Named Trains row and Railway Lines quick-jump chips.
2. **Trains & Turns**
   - Filter bar: Railway Line pills + Train Type filter + Search box.
   - Train Turn cards showing Train #, Name, Route, Times, Frequency, and Traction badge.
   - **Detail View / Side Panel:** Route stops timeline, clickable Traction card, and an **Interactive Train Formation Strip** (color-coded miniature coaches you can click to inspect each class).
3. **Rolling Stock**
   - Category tabs/filters (`All`, `Locomotives`, `DMU Power Sets`).
   - Spec cards with Class Code badge (`M2`, `M6`, `S14`, etc.), Builder, Year, and Power.
   - Detail dialog/page with full specs, livery notes, assigned turns, and related gallery photos.
4. **Carriages & Classes**
   - Toggle between **Class Cards** (detailed descriptions & amenities) and **Side-by-Side Comparison Table** (Tier, A/C, Reservable, Seat Type, Best For).
5. **Picture Gallery**
   - Filter chips by Line, Rolling Stock, or Location.
   - Responsive masonry/card grid + **Full-Screen Lightbox Modal** with photo metadata and photographer credit.

## 3. Visual Theme Direction (Sri Lankan Railway Heritage)
- **Primary (SLR Heritage Deep Green):** `#1B4332`
- **Accent (Terracotta / Maroon Coach):** `#8C2D2D`
- **Highlight (Brass / Signal Gold):** `#C9973E`
- **Light Surface (Warm Cream Paper):** `#F7F4EE`
- **Card Surface:** `#FFFFFF` with subtle warm border `#E5DFD3`
- **Typography:** Clean sans-serif for body/tables + crisp monospace/tabular numerals for train numbers (`1005`), departure times (`05:55`), and class codes (`M6`, `S14`).
