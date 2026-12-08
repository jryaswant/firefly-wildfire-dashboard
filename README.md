# FIREfly 2.0 – Wildfire & Environmental Monitoring Dashboard

**Power BI · SQLite (star schema) · Python · DAX** | RMIT University industry research project, Jul–Nov 2026 | Team of 4

A proof-of-concept dashboard that helps government agencies and local villages in **Chiang Mai, Northern Thailand** see when and why forest fires happen. It brings satellite fire detections, daily weather and air-quality sensor readings together in one place, and it was designed for non-technical readers.

![Analysis page](images/page3_analysis.png)

---

## The problem

The FIREfly project already had a Grafana dashboard, but it showed raw sensor feeds with no fire context. The partner wanted one view that answers:

- When does fire activity peak?
- Which weather conditions go with fire days?
- How does fire activity relate to air quality?

## Data

| Source | What it holds | Size |
|---|---|---|
| NASA FIRMS (VIIRS S-NPP) | Satellite fire hotspot detections, 2024–2025 | 31,157 raw → **26,844 retained** |
| NASA POWER | Daily weather for Chiang Mai (temperature, humidity, rain, wind) | 731 days |
| Synthetic sensor data | Stand-in for the partner's live air-quality sensors (AQI, CO₂, VOC, gas resistance) | 210,528 readings |

4,313 low-confidence detections were removed, with the project lead's approval.

## Data model

The three sources had no shared key except a date. Joining them directly would create many-to-many duplicates, so the team built a **star schema** in SQLite ([`data/firefly.db`](data/firefly.db)):

- **Dimensions:** `dim_date`, `dim_location`, `dim_sensor_node`
- **Facts:** `fact_fire_detection`, `fact_fire_daily` (one row per day), `fact_weather_daily`, `fact_sensor_reading`

![Database schema](images/database_schema.png)

The finished database holds **238,103 records** that reconcile with no duplicates: daily hotspot counts sum exactly to the 26,844 retained detections, and there are no orphaned foreign keys.

Every fact table links one-to-many to `dim_date`, so a single date slicer filters weather, fire and sensor data together. `dim_location` lets the partner add new regions (e.g. Vietnam, Laos) by adding a row instead of rebuilding the model.

## Key findings

- **Humidity matters more than heat.** On log-transformed daily hotspot counts, relative humidity had **r = −0.88**, while temperature had only **+0.14**. The team had assumed temperature would be the main driver.
- **It's not just the season.** The humidity link held within each season (dry −0.86, wet −0.77, Feb–Apr peak −0.80). It weakened with each day of lag (−0.88 → −0.70 at 7 days), so it's a same-day relationship, not an early warning.
- **High-fire days are dry days.** On days with 50+ detections, mean humidity was **49%**, against **86%** on days with none. Temperature differed by less than 2 °C.
- **Dry days carry almost all the fire.** Days below 50% humidity were only 79 of 731 days, yet they held **71.8% of all hotspots**. Days above 80% humidity held 2.4%.
- **Fire is seasonal.** February–April accounted for about **89%** of detections, peaking in March in both years. Fire was detected on 395 of 731 days.

Analysis workbooks: [`analysis/`](analysis/)

## Data quality catches

- **Satellite mix-up avoided.** VIIRS (375 m) sees smaller fires than the older MODIS sensor. Combining MODIS-era and VIIRS-era records would make the sensor upgrade look like a "rise" in fires. The project used VIIRS-only data for 2024–25, so trends compare like with like.
- **Suspicious wind data flagged.** NASA POWER wind speed stayed between 0.00 and 0.50 m/s for two years, which is implausibly low for the region. It was left out of the conclusions until the units could be confirmed.

## The dashboard

Three pages with shared cross-page filtering and 24 visuals: [`dashboard/FIREfly_Dashboard.pbix`](dashboard/FIREfly_Dashboard.pbix)

| Weather | Wildfire | Analysis |
|---|---|---|
| ![Weather](images/page1_weather.png) | ![Wildfire](images/page2_wildfire.png) | ![Analysis](images/page3_analysis.png) |

Design choices for non-technical readers:
- **One colour per variable** on every page (e.g. humidity is always blue).
- **Named intensity bands** (Low / Moderate / High / Extreme) shown next to raw megawatt values.

## My role

The four of us shared the work equally. My main contributions:

- **Led a full design pass across the whole dashboard:** chart settings, layout and colours, including one colour per variable and the named intensity bands.
- **Led the build of the Analysis page** with teammates, and contributed to the weather-vs-fire **correlation analysis**.
- **Validated the star schema** against the processed source files before the build.
- **Meeting coordination and documentation:** organised meetings, kept minutes and the task tracker, and handled correspondence with academic and industry supervisors.

Teammates: **Akmal** (project coordination, dashboard design), **Parag** (data collection and preprocessing in Python) and **Chandana** (database architecture and SQLite build).

## Limitations

- Sensor readings are **synthetic**, so air-quality patterns show how the dashboard works, not real conditions.
- Correlation is not causation. Humidity and fire both follow the dry season.

---
*Data: NASA FIRMS and NASA POWER (public). Sensor data is synthetic.*
