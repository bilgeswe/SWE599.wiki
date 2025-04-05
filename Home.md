Welcome to the SWE599 wiki!
# 🚗 Term Project Roadmap: OSM to OpenDRIVE for AV Testing

Welcome to the project wiki! This project focuses on converting real-world **OpenStreetMap (OSM)** data into **OpenDRIVE** map format using **Python**, **SUMO**, and custom tooling — with the goal of enabling autonomous vehicle (AV) testing **without a simulation environment**.

---

## 📌 Project Goals

- Use OpenStreetMap (OSM) API to gather real-world road data.
- Convert OSM data to SUMO Net using `netconvert`.
- Write a Python script to convert SUMO Net to OpenDRIVE format.
- Develop basic AV algorithms to test on the OpenDRIVE map.
- Focus on map-based simulation structure and testing.
- Account for missing elevation data in OSM (e.g., default z-values or future DEM integration).

---

## 📅 Timeline & Phases

---

### ✅ Phase 1: Environment Setup & Exploration

**Objectives:**
- Set up development environment.
- Explore OSM, SUMO, and OpenDRIVE formats.

**Tasks:**
- [ ] Install Python & required libraries: `osmnx`, `requests`, `xml`, etc.
- [ ] Install SUMO and verify `netconvert` tool.
- [ ] Review `.osm` (XML), SUMO `.net.xml`, and OpenDRIVE `.xodr` formats.

---

### 🌐 Phase 2: OSM Data Collection via API

**Objectives:**
- Use Overpass API or `osmnx` to scrape road network data.

**Tasks:**
- [ ] Select region of interest (city or custom bounding box).
- [ ] Retrieve and save `.osm` road data.
- [ ] Handle missing elevation (optional: consider SRTM/DEM sources).

---

### 🔁 Phase 3: Convert OSM → SUMO Net → OpenDRIVE

**Objectives:**
- Build conversion pipeline from real-world data to OpenDRIVE format.

**Tasks:**
- [ ] Use SUMO’s `netconvert` to convert `.osm` → `.net.xml`.
- [ ] Explore existing tools to convert SUMO Net → OpenDRIVE.
- [ ] If needed, write custom Python script to parse SUMO XML and build `.xodr`.
- [ ] Validate resulting OpenDRIVE file.

---

### 🤖 Phase 4: AV Algorithm Development

**Objectives:**
- Simulate AV logic on OpenDRIVE map structure.

**Tasks:**
- [ ] Design algorithms (e.g., lane following, routing, stoplight behavior).
- [ ] Apply logic on OpenDRIVE map data (coordinate/path traversal).
- [ ] Output simulated behavior (e.g., path, decisions, logs).

---

### 📘 Phase 5: Reporting, Documentation & GitHub Organization

**Objectives:**
- Prepare full documentation, GitHub structure, and final report.

**Tasks:**
- [ ] Structure repo: `/osm_data`, `/scripts`, `/converted_maps`, `/logs`, `/docs`.
- [ ] Write technical report (challenges, results, maps, algorithms).
- [ ] Add visuals (e.g., diagrams, maps, sample paths).
- [ ] Finalize GitHub wiki.

---

## ⚙️ Tools and Libraries

- **OpenStreetMap API / Overpass API**
- **osmnx** – OSM data extraction with Python
- **SUMO + netconvert** – Create traffic networks
- **Python** – Scripting and conversion logic
- **OpenDRIVE** – Standardized road format
- *(Optional)* DEM / SRTM tools – Elevation data handling

---

## 📂 Repository Structure
is to be decided
