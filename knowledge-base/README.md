# Knowledge base design

The workflow's **Knowledge Retrieval** node reads from a Dify knowledge base called **NeuroBridge Educational Supports**: seven documents, high-quality indexing, Gemini embeddings (`gemini-embedding-001`), hybrid search (semantic 0.7 / keyword 0.3), top-k 4.

![Knowledge base in Dify](../assets/screenshots/02-knowledge-base.jpg)

## Documents

| # | Document | Role in NeuroBridge Ed | Source | License |
| --- | --- | --- | --- | --- |
| 1 | NeuroBridge Strategy Reference | Transition supports, visual schedules and timers, advance warnings, examples of literal numbered steps | Written by the team | Ours |
| 2 | NeuroBridge Output Style Guide | Output rules: no idioms, no vague time words, one action per step | Written by the team | Ours |
| 3 | AFIRM: Introduction to Autism (Paraeducators) | Plain-language background and glossary (visual schedules, prompting, fading, literal vs. figurative language) | [AFIRM, UNC FPG](https://afirm.fpg.unc.edu/) · Steinbrenner et al., 2019/2024 | CC BY-NC-ND 4.0 |
| 4 | AFIRM: Selecting an Evidence-Based Practice | Which practices research supports for each age group and outcome area, plus EBP selection steps | [AFIRM, UNC FPG](https://afirm.fpg.unc.edu/selecting-evidence-based-practice) · Sam et al., 2022 | CC BY-NC-ND 4.0 |
| 5 | AFIRM: Visual Supports brief packet | Visual boundaries, cues and schedules; first-then and change-alert templates; implementation steps; parent guide | [AFIRM, UNC FPG](https://afirm.fpg.unc.edu/) · Sam & AFIRM Team, 2024 | CC BY-NC-ND 4.0 |
| 6 | NCAEP 2020 report: practice definitions | Official names and definitions of the 28 EBPs, so outputs can name the strategy they apply | [NCAEP, UNC FPG](https://ncaep.fpg.unc.edu/research-resources) · Steinbrenner et al., 2020 | © UNC |
| 7 | CAST UDL Guidelines 3.0 | Educator accommodation ideas across engagement, representation, and action and expression | [CAST](https://udlguidelines.cast.org) · CAST, 2024 | © CAST |

> Documents 3 to 7 are third-party works. Their prepared text is **not** redistributed here; use the links above to get the originals. Documents 1 and 2 are the team's own.

## How the sources were prepared for retrieval

Each third-party PDF was converted to Markdown and shaped so that a single retrieved chunk can stand on its own:

- **Self-contained chunks.** Checkmark tables (age × outcome area) were rewritten as one line per cell group, and each line repeats its full context, e.g. *"Elementary School (ages 6–11.9), roughly grades K–5, outcome area Academic: …"*. A chunk retrieved alone still says which age and domain it applies to.
- **Grade-band mapping.** AFIRM/NCAEP age groups were mapped to the app's grade-band dropdown (K–2, 3–5, 6–8, 9–12), so retrieval lines up with what the user selected.
- **Noise removed.** Blank data-collection forms, reflection worksheets, page furniture and reference lists were taken out, because they match queries without adding guidance.
- **Scope header on every file.** Each document opens with its citation, URL, purpose in NeuroBridge Ed, and a scope note, e.g. *"educational background only; must not be used to assess, diagnose or interpret a specific child's behavior"*. This supports the workflow's clinical boundary.
- **Division of labour between documents.** Definitions live in the NCAEP file and age/domain fit lives in the AFIRM selection file, so the two don't compete for the same top-4 slots.

## Rebuilding it in your own Dify workspace

1. Download the sources from the links above.
2. Create a knowledge base with **High Quality** indexing, **Gemini Embeddings**, and **Hybrid Search** (0.7 semantic / 0.3 keyword, top-k 4).
3. Upload the documents (Markdown preferred, following the preparation notes above).
4. In the imported workflow, open **Knowledge Retrieval** and select this knowledge base.
