# LLM-Assisted Data Extraction, Quality Assessment & Phase 1 Surveillance Data: Childhood Vaccination Decline in Bosnia and Herzegovina (2005–2025)

This repository archives the full Large Language Model (LLM) system prompts, KoboToolbox variable mappings, quality appraisal routing protocols, model provenance hyperparameters, and Phase 1 epidemiological tables and provenance datasets supporting the mixed-methods scoping review on routine childhood immunization coverage trends (2005–2025) and WHO Behavioral and Social Drivers of Vaccination (BeSD) in Bosnia and Herzegovina (91 included records).

* **Protocol Registration (OSF):** https://osf.io/325ny
* **Lead Investigator:** Mohammad Gazi, DrGH, MSc, DVM — Research Scientist, University of Washington School of Pharmacy
* **KoboToolbox Form Version:** `bih_besd_scoping_v1` (Form ID / `id_string`: `enter_covidence_id`, Version: `2026101402`, Style: `theme-grid`, Language: English `en`)

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `README.md` | Study overview, LLM provenance hyperparameters, prompt execution notes, dataset guide, and license. |
| `prompts/01_data_extraction_prompt.md` | Structured 6-module data extraction prompt mapped directly to KoboToolbox (`bih_besd_scoping_v1`, v`2026101402`) covering bibliometrics, quantitative vaccine coverage/dropout and VPD outbreaks, health system transitions, WHO BeSD barriers/drivers, interventions, and HITL verification. |
| `prompts/02_quality_assessment_prompt.md` | Three-instrument methodological quality appraisal system prompt routing primary empirical studies to **MMAT**, evidence syntheses to **CASP**, and non-empirical grey literature/government reports to **Adapted AACODS**, with mandatory verbatim source anchoring. |
| `config/llm_provenance_hyperparameters.md` | Human-readable provenance table documenting exact LLM model endpoint, release date, decoding hyperparameters, input modalities, and oversight protocol. |
| `config/llm_provenance_hyperparameters.json` | Machine-readable JSON version of the LLM system provenance and hyperparameter specifications. |
| `data/Phase1_All_Tables_and_S1_Provenance.xlsx` | Master 7-sheet Excel workbook containing cleaned Phase 1 manuscript tables (`Table1_Clean`, `Table2_Clean`) and Supplementary File S1 provenance datasets (`S1A`–`S1E`). |
| `data/csv/` | Browser-viewable UTF-8 CSV exports of all 7 worksheets from `Phase1_All_Tables_and_S1_Provenance.xlsx`. |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0) reuse terms. |

---

## Phase 1 Surveillance Tables & Supplementary Provenance (`data/`)

Both the original multi-sheet Excel workbook (`data/Phase1_All_Tables_and_S1_Provenance.xlsx`) and individual UTF-8 CSV exports (`data/csv/`) are provided for direct browser inspection and reproducible analysis in R or Python:

| Sheet / CSV File | Rows × Cols | Contents |
| :--- | :---: | :--- |
| `Table1_Clean` | 20 × 12 | 21-year (2005–2025) routine childhood vaccination coverage and DPT1–DPT3 relative dropout trajectories across FBiH and RS, including period means, years failing target, Annual Percent Change (APC, 95% CI), and p-values. |
| `Table2_Clean` | 15 × 11 | Summary of major vaccine-preventable disease (VPD) outbreaks across FBiH and RS (total and de-duplicated outbreak cases, deaths, age <10 years %, and vaccination status distribution). |
| `S1A_Entity_Provenance` | 378 × 11 | Annual entity-level coverage provenance (2005–2025) with observed/capped coverage, numerator (`vaccinated_count`), denominator (`planned_count`), source anchors, and provenance flags. |
| `S1B_Dropout_Sensitivity` | 42 × 18 | Entity-year dropout sensitivity dataset comparing DPT1–DPT3, HepB1–HepB3, and MMR1–MMR2 absolute percentage-point gaps, relative dropout, negative-dropout flags, and denominator differences. |
| `S1C_National_BiH_Summary` | 189 × 7 | National Bosnia and Herzegovina annual summaries by antigen (entity counts, unweighted entity mean, pooled vaccinated/planned counts, and cohort-weighted coverage %). |
| `S1D_Subnational_Provenance` | 2,324 × 9 | Subnational (FBiH cantons and RS regional centers) annual coverage provenance records with source anchors and verification flags. |
| `S1E_Outbreak_LineList` | 100 × 15 | Granular outbreak line-list detailing jurisdiction, disease, period, subdivision, municipality/locality, setting, raw start/end dates, published cases, hospitalizations, deaths, primary bulletin references, and audit notes. |

---

## LLM System Provenance & Hyperparameters

All LLM-assisted extraction and quality appraisal runs were executed in Google AI Studio under fixed, low-temperature decoding parameters with 100% Human-in-the-Loop (HITL) verification against primary source texts.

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

---

## Prompt Provenance & Execution Notes

1. **Google AI Studio System Instructions Setup:** Both `prompts/01_data_extraction_prompt.md` and `prompts/02_quality_assessment_prompt.md` were deployed directly inside the **System Instructions** pane of Google AI Studio (`gemini-pro-latest`) with source full-text PDFs or titles/abstracts supplied in the user turn. Prior to full-corpus processing, the quality appraisal prompt was piloted on both empirical studies and non-empirical government immunization reports to confirm accurate instrument routing (e.g., routing government reports to Pathway C Adapted AACODS while outputting `888 - Not Applicable` for MMAT and CASP).
2. **KoboToolbox `id_string` vs. Form Title:** In `prompts/01_data_extraction_prompt.md`, `enter_covidence_id` is the literal KoboToolbox XLSForm `settings` tab identifier (`id_string`), while `bih_besd_scoping_v1` (version `2026101402`) is the descriptive form title. Choice-list references (`geo_scope`, `setting_ur`, and `antigen_list`) correspond to the categorical option sets defined in items `1.10`, `1.12`, and `2.2.2`, respectively. Minor original prompt wording (e.g., `Specific Vaccien(s)` in item `4.2.8`) is retained verbatim for strict methodological provenance.

---

## Human-in-the-Loop (HITL) Verification & Quality Guardrails

1. **Strict Source Anchoring:** Every extracted epidemiological metric, structural transition event, WHO BeSD barrier/driver, public health intervention, and quality appraisal judgment requires an exact page, table, figure, paragraph, or quote anchor alongside verbatim supporting text.
2. **Standardized Missingness & Routing Codes:** Prompts enforce explicit codes (`Not reported` for unavailable text/categorical fields, `999` for missing required integer fields, and `888` for non-applicable quality appraisal instruments) to prevent hallucination or silent omission.
3. **100% Primary Human Verification:** All preliminary LLM outputs are verified line-by-line by a human reviewer against original source documents prior to KoboToolbox data entry and final synthesis.

---

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt these prompts, configurations, and datasets for research and reproducibility purposes with appropriate attribution.
