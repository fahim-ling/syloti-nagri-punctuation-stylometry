# Syloti Nagri Punctuation & Stylometry

[](#research-status--roadmap) [](#target-punctuation-inventory-7-marks) [License: CC BY-NC 4.0](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F)

**An ongoing linguistic study of historical punctuation marks (`꠨`, `꠩`, `꠪`, `꠫`, `⁕`, `।`, `॥`) in Syloti Nagri *Puthi* literature, Unicode behavior, and low-resource Sylheti NLP.**

> **Notice Please:** This repository provides public documentation and Unicode reference notes for an active, long-term research project. **Working datasets, annotated manuscript corpora, and unpublished or in-progress papers are kept private** outside this repository.

---

## Why I Am Doing This Work

Sylheti is my mother tongue, and older **Syloti Nagri *Puthi* manuscripts** carry the lived voice, devotion, and literary craft of generations before us. In those pages, flower and poetry punctuation marks are not just decoration—they show where a poet paused, breathed, and shifted emotion.

In most modern NLP tools, however, these marks are treated as noise and removed automatically. Stripping them out takes away the rhythm and feeling of the original writing, yet mixing unnormalized marks directly into parallel translation data causes inconsistencies. Keeping raw historical preservation separate from normalized evaluation text lets us respect both cultural heritage and clean engineering.

- **Study and normalize** how Syloti Nagri flower punctuation behaves across Unicode forms (`NFC`, `NFD`, `NFKC`, `NFKD`) so modern software handles them reliably.
- **Bring historic Nagri literature closer to modern digital reading**, rather than leaving it trapped inside hard-to-read manuscript scans.
- **Document and share a meaningful part of my mother tongue** with linguists and developers through patient, careful study.

---

## Target Punctuation Inventory (7 Marks)

Observed script and Unicode facts (`[Observed / Source-Backed]`) are kept clearly separate from working analytical notes (`[Researcher Normalization / Working Hypothesis]`).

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
| **Private (External)** | Intentionally Private | Annotated Puthi corpora, working TSV datasets, draft/unpublished research papers, and private vault backups |

To keep long-term curation clean from day one:
- **Non-Destructive Normalization:** Experimental punctuation mappings never alter locked parallel translation baselines (`sylheti_nagri_raw` is preserved alongside `sylheti_nagri_norm`).
- **Clean Encoding:** Structured records use plain UTF-8 TSV formatting, with unverified or empty fields left blank (`""`) rather than placeholder strings like `"N/A"` or `"null"`.

---

## Research Status & Roadmap

This is a multi-year effort currently in **Phase 1**:

- **Phase 1 — Foundation *(Current)*:** Organizing the 7-mark Unicode reference table, building non-destructive punctuation guards, and setting up workflows inside [SYLHEX Research](https://sylhex-research.ai.studio).
- **Phase 2 — Long-Term Curation *(Ongoing)*:** Reading and indexing Puthi lines gradually, recording spacing and prosodic patterns, and verifying consistency over time.
- **Phase 3 — Open Documentation *(Future)*:** Publishing curated public benchmark subsets, formal findings, and Unicode notes once enough verified material is ready.

---

## Quickstart

```bash
git clone https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry.git
cd syloti-nagri-punctuation-stylometry
git status
```

---

## Researcher & Links

- **Lead Researcher:** `fahim-ling` ([ORCID: 0009-0001-5383-1081](https://www.google.com/search?q=https%3A%2F%2Forcid.org%2F0009-0001-5383-1081))
- **Project Page:** [fahim-ling.github.io/syloti-nagri-punctuation-stylometry](https://www.google.com/search?q=https%3A%2F%2Ffahim-ling.github.io%2Fsyloti-nagri-punctuation-stylometry%2F)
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
  note         = {Ongoing long-term research under SYLHEX Research}
}
```

---

## License — CC BY-NC 4.0

This repository and its public reference materials are licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.

- **Permitted:** Share and adapt the material for non-commercial purposes, provided appropriate credit (`fahim-ling / SYLHEX Research`) is given, changes are indicated, and no additional restrictions are applied.
- **Not Permitted:** Commercial use without explicit permission.

Full license terms: [https://creativecommons.org/licenses/by-nc/4.0/](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2F)
