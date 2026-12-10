# Syloti Nagri Punctuation & Stylometry

[](#research-status--roadmap)
[](#target-punctuation-inventory-7-marks)
[License: CC BY-NC 4.0](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F)

**A linguistic and stylometric reference for seven historical punctuation marks (`꠨`, `꠩`, `꠪`, `꠫`, `⁕`, `।`, `॥`) in Syloti Nagri *Puthi* texts, covering Unicode normalization and low-resource Sylheti NLP.**

> **Please Note:** This repository serves as the public documentation and Unicode reference for an ongoing research project. **Working datasets, annotated manuscript corpora, and unpublished or in-progress papers remain private** outside this repository.

## Research Motivation

Sylheti is my first language, and Syloti Nagri *Puthi* manuscripts preserve a distinct literary tradition where punctuation marks do far more than separate clauses. In verse and prose alike, flower and poetry marks signal breath pauses, metrical boundaries, and shifts in discourse or tone.

Standard NLP preprocessing pipelines usually strip these characters out as unstandardized noise. Doing so flattens the prosodic structure of the original text, yet feeding unnormalized historical marks directly into machine translation (MT) datasets creates alignment and tokenization errors. Keeping raw manuscript transcriptions strictly separate from normalized baselines allows both historical fidelity and reproducible NLP evaluation:

- **Unicode stability:** Document how Syloti Nagri punctuation behaves under `NFC`, `NFD`, `NFKC`, and `NFKD` normalization so text tools process them reliably.
- **Digital accessibility:** Make historical *Puthi* texts easier to read, segment, and study in modern digital environments rather than leaving them locked in scanned pages.
- **Reproducible documentation:** Build a transparent, linguistically grounded reference for Sylheti orthography and punctuation without overclaiming from small samples.

## Target Punctuation Inventory (7 Marks)

Observed script and Unicode facts (`[Observed / Source-Backed]`) are kept separate from working analytical hypotheses (`[Researcher Normalization / Working Hypothesis]`).

| Glyph | Name | Code Point | Script / Historical Role (`[Observed / Source-Backed]`) | Normalization / Working Note (`[Researcher Normalization / Working Hypothesis]`) |
| :--- | :--- | :--- | :--- | :--- |
| `꠨` | Syloti Nagri Poetry Mark-1 | `U+A828` | Poetry/metrical mark in the Syloti Nagri block (`U+A800–U+A82F`) | Normalizes toward `,` in standardized MT baselines |
| `꠩` | Syloti Nagri Poetry Mark-2 | `U+A829` | Poetry/metrical mark in the Syloti Nagri block (`U+A800–U+A82F`) | Normalizes toward `,` or `;` in standardized MT baselines |
| `꠪` | Syloti Nagri Poetry Mark-3 | `U+A82A` | Poetry/metrical mark in the Syloti Nagri block (`U+A800–U+A82F`) | Normalizes toward `।` in standardized MT baselines |
| `꠫` | Syloti Nagri Poetry Mark-4 | `U+A82B` | Poetry/metrical mark in the Syloti Nagri block (`U+A800–U+A82F`) | Normalizes toward `।` in standardized MT baselines |
| `⁕` | Flower Punctuation Mark (*Ful Dari*) | `U+2055` | General Punctuation block ornamental/section mark used in *Puthi* contexts | Normalizes toward `।` in standardized MT baselines |
| `।` | Devanagari Danda (*Dari*) | `U+0964` | Standard Indic sentence/clause boundary mark | Main standardized sentence delimiter in normalized NLP text |
| `॥` | Devanagari Double Danda (*Danda Beri*) | `U+0965` | Standard Indic verse/stanza/section boundary mark | Major boundary or stanza closure marker |

## Repository Boundaries & Data Hygiene

| Scope | Status | What Lives Here |
| :--- | :--- | :--- |
| **Public (This Repo)** | Open Reference | 7-mark Unicode specification (`U+A828–U+A82B`, `U+2055`, `U+0964`, `U+0965`), project scope, and non-destructive normalization guidelines |
| **Private (External)** | Intentionally Private | Annotated *Puthi* corpora, working TSV datasets, draft/unpublished research papers, and private vault backups |

To keep long-term curation clean and reproducible:
- **Non-Destructive Normalization:** Experimental punctuation mappings never overwrite locked parallel translation baselines (`sylheti_nagri_raw` is preserved alongside `sylheti_nagri_norm`).
- **Clean Encoding:** Structured records use plain UTF-8 TSV formatting, with unverified or empty fields left as `""` rather than placeholder strings like `"N/A"` or `"null"`.

## Research Status & Roadmap

This multi-year project is currently in **Phase 1**:

- **Phase 1 – Foundation *(Current)*:** Finalizing the 7-mark Unicode reference inventory, building non-destructive segmentation and whitespace guards, and organizing workflows inside [SYLHEX Research](https://www.google.com/search?q=https%3A%2F%2Fsylhex-research.ai.studio).
- **Phase 2 – Long-Term Curation *(Ongoing)*:** Indexing *Puthi* lines incrementally, recording whitespace attachment and prosodic patterns, and cross-checking consistency across editions.
- **Phase 3 – Open Documentation *(Future)*:** Releasing curated public benchmark subsets, formal findings, and Unicode notes once sufficient verified data is compiled.

## Quickstart

```bash
git clone https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry.git
cd syloti-nagri-punctuation-stylometry
git status
```

## Researcher & Links

- **Lead Researcher:** `fahim-ling` ([ORCID: 0009-0001-5383-1081](https://www.google.com/search?q=https%3A%2F%2Forcid.org%2F0009-0001-5383-1081))
- **Project Page:** [fahim-ling.github.io/syloti-nagri-punctuation-stylometry](https://fahim-ling.github.io/syloti-nagri-punctuation-stylometry/)
- **Workbench:** [SYLHEX Research (sylhex-research.ai.studio)](https://www.google.com/search?q=https%3A%2F%2Fsylhex-research.ai.studio)
- **Portfolio:** [fahim-ling.github.io](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io)
- **GitHub:** [github.com/fahim-ling](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling) · **Hugging Face:** [huggingface.co/fahim-ling](https://www.google.com/search?q=https%3A%2F%2Fhuggingface.co%2Ffahim-ling)

### Citation

```bibtex
@misc{fahimling_syloti_nagri_punctuation,
  author       = {fahim-ling},
  title        = {Syloti Nagri Punctuation and Stylometry: Unicode Reference and Initial Framework},
  year         = {2026},
  howpublished = {\url{https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry}},
  note         = {Ongoing long-term research under SYLHEX Research}
}
```
