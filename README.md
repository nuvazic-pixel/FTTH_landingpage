# 📡 FTTH/FTTx Expansion Intelligence Platform

> **AI-powered infrastructure decision system for fiber network rollout planning.**
> Built by a Construction Manager with 8+ years of FTTH field experience — combining domain expertise with data science.

[![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32-red?style=flat-square)](https://streamlit.io)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production--ready-brightgreen?style=flat-square)]()

---

## What this is

Most fiber rollout decisions are made on intuition and spreadsheets.

This platform replaces that with a **data-driven decision engine** that answers one question:

> **"Which municipalities should we deploy fiber in first — and is it financially worth it?"**

It combines real geospatial data, road-network distance calculation, ML-based adoption prediction, and cost-aware optimization into a single interactive system.

---

## Live Demo

```bash
git clone https://github.com/yourname/ftth-rollout-optimizer
cd ftth-rollout-optimizer/app
pip install -r ../requirements.txt
streamlit run streamlit_app.py
```

→ Opens at `http://localhost:8501`

---

## Key Features

### 🧠 AI + ML Layer
- **RandomForest / XGBoost** — trained on 600+ Gemeinden, calibrated to Bavarian municipal statistics
- **SHAP explainability** — feature importance with Pareto 80% vital features
- **Risk scoring** — composite risk score per zone with investment priority ranking
- **AI decision engine** — GO / CONDITIONAL / NO-GO verdict with live field conditions context

### 🗺️ Geospatial Intelligence
- **Real OSM buildings** — live fetch via OSMnx
- **Road-network distance** — actual street routing, not straight-line
- **Bundesnetzagentur Breitbandatlas** — official broadband coverage gaps per Gemeinde
- **OSM telecom infrastructure** — real Telekom/Vodafone cabinet locations
- **3D demand visualization** — PyDeck column layer, adoption-coded colors

### 💰 Financial Modeling
- CAPEX / OPEX / EBITDA scenario engine
- NPV sensitivity, break-even analysis, IRR estimation (10-year)
- Revenue heatmap: take rate × ARPU matrix

### 👑 Final Boss Optimizer
- Multi-node K-Means clustering for optimal POP placement
- FTTx mode: FTTH / FTTB / FTTC with different cost models
- Urban / suburban / rural cost differentiation
- Subsidy simulation (Bundesförderung impact)

### 💳 SaaS-Ready
- 3 subscription tiers: Free / Pro / Enterprise
- Feature gates, usage tracking, multi-tenant session isolation

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| Frontend / UI | Streamlit, PyDeck, Plotly |
| Geospatial | GeoPandas, OSMnx, Shapely, Folium |
| Machine Learning | scikit-learn, XGBoost, SHAP |
| Road Network | NetworkX, OSMnx |
| Live APIs | Nominatim, Open-Meteo, Overpass, Bundesnetzagentur WFS |
| National Data | BKG vg250, Destatis Genesis-Online, Geofabrik |

---

## Real Data Sources

| Source | What | Access |
|--------|------|--------|
| OpenStreetMap / OSMnx | Buildings, road network, telecom infra | Free |
| Bundesnetzagentur Breitbandatlas | FTTH/Gigabit coverage per Gemeinde | Free WFS |
| BKG Verwaltungsgebiete (vg250) | Official Gemeinde boundaries, all Germany | Free CC BY 4.0 |
| Destatis Genesis-Online | Population per Gemeinde | Free GUEST API |
| Open-Meteo | Live weather → field deployment scoring | Free |

---

## Domain Context

Built by someone who has physically deployed FTTH networks in Bavaria.

The features — infrastructure distance to POP node, terrain cost multipliers, Gemeinde-level GIS — are modeled from **8+ years of real construction management experience**, not textbook assumptions.

---

## Project Structure

```
ftth-rollout-optimizer/
├── app/
│   ├── streamlit_app.py       ← Main UI (9 tabs)
│   ├── ai_predictor.py        ← Heuristic adoption + risk engine
│   ├── ml_model.py            ← RandomForest/XGBoost + SHAP
│   ├── final_boss_ai.py       ← Cost-aware multi-node optimizer
│   ├── market_intelligence.py ← Competition overlay + Breitbandatlas
│   ├── national_data.py       ← BKG + WFS + Destatis national pipeline
│   ├── live_api.py            ← Weather, geocoding, deployment score
│   ├── saas_config.py         ← Tier management, feature gates
│   ├── fttx_utils.py          ← FTTH/FTTB/FTTC mode logic
│   └── road_utils.py          ← OSMnx road graph + NetworkX routing
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_eda_and_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_ml_model.ipynb
│   └── 05_visualization.ipynb
├── data/raw/                  ← Source data (gitignored)
├── requirements.txt
└── README.md
```

---

## Roadmap

- [ ] Scraping pipeline: Bundesnetzagentur address-level data
- [ ] Streamlit Cloud deployment (public demo link)
- [ ] Stripe integration for SaaS tier upgrades
- [ ] Digital Twin mode — real-time network simulation

---

## Author

**Mark-Sebastian Chirodea**
Construction Manager → Data / GIS Analyst
Landsberg am Lech, Bavaria · WBS Coding School 2024–2025

*Available for Data Analyst, GIS Analyst, and Spatial Data roles in Bavaria and remote.*
