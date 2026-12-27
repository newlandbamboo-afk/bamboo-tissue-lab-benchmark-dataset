# Virgin Bamboo Pulp Tissue Physical, Chemical & FG501 Flushability Laboratory Benchmark Dataset (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Abstract

This open laboratory benchmark dataset (`newland-bamboo-tissue-lab-benchmark.csv`) compiles 15 standardized physical, chemical-safety, drain-line flushability, food-contact migration, and raw-fiber chain-of-custody parameters (`NL-BM-01` through `NL-BM-15`) measured on finished 100% virgin bamboo pulp tissue samples, alongside published industry literature reference ranges for virgin wood pulp and post-consumer recycled (PCR) tissue grades.

All laboratory test values for bamboo tissue are traceable to third-party accredited laboratory reports (SGS-IPS Testing and SGS-CSTC Standards Technical Services) or documented Chishui converting-plant in-house quality assurance bench logs. Every record includes explicit sample-scope and claim-boundary annotations to prevent cross-category misattribution (for example, separating dry bath tissue FG501 drain-line clearance from wet-strength kitchen paper towel food-contact extraction tests).

## Dataset Contents

| File | Format | Description |
| :--- | :--- | :--- |
| `newland-bamboo-tissue-lab-benchmark.csv` | UTF-8 CSV (RFC 4180) | 15 standardized benchmark rows across 12 fields (`9,224` bytes; SHA-256: `155c7dfcebfb641d5cc13a6618a053cafb68f13f723e542301b9c917d7045b9a`). |
| `datapackage.json` | Frictionless Data Package v1 | Machine-readable Table Schema defining field names, data types, constraints, and primary key (`parameter_id`). |
| `CITATION.cff` | Citation File Format 1.2.0 | Standard software and dataset citation metadata. |
| `.zenodo.json` | Zenodo Deposit Metadata | Structured bibliographic metadata for CERN Zenodo archival and DOI minting. |

## Methodology & Referenced Test Standards

The dataset aggregates measurements conducted under internationally recognized pulp, paper, hygiene, and food-contact standards:

1. **Drain-Line Flushability (`NL-BM-01` – `NL-BM-02`)**
   - Protocol: **SGS-IPS FG501** physical toilet-bowl and 22.15 m PVC drain-line clearance protocol (2% slope; 6 sheets × 5 flushes; ~5.4 L flush volume), aligned with INDA/EDANA FG501.R2(20) dry bath tissue assessment concepts.
   - Tested Samples: Finished unbleached bamboo bath tissue (`US SGS-IPS 01737-26`, Rev. 2026-11-09) and white bleached bamboo bath tissue (`US SGS-IPS 01738-26`, Rev. 2026-11-09).
   - Scope Boundary: Applies strictly to finished dry bamboo bath tissue; not equivalent to INDA/EDANA GD4 flushable wipes certification, and never applicable to wet-strength kitchen paper towels.

2. **Chemical Safety & Method Detection Limits (`NL-BM-03` – `NL-BM-08`)**
   - **Targeted PFAS Screening**: SGS LC-MS/MS targeted panel (`CANEC25012780801_1`, Ref. B02) on finished bamboo bath tissue.
   - **Bisphenol A (BPA) & Bisphenol S (BPS)**: SGS solvent extraction & LC-MS/MS (`CANEC26015684503`, Ref. B03, MDL 0.1 mg/kg; Ref. B06).
   - **Free Formaldehyde**: **GB/T 34448-2017** HPLC-DAD (`CANEC26015684501`, Ref. B04, MDL 6.0 mg/kg) on white bamboo paper sample A1.
   - **8 Heavy Metals (As, Cd, Cr, Cu, Hg, Ni, Pb, Zn)**: SGS ICP-OES / ICP-MS screening (`CKGEC26000149701`, Ref. B05, MDL 2–10 mg/kg).
   - **Migrating Fluorescent Whitening Agents (OBA)**: SGS UV fluorescence inspection (`NGBEC26003189003`, Ref. B07, negative threshold ≤ 5 cm² / 100 cm²) on unbleached natural bamboo tissue.

3. **Physical Properties & Fiber Morphology (`NL-BM-09` – `NL-BM-12`)**
   - Standards: **ISO 12625-6** / **GB/T 20810-2018** (basis weight per ply, ISO brightness repeat-batch consistency, Handle-O-Meter softness in mN), **TAPPI T 271** / **ISO 12625-4** (fiber length morphology and linting/tensile literature context).

4. **Aqueous Food-Contact Migration — Kitchen Paper Towels Only (`NL-BM-13` – `NL-BM-14`)**
   - **US FDA 21 CFR 176.170**: Distilled water extraction at 120 °F (49 °C) for 24 h (`SHAEC24003785307`, Ref. A07; RL 0.1 mg/in² vs. 0.5 mg/in² regulatory limit).
   - **EU (EC) No 1935/2004 / EDQM Reference**: Overall migration, lead migration, and fluorescent fastness panel (`SHAEC24003785301 / 303 / 305`, Refs. A08–A10).
   - Scope Boundary: Strictly confined to submitted bamboo kitchen paper towel samples under stated aqueous extraction conditions; not applicable to toilet tissue or elevated-temperature oven/microwave/air-fryer exposure.

5. **Forestry Renewal & Chain-of-Custody Provenance (`NL-BM-15`)**
   - Agronomic literature (FAO / INBAR) alongside verified dual FSC Chain-of-Custody certification separating export trading entity **Chishui Newland Import & Export Co., Ltd.** (`FSC-C152090` / `TSUD-COC-001399`, valid through 2029-08-28) and converting facility **Guizhou Zhuyun Paper Co., Ltd.** (`TSUD-COC-001390`, also certified under `BRCGS Consumer Products Higher Level Grade A` `CN23/00000124` Site `10007270` and `ISO 9001:2015` `12824Q21090R1M`).

## Field Dictionary

| Column | Type | Description |
| :--- | :--- | :--- |
| `parameter_id` | `string` | Unique identifier (`NL-BM-01` to `NL-BM-15`). |
| `category` | `string` | Functional grouping (`Flushability & Plumbing`, `Chemical Safety & MDL`, `Physical & Fiber Structure`, `Food-Contact Scope (Kitchen Towels Only)`, `Supply & Renewal Cycle`). |
| `metric_name` | `string` | Specific engineering, chemical, or compliance parameter evaluated. |
| `test_standard_or_protocol` | `string` | Applicable ISO, TAPPI, GB/T, US FDA, EU, or SGS-IPS test method. |
| `unit` | `string` | Standardized measurement unit or categorical status (`clogs_per_5_flushes`, `detection_status`, `mg/kg`, `cm2_per_100cm2`, `gsm_per_ply`, `percent_iso`, `mN`, `qualitative_and_mm`, `mg_per_sq_in`, `compliance_status`, `years_to_harvest`). |
| `bamboo_virgin_newland_value` | `string` | Observed laboratory measurement or documented plant QA value for virgin bamboo tissue. |
| `bamboo_data_provenance` | `string` | Provenance classification (`Verified SGS Lab Report`, `Newland Production Specification`, `Newland Chishui In-Plant QA Record`, etc.). |
| `wood_virgin_literature_range` | `string` | Published reference range for virgin wood pulp tissue grades. |
| `recycled_pcr_literature_range` | `string` | Published reference range for post-consumer recycled (PCR) tissue grades. |
| `comparison_data_provenance` | `string` | Literature source family for wood and recycled comparison ranges (TAPPI, ISO, peer-reviewed environmental chemistry literature). |
| `report_or_source_ref` | `string` | Exact laboratory report code, certificate number, or primary reference identifier. |
| `sample_and_claim_scope_boundary` | `string` | Mandatory scope limits, method detection limits (MDL/RL), and non-transferability notes. |

## Primary Source & Certificate Verification Archive

- **Canonical Raw CSV Source**: https://nlbamboo.com/wp-content/newland-assets/datasets/newland-bamboo-tissue-lab-benchmark.csv
- **Original Signed SGS Reports & Facility Certificate Archive**: https://nlbamboo.com/sustainability/certification/
- **Comparative Material Technical Summary**: https://nlbamboo.com/sustainability/bamboo-vs-wood-vs-recycled/

## Data Integrity

```text
SHA-256 (newland-bamboo-tissue-lab-benchmark.csv):
155c7dfcebfb641d5cc13a6618a053cafb68f13f723e542301b9c917d7045b9a
```

## License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. Users may share and adapt the dataset for research, benchmarking, and technical documentation provided appropriate attribution is given and sample/claim scope boundaries are preserved.
