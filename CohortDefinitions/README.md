# Cohort Definitions

ATLAS (Circe) cohort definition JSON files used by the **Cohort Pathways** analysis. The target phenotype (T01) is in [`../PhenotypeDefinitions`](../PhenotypeDefinitions).

## Import order

1. `../PhenotypeDefinitions/T01_new_pancreatic_cancer.json`
2. Strata: `S01`, `S02`
3. Events: `R01`–`R09`, `E09`, `E10`

That is 14 cohorts in total. Generate all of them on each data source before running the pathway analysis.

## Strata (pathway target cohorts)

| File | Definition | Exit |
|---|---|---|
| `S01_ever_resected.json` | T01 + ≥ 1 pancreatectomy on or after diagnosis | End of observation |
| `S02_never_resected.json` | T01 + no pancreatectomy on or after diagnosis | End of observation |

S01 + S02 = T01. The strata use post-index information (resection status), which is acceptable for descriptive characterization but does not support outcome comparisons.

## Event cohorts: regimens

Each is generated database-wide (all events). Cohort Pathways keeps only the events that fall inside the S01/S02 cohort periods.

| File | Pathway label | Anchor drug | Requires (±7 d unless stated) | Excludes | Exit |
|---|---|---|---|---|---|
| `R01_FOLFIRINOX.json` | FOLFIRINOX | oxaliplatin | conventional irinotecan + 5-FU | nal-IRI ±14 d | anchor-drug era (30 d gap) |
| `R02_NALIRIFOX.json` | NALIRIFOX | oxaliplatin | nal-IRI + 5-FU | none | " |
| `R03_gem_nabpaclitaxel.json` | Gem/nab-P | gemcitabine | paclitaxel | none | " |
| `R04_gem_monotherapy.json` | Gem mono | gemcitabine | none | paclitaxel, capecitabine, cisplatin, oxaliplatin, irinotecan (either type) ±21 d | " |
| `R05_gem_capecitabine.json` | Gem+Cape | gemcitabine | capecitabine ±21 d | paclitaxel ±14 d | " |
| `R06_FOLFOX.json` | FOLFOX | oxaliplatin | 5-FU | irinotecan (either type) ±14 d | " |
| `R07_nalIRI_5FU.json` | nal-IRI+5FU | nal-IRI | 5-FU | oxaliplatin ±14 d | " |
| `R08_FOLFIRI.json` | FOLFIRI | conventional irinotecan | 5-FU | oxaliplatin, nal-IRI ±14 d | " |
| `R09_gem_cisplatin.json` | Gem+Cis | gemcitabine | cisplatin | paclitaxel ±14 d | " |

## Event cohorts: procedures

| File | Pathway label | Definition | Exit |
|---|---|---|---|
| `E09_pancreatectomy.json` | Resection | SNOMED Pancreatectomy (4141456) + descendants; CPT4 48140, 48145, 48146, 48150, 48152–48155; ICD-10-PCS 0FBG0ZZ/0FBG4ZZ/0FTG0ZZ/0FTG4ZZ; ICD-9-Proc 52.51–52.53, 52.59, 52.6, 52.7 | index + 1 d |
| `E10_radiation.json` | Radiation | Radiotherapy (4029715) + descendants; CPT4 77385–77387, 77402, 77407, 77412, 77373, 77435, 77427 | index + 1 d; fractions merged with a 30-d era pad |

## Drug concept sets

RxNorm ingredients + descendants:

| Drug | concept_id |
|---|---|
| fluorouracil | 955632 |
| oxaliplatin | 1318011 |
| irinotecan | 1367268 (conventional = this **minus** liposomal products) |
| irinotecan liposome (nal-IRI, Onivyde) | 35603069, 35603076, 42656229 |
| gemcitabine | 1314924 |
| paclitaxel (incl. nab-paclitaxel) | 1378382 |
| capecitabine | 1337620 |
| cisplatin | 1397599 |
