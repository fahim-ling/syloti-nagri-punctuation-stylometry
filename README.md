# Syloti Nagri Punctuation & Stylometry

[](#research-status--roadmap)
[](#target-punctuation-inventory-7-marks)
[License: CC BY-NC 4.0](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F)

A long-term, early-stage research project studying historical punctuation marks (`꠨`, `꠩`, `꠪`, `꠫`, `⁕`, `।`, `॥`) in **Syloti Nagri *Puthi* literature**, Unicode normalization, and low-resource Sylheti NLP.

> **Notice to Visitors:** This is a **public documentation and Unicode reference repository** for an ongoing, early-stage research effort. **Working datasets, annotated manuscript corpora, and unpublished/in-progress research papers are intentionally kept private** outside this repository.

---

## Why I Am Doing This Work

Sylheti is my mother tongue, and historical **Syloti Nagri *Puthi* manuscripts** carry a remarkable literary tradition. Inside those manuscripts, poets and scribes used special flower and poetry punctuation marks to guide rhythm, pauses, and emotion.

In most modern NLP pipelines, these marks are treated as noise and simply deleted. When that happens, we lose the voice and structure of the original literature; on the other hand, leaving unnormalized marks inside parallel translation data creates inconsistencies.

I started this long-term research to bridge that gap:
- **Understand and normalize** how Syloti Nagri flower punctuation behaves in Unicode (`NFC`, `NFD`, `NFKC`, `NFKD`) so it works reliably in modern software and NLP tools.
- **Keep historic Nagri literature readable and relevant** in modern digital life, rather than letting it stay locked away in hard-to-read scans.
- **Share a meaningful side of my mother tongue** with the wider linguistics and computing community through careful, reproducible documentation.

---

## Target Punctuation Inventory (7 Marks)

Observed script and Unicode facts (`[Observed / Source-Backed]`) are kept strictly separate from working analytical hypotheses (`[Researcher Normalization / Working Hypothesis]`).

| Glyph | Name | Code Point | Script / Historical Role (`[Observed / Source-Backed]`) | Normalization / Working Note (`[Researcher Normalization / Working Hypothesis]`) |
| :---: | :--- | :--- | :--- | :--- |
| `꠨` | Syloti Nagri Poetry Mark-1 | `U+A828` | Syloti Nagri block (`U+A800–U+A82F`) poetry/metrical mark | Normalizes toward `,` in standardized MT baselines |
| `꠩` | Syloti Nagri Poetry Mark-2 | `U+A829` | Syloti Nagri block (`U+A800–U+A82F`) poetry/metrical mark | Normalizes toward `,` or `;` in standardized MT baselines |
| `꠪` | Syloti Nagri Poetry Mark-3 | `U+A82A` | Syloti Nagri block (`U+A800–U+A82F`) poetry/metrical mark | Normalizes toward `।` in standardized MT baselines |
| `꠫` | Syloti Nagri Poetry Mark-4 | `U+A82B` | Syloti Nagri block (`U+A800–U+A82F`) poetry/metrical mark | Normalizes toward `।` in standardized MT baselines |
| `⁕` | Flower Punctuation Mark (*Ful Dari*) | `U+2055` | General Punctuation block ornamental/section mark used in Puthi contexts | Normalizes toward `।` in standardized MT baselines |
| `।` | Devanagari Danda (*Dari*) | `U+0964` | Standard Indic sentence/clause boundary mark | Main standardized sentence delimiter in normalized NLP text |
| `॥` | Devanagari Double Danda (*Danda Beri*) | `U+0965` | Standard Indic verse/stanza/section boundary mark | Major boundary or stanza closure marker |

---

## Repository Boundaries & Data Hygiene

| Scope | Status | What Lives Here |
| :--- | :--- | :--- |
| **Public (This Repo)** | Open Reference | 7-mark Unicode specification (`U+A800–U+A82F`, `U+2055`, `U+0964`, `U+0965`), project scope, and non-destructive guidelines |
| **Private (External)** | Intentionally Private | Annotated Puthi corpora, working TSV datasets, draft/unpublished research papers, and vault backups |

To keep long-term curation clean from day one:
- **Non-Destructive Normalization:** Experimental punctuation mappings never alter locked parallel translation baselines (`sylheti_nagri_raw` is preserved alongside `sylheti_nagri_norm`).
- **Clean Encoding:** Structured records use plain UTF-8 TSV formatting, with unverified or empty fields left blank (`""`) rather than placeholder strings like `"N/A"` or `"null"`.

---

## Research Status & Roadmap

This is a multi-year project currently in its **initial phase**:

- **Phase 1 — Foundation *(Current)*:** Building the 7-mark Unicode reference table, setting up non-destructive punctuation guards, and organizing tools inside [SYLHEX Research](https://sylhex-research.ai.studio).
- **Phase 2 — Long-Term Curation *(Ongoing)*:** Slowly reading and indexing Puthi lines, noting spacing and prosodic patterns, and checking consistency over time.
- **Phase 3 — Open Documentation *(Future)*:** Sharing curated public benchmarks, formal findings, and Unicode/orthography notes once enough verified data is gathered.

---

## Quickstart

```bash
git clone https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry.git
cd syloti-nagri-punctuation-stylometry
git status
```

---

## Researcher & Links

- **Researcher:** `fahim-ling` ([ORCID: 0009-0001-5383-1081](https://www.google.com/search?q=https%3A%2F%2Forcid.org%2F0009-0001-5383-1081))
- **Workbench:** [SYLHEX Research (`sylhex-research.ai.studio`)](https://sylhex-research.ai.studio)
- **Portfolio:** [fahim-ling.github.io](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io)
- **GitHub:** [github.com/fahim-ling](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Ffahim-ling) · **Hugging Face:** [huggingface.co/fahim-ling](https://www.google.com/search?q=https%3A%2F%2Fhuggingface.co%2Ffahim-ling)

### Citation

```bibtex
@misc{fahimling_syloti_nagri_punctuation,
  author       = {fahim-ling},
  title        = {Syloti Nagri Punctuation and Stylometry: Unicode Reference and Initial Framework},
  year         = {2026},
  howpublished = {\url{https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry}},
  note         = {Early-stage ongoing research under SYLHEX Research}
}
```

---

## License — CC BY-NC 4.0

This repository and its public reference materials are licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.

- **Permitted:** Share and adapt the material for non-commercial purposes, provided appropriate credit (`fahim-ling / SYLHEX Research`) is given, changes are indicated, and no additional restrictions are applied.
- **Not Permitted:** Commercial use without explicit permission.

Full license terms: [https://creativecommons.org/licenses/by-nc/4.0/](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F)
