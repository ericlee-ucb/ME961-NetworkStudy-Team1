# PDAC Treatment Pathways: Cohort Pathways Analysis

---

## 1. Purpose

This analysis answers the study's research question. For adults newly diagnosed with pancreatic cancer, it describes **which treatments they receive and in what order**, from diagnosis through end of observation, separately for **ever-resected (S01)** and **never-resected (S02)** patients.

- **Study type:** clinical characterization (descriptive)
- **Tool:** ATLAS → Pathways (Cohort Pathways)
- **Output:** one sunburst plot and path-frequency table per stratum

---

## 2. Analysis design

### 2.1 Target cohorts

| Target | Definition | People |
|---|---|---:|
| **S01** Ever resected | T01 + ≥ 1 pancreatectomy on or after diagnosis | 2,093 |
| **S02** Never resected | T01 + 0 pancreatectomies on or after diagnosis | 5,893 |

T01 (New pancreatic cancer, 7,986 people) is **not** an input to the pathway analysis. It is used for Table 1 and to check that S01 + S02 = T01.

### 2.2 Event cohorts

| Event | Pathway label | Type | Definition (summary) |
|---|---|---|---|
| R01 | FOLFIRINOX | Regimen | Oxaliplatin + conventional irinotecan + 5-FU ±7 d; no nal-IRI |
| R02 | NALIRIFOX | Regimen | Oxaliplatin + nal-IRI + 5-FU ±7 d |
| R03 | Gem/nab-P | Regimen | Gemcitabine + paclitaxel ±7 d |
| R04 | Gem mono | Regimen | Gemcitabine without any companion drug ±21 d |
| R05 | Gem+Cape | Regimen | Gemcitabine + capecitabine ±21 d; no paclitaxel |
| R06 | FOLFOX | Regimen | Oxaliplatin + 5-FU ±7 d; no irinotecan |
| R07 | nal-IRI+5FU | Regimen | nal-IRI + 5-FU ±7 d; no oxaliplatin |
| R08 | FOLFIRI | Regimen | Conventional irinotecan + 5-FU ±7 d; no oxaliplatin or nal-IRI |
| R09 | Gem+Cis | Regimen | Gemcitabine + cisplatin ±7 d; no paclitaxel |
| E09 | Resection | Procedure | Pancreatectomy (point event, index + 1 d) |
| E10 | Radiation | Procedure | Radiation course (fractions merged with a 30-day era pad) |

**Rename event cohorts to the short labels** above, either in the cohort definitions or inside the pathway analysis. The sunburst legend and path table use the names exactly.

### 2.3 Settings

| Setting | Value | Rationale |
|---|---|---|
| Combination window | **14 d** | About one chemotherapy cycle. Events overlapping by ≥ 14 d form one combined step (e.g. chemoradiation). |
| Minimum cell count | **5** (or site policy) | Privacy: paths with fewer patients are suppressed. |
| Max path length | **5** | Covers neoadjuvant → surgery → adjuvant → 1L → 2L. |
| Allow repeats | **Off** | Back-to-back restarts of the same treatment count as one step. |

---

## 3. How a pathway is built

![How Cohort Pathways combines the cohorts](figures/fig6_pathway_example.png)

For each patient in the target cohort, ATLAS:

1. **Keeps** event cohort records whose start date falls inside the target window (diagnosis → end of observation).
2. **Sorts** them by start date.
3. **Combines** events overlapping by at least the combination window into one step (e.g. "Gem/nab-P + Radiation").
4. **Collapses** consecutive repeats of the same step (repeats off).
5. **Truncates** at the max path length (5 steps).
6. **Counts** identical paths across patients; counts below the minimum cell count are hidden.

**Line of therapy:** there is no line-of-therapy field in OMOP. The order of distinct regimens in the path defines it: first regimen = 1L, next different regimen = 2L. In S01, chemotherapy **before** the Resection step is neoadjuvant and chemotherapy right **after** it is adjuvant.

---

## 4. Expected pathways (one timeline per pathway)

These are **illustrations of expected pathways**, not results. The pathways that actually occur, and their frequencies, come from the ATLAS output (§6).

| ID | Stratum | Path (as shown in sunburst) | Clinical scenario |
|---|---|---|---|
| A1 | S02 | *(no event)* | Untreated / best supportive care |
| A2 | S02 | FOLFIRINOX → Gem/nab-P | Fit patient, advanced disease, 1L → 2L |
| A3 | S02 | Gem/nab-P → nal-IRI+5FU | Less fit patient, 1L → 2L |
| A4 | S02 | Gem mono | Frail patient, single line |
| A5 | S02 | FOLFIRINOX → Radiation | Locally advanced, induction chemo then consolidation |
| B1 | S01 | Resection → Gem+Cape | Upfront surgery, adjuvant chemo |
| B2 | S01 | FOLFIRINOX → Resection → Gem+Cape | Neoadjuvant, surgery, adjuvant |
| B3 | S01 | Resection → Gem+Cape → Gem/nab-P → nal-IRI+5FU | Resected, then recurrence (1L, 2L) |

### 4.1 Never resected (S02)

#### A1: No treatment
![Pathway A1](figures/figA1_untreated.png)

#### A2: FOLFIRINOX → Gem/nab-P
![Pathway A2](figures/figA2_folfirinox_gemnabp.png)

#### A3: Gem/nab-P → nal-IRI + 5-FU
![Pathway A3](figures/figA3_gemnabp_nalIRI.png)

#### A4: Gemcitabine monotherapy
![Pathway A4](figures/figA4_gem_mono.png)

#### A5: FOLFIRINOX → Radiation
![Pathway A5](figures/figA5_chemo_radiation.png)

### 4.2 Ever resected (S01)

#### B1: Resection → Gem + capecitabine
![Pathway B1](figures/figB1_upfront_surgery.png)

#### B2: FOLFIRINOX → Resection → Gem + capecitabine
![Pathway B2](figures/figB2_neoadjuvant.png)

#### B3: Resection → Gem + capecitabine → Gem/nab-P → nal-IRI + 5-FU
![Pathway B3](figures/figB3_recurrence.png)

---

## 5. Running the analysis in ATLAS

1. **Generate all 14 cohorts** (T01 in `PhenotypeDefinitions/`, the rest in `CohortDefinitions/`) on the data source (Pathways reads cohorts that are already generated).
2. **Pathways → New Pathway Analysis.** Name: *PDAC treatment pathways: resected vs never-resected*.
3. **Target cohorts → Import:** S01, S02.
4. **Event cohorts → Import:** R01–R09, E09, E10; rename them to the short labels (§2.2).
5. **Settings:** combination window 14, minimum cell count 5, max path length 5, allow repeats off. **Save.**
6. **Executions → Generate** on the data source.
7. **Open results:** switch between S01 and S02 with the target selector; review the sunburst and the path table.
8. **Network sharing:** Utilities → Export the design JSON. Check whether it embeds the cohort definitions or only references cohort IDs. If it only references IDs, sites must import and generate the 14 cohort JSONs first.

---

## 6. Results templates

### 6.1 Treatment receipt by stratum

| Treatment (any position in path) | S01 Ever resected n (%) | S02 Never resected n (%) |
|---|---:|---:|
| Any treatment | | |
| FOLFIRINOX | | |
| NALIRIFOX | | |
| Gem/nab-P | | |
| Gem mono | | |
| Gem+Cape | | |
| FOLFOX | | |
| nal-IRI+5FU | | |
| FOLFIRI | | |
| Gem+Cis | | |
| Radiation | | |
| Resection | 2,093 (100%) | n/a |
| No treatment | | |

### 6.2 First treatment after diagnosis (inner ring)

| First step | S01 n (%) | S02 n (%) |
|---|---:|---:|
| | | |
| | | |
| | | |

### 6.3 Top pathways per stratum

| Rank | S01 path | n (%) | S02 path | n (%) |
|---:|---|---:|---|---:|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

### 6.4 Perioperative pattern (S01)

| Pattern (from S01 paths) | n (%) |
|---|---:|
| Resection first → adjuvant chemo | |
| Resection first → no chemo after | |
| Neoadjuvant chemo → Resection → adjuvant chemo | |
| Neoadjuvant chemo → Resection → no chemo after | |

### 6.5 Line-of-therapy progression (S02)

| Measure | n (%) |
|---|---:|
| ≥ 1 regimen (reached 1L) | |
| ≥ 2 distinct regimens (reached 2L) | |
| ≥ 3 distinct regimens (reached 3L) | |

---

## 7. Interpretation guide

| What you see | How to read it |
|---|---|
| Large "no event" share in S02 | Untreated patients, care outside the database, or early death (death is often unrecorded in OMOP) |
| "Gem/nab-P + Gem mono" combined step | Nab-paclitaxel dropped while gemcitabine continued (de-escalation), not two regimens |
| "FOLFIRINOX + FOLFOX" combined step | Irinotecan dropped while oxaliplatin continued (de-escalation) |
| "X + Radiation" combined step | Chemotherapy and radiation overlapping by ≥ 14 d (chemoradiation) |
| Resection as first step in S01 | Upfront surgery; the diagnosis is often coded at or just before surgery |
| Chemo → Resection in S01 | Neoadjuvant therapy |
| Gem mono dominant as first step in S02 | Check for missing paclitaxel / 5-FU records before treating as real practice |
| NALIRIFOX absent | Expected at this site: < 5 patients database-wide (suppressed) |

---

## 8. Sensitivity analyses

Each is a **copy** of the main analysis (Utilities → Copy) with one change:

| Analysis | Change | Purpose |
|---|---|---|
| SA1 | Combination window 30 d | Robustness of combined steps |
| SA2 | Allow repeats on | Visualize treatment restarts |
| SA3 | Max path length 10 | Longer treatment histories |

---

## 9. Limitations

- **Strata use post-index information.** Resection status is known only later, so the comparison is descriptive only; no outcome comparisons between S01 and S02.
- **Regimens are inferred** from drugs given together; dose changes and dropped drugs can create combined steps.
- **Incomplete death data** inflates the "no event" share and shortens observed paths.
- **Radiation and oral drugs** (capecitabine) may be under-captured where billing or pharmacy data are missing.
- **Single-site results** may not generalize; the network study pools sites with the same design.
