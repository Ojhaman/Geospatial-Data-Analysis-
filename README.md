# Geospatial Business Expansion Analysis
### Power BI Dashboard Project | World Cities Dataset

> Identifying optimal markets for business expansion by analyzing 2,540 world cities across 190+ countries — using geographic mapping and scatter plot opportunity matrices.

---


## Dataset Overview

| Property | Value |
|---|---|
| **Source** | World Cities GeoJSON — UN Population Data 2010–2020 |
| **Total Cities** | 2,540 |
| **Countries** | 190+ |
| **File Used in Power BI** | `world_cities_powerbi.csv` |
| **Original Format** | GeoJSON (FeatureCollection of Point geometries) |

### Column Reference

| Column | Type | Description |
|---|---|---|
| `CityID` | Number | Unique city identifier |
| `CityName` | Text | Name of the city |
| `Country` | Text | Country the city belongs to |
| `AdminRegion` | Text | State / Province |
| `GlobalRegion` | Text | Asia / Europe / Africa / North America / etc. |
| `CityStatus` | Text | National capital / Provincial capital / Other |
| `CityTier` | Text | Tier 1 (Mega) → Tier 4 (Small) |
| `Population` | Number | City population — UN 2010–2020 estimate |
| `PopulationClass` | Text | Population size band (e.g. "1M to 4.9M") |
| `IsPortCity` | Text | Yes / No — sea port presence |
| `Latitude` | Decimal | Geographic latitude (for map visuals) |
| `Longitude` | Decimal | Geographic longitude (for map visuals) |
| `MarketPotentialScore` | 0–100 | How attractive is this market? |
| `BusinessPresenceScore` | 0–100 | How established is current business presence? |
| `ExpansionOpportunityScore` | 0–100 | Gap = Potential − Presence (core KPI) |
| `AnnualSales_USD` | Number | Simulated annual revenue in USD |

---

## Project Objective

This project answers three core business questions:

1. **Where are the highest-potential markets** that the business has not yet captured?
2. **Which regions have high demand but low presence** — indicating untapped opportunity?
3. **What is the revenue potential** of prioritising these expansion targets?

The analysis uses an **Opportunity Matrix** (Market Potential vs Business Presence scatter plot) to classify every city into one of four strategic quadrants.

---

## Opportunity Matrix — The Core Visual

```
High Market Potential
        │
        │   🔥 EXPAND HERE          ✅ MAINTAIN
        │   High Potential           High Potential
        │   Low Presence             High Presence
        │
        ├──────────────────────────────────────────
        │
        │   📍 MONITOR               ⚠️ REASSESS
        │   Low Potential            Low Potential
        │   Low Presence             High Presence
        │
        └──────────────────────── High Business Presence
```

Cities in the **top-left quadrant** are the primary expansion targets — large markets where the business has the most room to grow.

---

## Key Findings

| # | Finding | Detail |
|---|---|---|
| 1 | Top Expansion Region | **Africa** — highest average Expansion Opportunity Score |
| 2 | Highest Opportunity Cities | Lagos (15.8M), Kinshasa (12.3M), Luanda, Khartoum, Harare |
| 3 | Port City Advantage | 607 cities (24%) are port cities — higher logistics accessibility |
| 4 | Revenue Leaders | China, USA, India dominate simulated annual sales |
| 5 | Most Cities | Russia (97), USA (93), Thailand (72), Turkey (67) |
| 6 | Quick Wins | Tier 2 Large Cities in Africa and South Asia offer best ROI |

---

**Transformations applied:**
- Extracted Latitude and Longitude from nested GeoJSON geometry
- Mapped POP_RANK (1–7) to CityTier labels
- Added GlobalRegion from country-to-region mapping
- Engineered MarketPotentialScore, BusinessPresenceScore, and ExpansionOpportunityScore
- Flagged port cities using PORT_ID > 0
- Replaced blank POP_CLASS entries with "Unknown"

---

## City Tier Definition

| Tier | Label | Population |
|---|---|---|
| Tier 1 | Mega City | 5,000,000 and above|
| Tier 2 | Large City | 1,000,000 to 4,999,999 |
| Tier 3 | Mid City | 100,000 to 999,999 |
| Tier 4 | Small City | Under 100,000 |

---

## Global Region Distribution

| Region | Cities | Notes |
|---|---|---|
| Europe | 584 | Includes Russia (97 cities) |
| Asia | 403 | Includes China (48), India (41) |
| Africa | 286 | Highest expansion opportunity |
| South America | 221 | Brazil (30), Colombia (32) |
| North America | 155 | USA (93), Mexico (36) |
| Middle East | 114 | Saudi Arabia, Iran, Turkey |
| Oceania | 49 | Australia, New Zealand |
| Other | 128 | Central Asia, Caribbean, etc. |

---


## ⭐ If this project helped you, consider starring the repository!
