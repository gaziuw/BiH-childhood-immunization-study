# LLM-Assisted Data Extraction, Quality Assessment & Phase 1 Surveillance Data: Childhood Immunization in Bosnia and Herzegovina (2005–2025)

This repository archives the full Large Language Model (LLM) system prompts, KoboToolbox variable mappings, database search strings, quality appraisal protocols, reporting checklists (PRISMA 2020 and PRISMA-trAIce), LLM provenance hyperparameters, and Phase 1 immunization coverage and outbreak datasets supporting the manuscript **"A mixed-methods study of childhood immunization coverage, outbreaks, and reported barriers in Bosnia and Herzegovina."** The study triangulated 2005–2025 administrative immunization and disease surveillance data from the Federation of Bosnia and Herzegovina (FBiH) and Republika Srpska (RS) with an AI-assisted rapid systematic review of 91 publications and reports mapped to the World Health Organization's Behavioural and Social Drivers (BeSD) framework for thematic synthesis of secondary constructs.

* **Protocol Registration (OSF):** https://osf.io/325ny
* **Corresponding Author:** Mohammad Gazi Shah Alam, DrGH, MSc, DVM — Research Scientist, University of Washington School of Pharmacy
* **KoboToolbox Form Version:** `bih_besd_scoping_v1` (Form ID / `id_string`: `enter_covidence_id`, Version: `2026101402`, Style: `theme-grid`, Language: English `en`)

---

## Repository Structure & Supporting Information Map

| Supporting Information / Category | File(s) in Repository | Description |
| :--- | :--- | :--- |
| **Documentation** | `README.md`, `LICENSE` | Study overview, Supporting Information index, LLM provenance hyperparameters, execution notes, and CC BY 4.0 license. |
| **S1 Table (Data Ledger)** | `Phase1_All_Tables_and_S1_Provenance.xlsx`<br>`S1_Data_Ledger_Entity_Provenance.csv`<br>`S1_Data_Ledger_Dropout_Sensitivity.csv`<br>`S1_Data_Ledger_National_BiH_Summary.csv`<br>`S1_Data_Ledger_Subnational_Provenance.csv`<br>`S1_Outbreak_LineList.csv` | Master 7-sheet Excel workbook and browser-viewable UTF-8 CSV exports covering entity/subnational coverage provenance, dropout sensitivity, national BiH summaries, and outbreak line-lists (2005–2025). |
| **S2 Table (Data Dictionary)** | `S2_Table_Data_Dictionary.csv` *(update extension if `.xlsx`)* | Variable names, data types, units/coding, operational definitions, and harmonization rules (9 × 5). |
| **S3 Text (Search Strings)** | `S3_Text_Search_Strings_Rapid_Review.md` | Full Boolean search strategies for PubMed, Embase, Web of Science Core Collection, and Google Scholar (2005–2026). |
| **S5 Text (LLM Prompts & Provenance)** | `01_data_extraction_prompt.md`<br>`02_quality_assessment_prompt.md`<br>`llm_provenance_hyperparameters.md`<br>`llm_provenance_hyperparameters.json` | Standardized 6-module KoboToolbox data extraction prompt, three-instrument quality appraisal prompt (**MMAT**, **CASP**, and **Adapted AACODS**), and human/machine-readable LLM hyperparameters. |
| **S6 Checklist (PRISMA 2020)** | `S6_Checklist_PRISMA_2020.md` | Completed PRISMA 2020 reporting checklist with manuscript page and supplementary locations. |
| **S7 Checklist (PRISMA-trAIce)** | `S7_Checklist_PRISMA_trAIce.md` | Completed PRISMA-trAIce checklist documenting transparent reporting of AI tool use in evidence synthesis. |
| **Main Manuscript Tables** | `Table1_Clean.csv`, `Table2_Clean.csv` | Cleaned 21-year coverage/dropout trajectory table (Table 1) and VPD outbreak summary table (Table 2) exported from `Phase1_All_Tables_and_S1_Provenance.xlsx`. |

---

## Phase 1 Surveillance Tables, Data Ledger & Dictionary

Both the original multi-sheet Excel workbook (`Phase1_All_Tables_and_S1_Provenance.xlsx`) and individual UTF-8 CSV exports (`Table1_Clean.csv` through `S1_Outbreak_LineList.csv`, plus `S2_Table_Data_Dictionary`) are provided in the repository root for direct browser inspection and reproducible analysis in R or Python:

| File | Rows × Cols | Contents |
| :--- | :---: | :--- |
| `Table1_Clean.csv` | 20 × 12 | 21-year (2005–2025) routine childhood vaccination coverage and DPT1–DPT3 relative dropout trajectories across FBiH and RS, including period means, years failing target, Annual Percent Change (APC, 95% CI), and p-values. |
| `Table2_Clean.csv` | 15 × 11 | Summary of major vaccine-preventable disease (VPD) outbreaks across FBiH and RS (total and de-duplicated outbreak cases, deaths, age <10 years %, and vaccination status distribution). |
| `S1_Data_Ledger_Entity_Provenance.csv` | 378 × 11 | Annual entity-level coverage provenance (2005–2025) with observed/capped coverage, numerator (`vaccinated_count`), denominator (`planned_count`), source anchors, and provenance flags. |
| `S1_Data_Ledger_Dropout_Sensitivity.csv` | 42 × 18 | Entity-year dropout sensitivity dataset comparing DPT1–DPT3, HepB1–HepB3, and MMR1–MMR2 absolute percentage-point gaps, relative dropout, negative-dropout flags, and denominator differences. |
| `S1_Data_Ledger_National_BiH_Summary.csv` | 189 × 7 | National Bosnia and Herzegovina annual summaries by antigen (entity counts, unweighted entity mean, pooled vaccinated/planned counts, and cohort-weighted coverage %). |
| `S1_Data_Ledger_Subnational_Provenance.csv` | 2,324 × 9 | Subnational (FBiH cantons and RS regional centers) annual coverage provenance records with source anchors and verification flags. |
| `S1_Outbreak_LineList.csv` | 100 × 15 | Granular outbreak line-list detailing jurisdiction, disease, period, subdivision, municipality/locality, setting, raw start/end dates, published cases, hospitalizations, deaths, primary bulletin references, and audit notes. |
| `S2_Table_Data_Dictionary.csv` | 9 × 5 | Variable names, data types, units/coding, operational definitions, and harmonization rules. |

---

## LLM System Provenance & Hyperparameters

### 1. Primary Extraction & Quality Appraisal (Google AI Studio)

LLM-assisted data extraction and methodological quality appraisal runs were executed in Google AI Studio under fixed, low-temperature decoding parameters with 100% Human-in-the-Loop (HITL) verification against primary source texts.

| Parameter | Specification |
| :--- | :--- |
| **Model Name** | Gemini Pro Latest |
| **Model Endpoint / Alias** | `gemini-pro-latest` |
| **Interface / Platform** | Google AI Studio (web-based developer platform and prototyping interface) |
| **Model Engine Release Date** | February 12, 2026 |
| **Knowledge Cutoff** | January 2025 |
| **Temperature** | `0.1` |
| **Top_p (Nucleus Sampling)** | `0.95` |
| **Top_k** | `40` |
| **Output Length (Max Tokens)** | `65,536` |
| **Input Modalities** | Text (Titles/Abstracts) & PDF (Full Texts) |
| **Human Oversight** | 100% Human Verification |

### 2. Cyrillic-Script RS Surveillance Bulletins (Claude AI)

We used the **Claude AI (Opus 5.5)** chat interface for Cyrillic-script epidemiological bulletins published by the Public Health Institute of Republika Srpska (IZJZ RS), keeping platform system settings and hyperparameters at their unmodified defaults with 100% Human-in-the-Loop (HITL) verification against the primary bulletins.

---

## Prompt Provenance & Execution Notes

1. **Google AI Studio System Instructions Setup:** Both `01_data_extraction_prompt.md` and `02_quality_assessment_prompt.md` were deployed directly inside the **System Instructions** pane of Google AI Studio (`gemini-pro-latest`) with source full-text PDFs or titles/abstracts supplied in the user turn. Prior to full-corpus processing, the quality appraisal prompt was piloted on both empirical studies and non-empirical government immunization reports to confirm accurate instrument routing (e.g., routing government reports to Pathway C Adapted AACODS while outputting `888 - Not Applicable` for MMAT and CASP).
2. **KoboToolbox `id_string` vs. Form Title:** In `01_data_extraction_prompt.md`, `enter_covidence_id` is the literal KoboToolbox XLSForm `settings` tab identifier (`id_string`), while `bih_besd_scoping_v1` (version `2026101402`) is the descriptive form title. Choice-list references (`geo_scope`, `setting_ur`, and `antigen_list`) correspond to the categorical option sets defined in items `1.10`, `1.12`, and `2.2.2`, respectively. Minor original prompt wording (e.g., `Specific Vaccien(s)` in item `4.2.8`) is retained verbatim for strict methodological provenance.

---

## Human-in-the-Loop (HITL) Verification & Quality Guardrails

1. **Strict Source Anchoring:** Every extracted epidemiological metric, structural transition event, WHO BeSD barrier/driver, public health intervention, and quality appraisal judgment requires an exact page, table, figure, paragraph, or quote anchor alongside verbatim supporting text.
2. **Standardized Missingness & Routing Codes:** Prompts enforce explicit codes (`Not reported` for unavailable text/categorical fields, `999` for missing required integer fields, and `888` for non-applicable quality appraisal instruments) to prevent hallucination or silent omission.
3. **100% Primary Human Verification:** All preliminary LLM outputs are verified line-by-line by a human reviewer against original source documents prior to KoboToolbox data entry and final synthesis.

---

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt these prompts, configurations, checklists, and datasets for research and reproducibility purposes with appropriate attribution.
