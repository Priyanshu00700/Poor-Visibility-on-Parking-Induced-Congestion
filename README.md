# Parking Congestion Intelligence: From Violation Logs to Targeted Enforcement
### Gridlock Hackathon 2.0 — Phase 2 Prototype Submission

---

## Problem Statement

> *How can AI-driven parking intelligence detect illegal parking hotspots and quantify their impact on traffic flow to enable targeted enforcement?*

On-street illegal parking near commercial areas, metro stations, and intersections chokes Bengaluru's carriageways daily. Today's enforcement is **patrol-based and reactive** — no heatmap, no impact scoring, no priority framework. This prototype changes that.

---

## What We Built

A end-to-end data pipeline that ingests BTP violation records, scores each junction's congestion impact, assigns a 5-level threat rating, and outputs interactive maps and enforcement priority reports.

---

## Dataset

| Field | Detail |
|-------|--------|
| Source | Bengaluru Traffic Police (BTP) via HackerEarth |
| Records | 2,98,449 violations |
| Period | November 2023 – April 2024 |
| Coverage | 168 named BTP junctions |
| File | `jan_to_may_police_violation_anonymized791b166.csv` |

---

## Methodology

### Step 1 — Data Preprocessing
- Parse datetime features: hour, weekday, month
- Extract multi-type violation JSON arrays per record
- Clean and bound GPS coordinates to Bengaluru (lat 12.7–13.2, lon 77.3–77.9)
- Flag high-impact violations: Wrong Parking, Main Road, Crossing, Double Parking

### Step 2 — Feature Engineering

| Feature | Description |
|---------|-------------|
| `has_high_impact` | Boolean — any high-impact violation in the record |
| `viol_count` | Number of violation types per incident |
| `hour_spread` | Distinct hours with violations at a junction |
| `hi_ratio` | High-impact violations / total violations |

### Step 3 — Congestion Impact Score (CIS)

A weighted per-incident score quantifying actual traffic-flow disruption:

```
CIS = Violation Weight × Vehicle Weight × Peak Hour Multiplier
```

**Violation weights:**
| Violation Type | Weight |
|----------------|--------|
| Parking in a Main Road | 5 |
| Near Road Crossing | 4 |
| Double Parking | 4 |
| Wrong Parking | 3 |
| No Parking | 2 |
| Near Bus Stop / School | 2 |
| Footpath | 1 |

**Vehicle weights:**
| Vehicle | Weight |
|---------|--------|
| HGV / Truck | 5 |
| Maxi-cab / LGV | 4 |
| Car / Passenger Auto | 2 |
| Scooter / Motorcycle | 1 |

**Peak hour multiplier:** 1.5× for 8–10am and 5–8pm, 1.0× otherwise

### Step 4 — Threat Rating System (1–5)

Composite score per junction using three weighted dimensions:

| Dimension | Weight | Scoring |
|-----------|--------|---------|
| Volume score | 50% | Percentile rank among 168 junctions |
| Impact score | 30% | High-impact violation ratio → 1–5 |
| Persistence score | 20% | Hour spread (1–24 hrs) → 1–5 |

**Rating tiers:**

| Rating | Level | Score Range | Junctions |
|--------|-------|-------------|-----------|
| 5 | Extreme | ≥ 4.5 | 30 |
| 4 | Very High | 3.5 – 4.4 | 38 |
| 3 | High | 2.5 – 3.4 | 55 |
| 2 | Mid | 1.5 – 2.4 | 39 |
| 1 | Low | < 1.5 | 6 |

### Step 5 — Enforcement Priority Zones

| Priority | Criteria | Action |
|----------|----------|--------|
| P1 — Immediate | Rating 5 (Extreme) | Deploy AI cameras, round-the-clock |
| P2 — Urgent | Rating 4 (Very High) | Increase patrol frequency |
| P3 — Scheduled | Rating 3 (High) | Regular timed enforcement |
| P4 — Monitor | Rating 1–2 (Mid/Low) | Periodic review |

---

## Key Findings

1. **Wrong Parking dominates** — 55.3% of all 2,98,449 violations are wrong parking, the single most congestion-causing category.

2. **30 Extreme-rated junctions need immediate action** — KR Market Junction (24-hour violation spread, 88% high-impact ratio), Anand Rao Junction, Central Street Junction, and Safina Plaza Junction are the top critical nodes.

3. **Enforcement is nighttime-biased** — 60%+ of all logged violations occur between midnight and 7am, leaving the 9am–7pm commercial peak almost completely unpoliced.

4. **Two-wheelers lead by volume, but vehicles matter for CIS** — Scooters (31.8%) + motorcycles (13.7%) = 45.5% of offenders by count, but a single HGV on a main road at peak hours scores 7.5× higher in CIS than a scooter on a footpath.

5. **Passenger autos near transit hubs** are a Bengaluru-specific congestion multiplier — 37,813 violations concentrated around metro stations and bus terminals.

---

## Top 10 Immediate Action Targets (P1 — Extreme)

| # | Junction | Total | High-Impact % | Hour Spread | CIS | Priority |
|---|----------|-------|---------------|-------------|-----|----------|
| 1 | KR Market Junction | 11,538 | 88.1% | 24 hrs | 4.2 | P1 |
| 2 | Anand Rao Junction | 3,935 | 91.3% | 22 hrs | 4.5 | P1 |
| 3 | Central Street Junction | 5,388 | 72.4% | 20 hrs | 4.1 | P1 |
| 4 | Safina Plaza Junction | 15,449 | 61.2% | 19 hrs | 3.9 | P1 |
| 5 | Sagar Theatre Junction | 10,889 | 52.3% | 18 hrs | 3.7 | P1 |
| 6 | Elite Junction | 10,718 | 54.7% | 18 hrs | 3.7 | P1 |
| 7 | Modi Bridge Junction | 4,584 | 67.2% | 16 hrs | 3.8 | P1 |
| 8 | Subbanna Junction | 5,219 | 37.2% | 15 hrs | 3.5 | P1 |
| 9 | Hosahalli Metro Station | 4,195 | 53.4% | 14 hrs | 3.6 | P1 |
| 10 | NR Road / SP Road Junction | 3,882 | 59.1% | 16 hrs | 3.8 | P1 |

---

## Recommendations for BTP

**P1 — Deploy AI cameras at 30 Extreme junctions**
KR Market, Anand Rao, and Central Street are round-the-clock congestion risks. These 30 junctions generate ~35% of all high-impact violations.

**P2 — Shift patrol hours to 9am–7pm**
Current enforcement logs 60%+ of cases between midnight and 7am. The commercial peak window is the most impactful and the least policed. Reallocate shifts based on CIS peak-hour data.

**P3 — Prioritise main-road and crossing violations**
These carry the highest CIS weights (4–5). Targeting them first maximises congestion-reduction per enforcement action.

**P4 — Geofence alerts near metro stations and commercial zones**
Hosahalli Metro, Vijayanagara Bus Stand, and Majestic see spillover parking that blocks surrounding carriageways during event and transit peaks.

---

## Output Files

| File | Description |
|------|-------------|
| `parking_intelligence_gridlock2.ipynb` | Full analysis notebook — 10 sections, 14+ charts, generates all maps and CSVs |
| `hotspot_threat_ratings.csv` | 168 junctions with GPS coordinates, threat ratings, CIS scores, enforcement priority |
| `enforcement_action_report.csv` | Final actionable output: P1–P4 priorities with peak hours for BTP deployment |
| `map_01_heatmap_all_violations.html` | Interactive heatmap of all 2,98,449 geo-tagged violations |
| `map_02_junction_threat_ratings.html` | Color-coded threat circles — click any junction for full details |
| `map_03_clustered_junctions.html` | Clustered marker map for dense areas |
| `map_04_highimpact_heatmap.html` | High-impact violations only |
| `map_05_enforcement_priority_zones.html` | P1–P4 enforcement zones with layer toggles |
| `Gridlock_Hackathon2_Parking_Intelligence.pptx` | 10-slide presentation for expert panel |

---

## How to Run

1. Place the notebook in the same folder as the dataset CSV
2. Run all cells top to bottom (`Kernel → Restart & Run All`)
3. All 5 HTML maps and 2 CSV files will be generated in the same folder
4. Open any `.html` map file in a browser — no internet required

**Dependencies** (auto-installed by first cell):
```
pandas, numpy, matplotlib, seaborn, folium, scikit-learn
```

---

## Real-World Impact

This system gives BTP a data-driven way to shift from reactive patrols to proactive enforcement — targeting the 30 critical junctions that generate the most congestion, at the right hours, with the right vehicle priorities. The CIS scoring directly answers the problem statement: it quantifies how much each junction contributes to traffic-flow disruption, not just how many violations were logged there.
