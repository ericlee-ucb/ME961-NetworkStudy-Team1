Treatment Pathways in Newly Diagnosed Pancreatic Cancer: Resected vs. Never-Resected
=============

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

- Analytics use case(s): **Characterization**
- Study type: **Clinical Application**
- Tags: **Oncology, Pancreatic cancer, PDAC, Treatment pathways, Chemotherapy, Pancreatectomy, Radiation**
- Study lead: **Eric Lee**
- Study team: **Eric Lee, Elena Tsai, Jiajun Wu, Zoli Grace Smith (ME961 Network Study Team 1, Johns Hopkins University)**
- Study lead forums tag: **[[ericl.2026]](https://forums.ohdsi.org/u/ericl.2026)**
- Study start date: **December 1, 2026**
- Study end date: **-**
- Protocol: **[Protocol](Documents/Protocol.Rmd)**
- Supporting documents: **[Clinical background](Documents/ClinicalBackground.md), [Pathway analysis plan](Documents/PathwayAnalysis.md)**
- Phenotype Development: **[PhenotypeDefinitions](PhenotypeDefinitions)**
- Phenotype Evaluation: **ATLAS cohort generation and inclusion-rule attrition on the course OMOP CDM (T01 = 7,986 people; S01 + S02 = 2,093 + 5,893 = T01; resected share 26.2%)**
- Study Analysis Package: **ATLAS Cohort Pathways design (to be exported)**
- Data Partners: **Course OMOP CDM instance (single site)**
- Publications: **-**
- Results explorer: **-**

Among adults newly diagnosed with pancreatic cancer, this study describes which treatments patients receive and in what order, from diagnosis through end of observation, stratified by ever-resected vs. never-resected. Treatments are drawn from nine chemotherapy regimens used in the adjuvant, neoadjuvant, first- and second-line settings (FOLFIRINOX, NALIRIFOX, gemcitabine/nab-paclitaxel, gemcitabine monotherapy, gemcitabine + capecitabine, FOLFOX, liposomal irinotecan + 5-FU, FOLFIRI, gemcitabine + cisplatin), pancreatectomy and radiation. Existing real-world studies look at either chemotherapy sequences in metastatic disease or registry-level surgery and radiation rates, usually in a single data source. This study combines all three treatment types in one standardized, OMOP-based pathway analysis that can be run across a network.

## Study Progress

| Study Attribute | Value |
| ------- | ----------- |
| IRB materials sufficient for review | No |
| Cohort definition available | Yes |
| Data partner recruitment status | Not Ready |
| Deadline for adding new data partners | TBD |
| Protocol building team recruitment status | Closed |
| Deadline for adding new protocol building team members | TBD |
| Manuscript preparation team recruitment status | Not Ready |
| Deadline for adding new manuscript preparation team members | TBD |

## Research Question

> Among adults newly diagnosed with pancreatic cancer (T), which treatments do they receive, chosen from chemotherapy regimens, surgical resection and radiation (events), and in what order, from diagnosis through end of observation (TAR)? Results are stratified by ever-resected vs. never-resected.

| Element | Definition |
|---|---|
| Target (T) | First-ever pancreatic cancer diagnosis, 2014-01-01 to 2025-09-01, age ≥ 18 |
| Strata | S01 ever-resected / S02 never-resected (pancreatectomy at any time on or after diagnosis) |
| Events | R01–R09 chemotherapy regimens, E09 pancreatectomy, E10 radiation |
| Time at risk | Diagnosis (index) → end of observation |
| Line of therapy | Order in the pathway: first regimen = 1L, next distinct regimen = 2L (in S01, after the adjuvant step) |

**Secondary questions:**

1. What share of patients receive no treatment?
2. What is the first treatment after diagnosis, and which regimen follows which?
3. Among resected patients, how many receive chemotherapy before surgery vs. surgery first, and how many receive chemotherapy after surgery?
4. How often is NALIRIFOX (approved 2024) used relative to FOLFIRINOX?

## Cohort Definitions

![Target cohort and strata](Documents/figures/fig0_target_strata.png)

| Cohort | File | Description |
|---|---|---|
| **T01** New pancreatic cancer | [PhenotypeDefinitions/T01_new_pancreatic_cancer.json](PhenotypeDefinitions/T01_new_pancreatic_cancer.json) | First-ever diagnosis 2014-01-01 to 2025-09-01; age ≥ 18; no other malignancy in [−3 y, −31 d]; no antineoplastic drug in [−180, −1] d |
| **S01** Ever resected | [CohortDefinitions/S01_ever_resected.json](CohortDefinitions/S01_ever_resected.json) | T01 + ≥ 1 pancreatectomy on or after diagnosis |
| **S02** Never resected | [CohortDefinitions/S02_never_resected.json](CohortDefinitions/S02_never_resected.json) | T01 + no pancreatectomy on or after diagnosis |
| **R01–R09** Regimens | [CohortDefinitions](CohortDefinitions) | Anchor drug + required companion drugs ±7 d (capecitabine in R05: ±21 d); excluded drugs ±14–21 d; exit at end of anchor-drug era (30 d gap) |
| **E09** Pancreatectomy | [CohortDefinitions/E09_pancreatectomy.json](CohortDefinitions/E09_pancreatectomy.json) | SNOMED, CPT4 48140, 48145, 48146, 48150, 48152–48155 and ICD-9/10 procedure codes |
| **E10** Radiation | [CohortDefinitions/E10_radiation.json](CohortDefinitions/E10_radiation.json) | Radiotherapy procedures (conventional radiation and SBRT); fractions within 30 days merged into one course |

Full definitions and concept sets are in [PhenotypeDefinitions/README.md](PhenotypeDefinitions/README.md) and [CohortDefinitions/README.md](CohortDefinitions/README.md).

## Analysis Specifications

ATLAS **Cohort Pathways**:

| Setting | Value |
|---|---|
| Target cohorts | S01, S02 |
| Event cohorts | R01–R09, E09, E10 |
| Combination window | 14 d |
| Minimum cell count | 5 |
| Max path length | 5 |
| Allow repeats | No |

**Outputs:**

- sunburst plots and path-frequency tables per stratum
- share of patients receiving each treatment
- first treatment after diagnosis
- perioperative patterns in S01 (neoadjuvant vs. upfront surgery, adjuvant therapy)
- share reaching 2L and 3L in S02
- baseline characteristics of T01, S01 and S02 (ATLAS Characterization)

Example of how cohorts combine into a pathway:

![Pathway example](Documents/figures/fig6_pathway_example.png)

## HADES Packages

- ATLAS / WebAPI (cohort definitions, Characterization, Cohort Pathways)
- Protocol rendering: `CirceR`, `SqlRender` (cohort definition text in the appendix)
- Optional for network execution without ATLAS: `CohortGenerator`, `TreatmentPatterns`, `CohortDiagnostics`

## Study Sites

| Site | Status |
|---|---|
| Course OMOP CDM instance | Running analysis: cohorts generated 2026-12-08 (T01 = 7,986; S01 = 2,093; S02 = 5,893); pathway analysis pending |
