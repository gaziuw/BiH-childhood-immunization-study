# LLM System Provenance & Hyperparameters

## LLM System 1: Primary Data Extraction & Quality Assessment (Google AI Studio)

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

---

## LLM System 2: Cyrillic-Script RS Surveillance Bulletins (Claude AI)

For Cyrillic-script annual epidemiological bulletins published by the Public Health Institute of Republika Srpska (IZJZ RS), extraction and translation-assisted verification used the Claude AI chat interface with default interface parameters and 100% Human-in-the-Loop (HITL) verification.

| Parameter | Specification |
| :--- | :--- |
| **Model Name** | Claude Opus 5.5 |
| **Developer / Provider** | Anthropic |
| **Interface / Platform** | Claude AI web chat interface |
| **Decoding / Hyperparameters** | Platform defaults (unmodified) |
| **Scope of Use** | Cyrillic-script surveillance bulletins published by the Public Health Institute of Republika Srpska (IZJZ RS) |
| **Human Oversight** | 100% Human Verification |
