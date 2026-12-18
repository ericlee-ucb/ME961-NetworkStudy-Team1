# Phenotype Definitions

ATLAS (Circe) cohort definition JSON files for the **disease phenotype**: newly diagnosed pancreatic cancer. To import one: ATLAS → Cohort Definitions → New → Export → JSON → paste → Reload → Save.

| File | Role | Definition |
|---|---|---|
| `T01_new_pancreatic_cancer.json` | **Target phenotype (primary)** | First-ever pancreatic cancer diagnosis between 2014-01-01 and 2025-09-01; age ≥ 18; no other malignancy in [−1095, −31] d; no antineoplastic drug (ATC L01, excl. methotrexate) in [−180, −1] d; no minimum prior observation. Exit: end of observation. |

## Generation counts (course OMOP CDM, 2026-12-08)

| Cohort | People | Records |
|---|---:|---:|
| T01 New pancreatic cancer | 7,986 | 7,986 |
| S01 Ever resected | 2,093 | 2,093 |
| S02 Never resected | 5,893 | 5,893 |

S01 + S02 = T01 (consistency check passed); resected share = 26.2%.

## Concept sets

| Concept set | Contents (OMOP concept_id) |
|---|---|
| Pancreatic cancer (primary) | Malignant tumor of pancreas (4180793) + descendants; **excluding** Secondary malignant neoplastic disease (432851) + descendants |
| Other malignancy | Malignant neoplastic disease (443392) + descendants; excluding pancreas (4180793), secondary (432851), basal cell (4112752) and squamous cell (4111921) carcinoma of skin |
| Antineoplastic agents (washout) | ATC "ANTINEOPLASTIC AGENTS" L01 (21601387) + descendants; excluding methotrexate (1305058) + descendants |

## Design notes

- **Index date** = diagnosis date, so untreated and surgery-first patients stay in the cohort.
- **Other-malignancy window** [−3 y, −31 d]: survivors of remote cancers are kept, and diagnostic work-up codes recorded in the 30 d before the pancreatic code (liver lesion, bile duct, unknown primary) are ignored.
- **No minimum prior observation**, which keeps referred and newly enrolled patients. The 180-d antineoplastic washout replaces it as the check for newly treated patients (approach adapted from the OHDSI metastatic bladder cancer characterization protocol).
- **Methotrexate** is excluded from the washout because of its common non-cancer use (rheumatoid arthritis, psoriasis).
- **Identification ends 2025-09-01** so every patient has ≥ 6 months of potential follow-up (data extend to about 2026-03).
- Concept IDs come from the OHDSI PhenotypeLibrary and athena.ohdsi.org (verified 2026-12).
