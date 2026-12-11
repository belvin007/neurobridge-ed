# Knowledge base

The workflow's **Knowledge Retrieval** node reads from a Dify knowledge base called **NeuroBridge Educational Supports**: seven documents, high-quality indexing, Gemini embeddings, hybrid search (semantic 0.7 / keyword 0.3), top-k 4.

![Knowledge base in Dify](../assets/screenshots/02-knowledge-base.jpg)

## Contents

| Document | What it covers |
| --- | --- |
| NeuroBridge Strategy Reference | Transition supports (visual schedules, visual timers, advance warnings) and examples of literal, numbered adapted steps |
| NeuroBridge Output Style Guide | Output rules, e.g. banning vague time phrases and figurative language |
| UDL Guidelines 3.0 (CAST, 2024) | Multiple means of engagement, representation, and action and expression |
| NCAEP evidence-based practices (Steinbrenner et al., 2020) | 28 evidence-based practices for autistic learners |
| AFIRM modules (Sam et al., 2022; Steinbrenner et al., 2019) | Selecting practices by age group and outcome area |

Topics covered: literal task-chunking guidelines, visual schedule and first-then templates, advance-notice transition strategies, and school-to-home routine guides.

## Setting it up in your own workspace

1. In Dify, create a knowledge base with **High Quality** indexing and **Gemini Embeddings**.
2. Choose **Hybrid Search**, weights 0.7 semantic / 0.3 keyword, top-k 4.
3. Upload your documents.
4. In the imported workflow, open **Knowledge Retrieval** and select this knowledge base.

> The third-party sources above are copyrighted. Link to them rather than re-uploading their PDFs to this repo.
