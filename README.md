# Syloti Nagri Punctuation & Stylometry

Computational stylometry, Unicode reference, and historical punctuation analysis (꠨, ꠩, ꠪, ꠫, ⁕, ।, ॥) for Syloti Nagri Puthi literature and low-resource Sylheti NLP.

> Public Scope & Boundary: This public repository provides reference documentation, Unicode specifications (U+A800–U+A82F, U+2055, U+0964, U+0965), and non-destructive discovery/tooling overview. Observable script/Unicode/historical properties ([Observed / Source-Backed]) are kept separate from analytical interpretations ([Researcher Normalization / Working Hypothesis]). Private corpus datasets, research annotations, and vault snapshots are kept outside this public repository.

---

## Target Punctuation Inventory (7 Marks)

| Glyph | Name | Code Point | Script / Historical Role ([Observed / Source-Backed]) | Normalization / Analytical Note ([Researcher Normalization / Working Hypothesis]) |
| :---: | :--- | :--- | :--- | :--- |
| ꠨ | Syloti Nagri Poetry Mark-1 | U+A828 | Syloti Nagri block (U+A800–U+A82F) poetry/metrical mark | Normalizes toward , in standardized evaluation baselines |
| ꠩ | Syloti Nagri Poetry Mark-2 | U+A829 | Syloti Nagri block (U+A800–U+A82F) poetry/metrical mark | Normalizes toward , or ; in standardized evaluation baselines |
| ꠪ | Syloti Nagri Poetry Mark-3 | U+A82A | Syloti Nagri block (U+A800–U+A82F) poetry/metrical mark | Normalizes toward । in standardized evaluation baselines |
| ꠫ | Syloti Nagri Poetry Mark-4 | U+A82B | Syloti Nagri block (U+A800–U+A82F) poetry/metrical mark | Normalizes toward । in standardized evaluation baselines |
| ⁕ | Flower Punctuation Mark (Ful Dari) | U+2055 | General Punctuation block ornamental/section mark used in Puthi / Nagri contexts | Normalizes toward । in standardized evaluation baselines |
| । | Devanagari Danda (Dari) | U+0964 | Standard Indic sentence/clause boundary mark | Primary standardized sentence delimiter in normalized NLP pipelines |
| ॥ | Devanagari Double Danda (Danda Beri) | U+0965 | Standard Indic verse/stanza/section boundary mark | Major boundary / stanza or block closure marker |

---

## Repository Boundaries & Corpus Integrity

- Public Repository: Public Unicode reference, documentation, and non-destructive contributor bridge.
- Locked Baseline Isolation: Locked v4.0 parallel corpus schemas (parallel_sentences.tsv, lexicons.tsv) remain isolated from experimental punctuation mappings. Raw text (sylheti_nagri_raw) is preserved alongside normalized forms (sylheti_nagri_norm).

---

## Termux Quickstart

git clone https://github.com/fahim-ling/syloti-nagri-punctuation-stylometry.git
cd syloti-nagri-punctuation-stylometry
git status

---

## License — CC BY-NC 4.0

This repository and its public documentation/reference materials are licensed under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).

- Permitted: Share and adapt the material for non-commercial purposes, provided appropriate credit (fahim-ling / SYLHEX Research) is given, changes are indicated, and no additional restrictions are applied.
- Not Permitted: Commercial use without explicit permission.

Full license terms: https://creativecommons.org/licenses/by-nc/4.0/
