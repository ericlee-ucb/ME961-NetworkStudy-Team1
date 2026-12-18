# Clinical Background: Pancreatic Cancer Treatment

## 1. The disease

- About 90% of pancreatic cancers are **pancreatic ductal adenocarcinoma (PDAC)**. Pancreatic neuroendocrine tumors (PNETs) are a different disease with different treatment.
- Prognosis is poor: 5-year survival is in the low teens percent. Most patients are diagnosed late, and even after surgery the cancer usually comes back.
- **Surgery is the only potential cure. Chemotherapy is used in every stage.** Radiation is a secondary option, and its benefit is debated.
- Staging in practice comes down to **resectability**: how much the tumor touches nearby blood vessels, namely the superior mesenteric artery (SMA), the celiac axis, and the portal and superior mesenteric veins (PV/SMV). More arterial involvement means less resectable.

## 2. Treatment by resectability

```mermaid
flowchart TD
    A[Diagnosis] --> B[CT staging: resectable?]
    B --> C[Resectable<br/>~15-20%]
    B --> D[Borderline<br/>limited vessel contact]
    B --> E[Locally advanced<br/>vessels encased]
    B --> F[Metastatic<br/>~50% at diagnosis]
    C --> C1[Surgery first<br/>then adjuvant chemo]
    D --> D1[Chemo first ± RT<br/>then surgery]
    E --> E1[Chemo ± RT<br/>surgery if responds]
    F --> F1[1L then 2L chemo<br/>palliative intent]
```

Resectable and borderline disease are potentially curable. Locally advanced and metastatic disease are usually incurable.

## 3. Surgery

| Procedure | Indication | CPT codes |
|---|---|---|
| **Whipple** (pancreaticoduodenectomy) | Tumor in the head of the pancreas (most common) | 48150, 48152, 48153, 48154 |
| **Distal pancreatectomy** (± splenectomy) | Tumor in the body or tail | 48140, 48145, 48146 |
| **Total pancreatectomy** | Tumor throughout the pancreas | 48155 |

Recovery is long, and a substantial share of patients never start chemotherapy after surgery.

## 4. The drugs

| Drug | Class / mechanism | Signature toxicity |
|---|---|---|
| 5-FU (fluorouracil) | Antimetabolite; blocks thymidylate synthase | Mouth sores, diarrhea, low blood counts |
| Leucovorin | Not chemo itself; boosts the effect of 5-FU | none of note |
| Capecitabine | Oral pill form of 5-FU | Hand-foot syndrome |
| Oxaliplatin | Platinum drug; crosslinks DNA | Nerve damage (cumulative) |
| Irinotecan | Topoisomerase-I inhibitor | Diarrhea; dosing affected by the UGT1A1 gene |
| Liposomal irinotecan (nal-IRI, Onivyde) | Irinotecan packaged in liposomes so it stays in the body longer | Diarrhea, low white counts |
| Gemcitabine | Nucleoside analog | Low blood counts; fairly well tolerated |
| Nab-paclitaxel (Abraxane) | Taxane bound to albumin; stabilizes microtubules | Nerve damage, low blood counts |
| Cisplatin | Platinum drug | Kidney damage, nausea |
| Olaparib | PARP inhibitor (oral) | Anemia, fatigue |

## 5. Regimens (drug combinations)

| Regimen | Components | Schedule | Typical patient |
|---|---|---|---|
| **FOLFIRINOX / mFOLFIRINOX** | FOL (leucovorin) + F (5-FU) + IRIN (irinotecan) + OX (oxaliplatin); "modified" drops the 5-FU bolus (not distinguishable in OMOP: both map to R01) | Every 2 weeks | Younger, fit |
| **NALIRIFOX** | Liposomal irinotecan + 5-FU/leucovorin + oxaliplatin (oxaliplatin 60 vs 85 mg/m² in FOLFIRINOX; liposomal irinotecan 50 mg/m²); FDA-approved for 1L metastatic disease Feb 2024 | Every 2 weeks | Fit |
| **Gem/nab-P** | Gemcitabine + nab-paclitaxel | Days 1, 8, 15 of a 28-day cycle | Older or less fit |
| **Gemcitabine mono** | Gemcitabine | Weekly | Frail |
| **Gem + capecitabine** | Gemcitabine + capecitabine | 28-day cycles | After surgery |
| **Gem + cisplatin** | Gemcitabine + cisplatin | 21-day cycles | BRCA/PALB2 carriers |
| **FOLFOX / FOLFIRI** | 5-FU/leucovorin + oxaliplatin, or + irinotecan | Every 2 weeks | Mostly 2L |
| **nal-IRI + 5-FU/LV** | Liposomal irinotecan + 5-FU/leucovorin | Every 2 weeks | Standard 2L after a gemcitabine-based 1L |

## 6. Lines of therapy in metastatic disease

- **The rule is to switch backbones when the cancer progresses.** A 5-FU-based first line is followed by a gemcitabine-based second line, and the reverse.
  - FOLFIRINOX / NALIRIFOX → gem/nab-P
  - gem/nab-P → nal-IRI + 5-FU/LV, or FOLFOX
- **Many patients never reach second line.** They die or become too sick first, so in real-world data a minority of treated patients get a second line.
- **Biomarker-driven exceptions** apply to a few percent of patients:
  - BRCA or PALB2 mutation → platinum-based chemo, then olaparib maintenance
  - MSI-high tumors → pembrolizumab
  - KRAS G12C mutation → sotorasib or adagrasib
  - NTRK fusion → larotrectinib
  - Broader RAS inhibitors are in late-stage trials.

## 7. Treatment around surgery, and radiation

- **Adjuvant** (after surgery), about 6 months: mFOLFIRINOX for fit patients; otherwise gem + capecitabine or gemcitabine alone.
- **Neoadjuvant** (before surgery): FOLFIRINOX or gem/nab-P, sometimes followed by chemoradiation. This is increasingly used for borderline tumors.
- **Radiation** comes in two forms:
  - conventional chemoradiation: about 5.5 weeks, with capecitabine or 5-FU as a radiation sensitizer
  - SBRT: 5 high-dose sessions

  It is used mainly for borderline and locally advanced disease, and for pain relief.

## 8. FOLFIRINOX vs. NALIRIFOX

- **FOLFIRINOX vs. gem/nab-P is crowded and confounded.** Fitter patients tend to get FOLFIRINOX, and trial network meta-analyses already exist.
- **FOLFIRINOX vs. NALIRIFOX compares more similar patients** (both three-drug regimens for fit patients), and there is no head-to-head randomized trial. Existing evidence is indirect: sponsor-funded external-control analyses (Flatiron vs. NAPOLI-3) and small real-world series.
- **Why it is deferred:**
  - NALIRIFOX was approved in Feb 2024, and OMOP data lag, so there are few exposed patients with short follow-up.
  - Both arms would need to start in 2024 or later to make treatment eras comparable.
  - Liposomal irinotecan has to be coded separately from conventional irinotecan.
  - It is a comparative-effectiveness design, not characterization.
- **Plan:** include NALIRIFOX as its own event in the pathways, and use its counts as a feasibility check for a follow-up study.

## 9. What this means for the OMOP / ATLAS build

1. **Regimens don't exist in the raw data.** OMOP stores single drug exposures. A regimen is inferred from drugs given together (within ±7 days; ±21 days for gemcitabine with capecitabine).
2. **Exclusion rules separate overlapping regimens.** 5-FU + oxaliplatin is FOLFOX only when no irinotecan is given nearby, so the FOLFOX cohort excludes irinotecan of either type within ±14 days; other regimens use the same approach.
3. **Liposomal vs. conventional irinotecan** is the only ingredient-level difference between NALIRIFOX and FOLFIRINOX, so the concept sets must separate them.
4. **Leucovorin isn't specific.** It's also given with methotrexate, so it is not used to identify a regimen.
5. **Capecitabine and olaparib are pills**, so they appear as pharmacy dispensings, not infusion records. Coverage varies by database.
6. **The same regimen can mean different things.** FOLFIRINOX can be neoadjuvant, adjuvant, or 1L metastatic. Only its timing relative to surgery distinguishes them, which is why the pathway order relative to the Resection step is used.
7. **Gem + capecitabine after a Whipple is adjuvant therapy**, not a second line.
8. **Stage is rarely captured in OMOP.** Ever-resected vs. never-resected is used as a practical stand-in for disease extent.
9. **Nab-paclitaxel shares its ingredient with paclitaxel.** The concept set uses paclitaxel (1378382) and its descendants, so Gem/nab-P also captures the rare gemcitabine + conventional paclitaxel combination.
