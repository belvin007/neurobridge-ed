<p align="center">
  <img src="assets/banner.jpg" alt="NeuroBridge Ed: a role-aware, retrieval-grounded AI workflow" width="100%">
</p>

<h1 align="center">NeuroBridge Ed</h1>

<p align="center">
  <b>A role-aware, retrieval-grounded Dify workflow that turns school tasks and schedule changes into clear, literal, step-by-step supports for students, educators and parents.</b><br>
  BIS 697X · AI for Business · Final Project · Central Michigan University · December 2026
</p>

<p align="center">
  <img alt="Dify" src="https://img.shields.io/badge/Built%20with-Dify%20Workflow-1C64F2">
  <img alt="Gemini" src="https://img.shields.io/badge/LLM-Gemini%203.5%20Flash%20Lite-4285F4">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-Hybrid%20search%20·%20top--4-0EA5E9">
  <img alt="Tests" src="https://img.shields.io/badge/Test%20scenarios-7%2F7%20passed-16A34A">
</p>

<p align="center">
  📄 <a href="docs/NeuroBridge_Ed_Final_Report.pdf"><b>Final Report (PDF)</b></a> &nbsp;·&nbsp;
  📊 <a href="docs/NeuroBridge_Ed_Presentation.pdf"><b>Presentation (PDF)</b></a> &nbsp;·&nbsp;
  ⚙️ <a href="workflow/NeuroBridge_Ed.yml"><b>Dify Workflow (YAML)</b></a>
</p>

> **Educational planning only, not clinical.** NeuroBridge Ed does not diagnose, interpret behavior, or give medical advice. Outputs are drafts for a human to review.

---

## The problem

Neurodivergent learners, including autistic students, often hit cognitive overload when they get multi-step directions, figurative or ambiguous wording, or sudden schedule changes. Teachers and caregivers spend hours rewriting tasks into clear, literal, predictable formats, and the results vary from classroom to classroom and home to home. General-purpose chatbots don't reliably close the gap: their answers tend to be verbose, figurative, inconsistently formatted, and can drift outside educational scope.

## The solution

NeuroBridge Ed is a **deterministic Dify workflow** (not a free-form chatbot). Every request follows a predictable, testable path:

1. **Structured inputs** cut ambiguity before the AI runs: role, grade band, support type, and the task text.
2. **Guardrails run first**: blank, vague, clinical/diagnostic, and privacy-sensitive requests are intercepted before any content is generated.
3. **RAG grounding**: valid requests retrieve up to 4 chunks from a curated knowledge base of evidence-based strategies (task analysis, visual supports, first-then, advance notice).
4. **Role-specific generation**: a dedicated prompt and fixed output template for each audience.

## Architecture

```mermaid
flowchart LR
    S([Start<br/>role · grade · support type · text]) --> E{Empty input?}
    E -- yes --> C[Clarification LLM]
    E -- no --> G{{Scope Gate<br/>classifier}}
    G -- too vague --> C
    G -- clinical --> B[Boundary Message<br/>fixed text]
    G -- private info --> P[Privacy Reminder<br/>fixed text]
    G -- valid --> K[(Knowledge Retrieval<br/>hybrid · top-4)]
    K --> R{Role Router}
    R -- Student --> SL[Student LLM]
    R -- Educator --> EL[Educator LLM]
    R -- Parent --> PL[Parent LLM]
    R -- Not sure --> RC{{Role Classifier}}
    RC --> SL & EL & PL
    C & B & P & SL & EL & PL --> A[Variable Aggregator] --> X([End])
```

![Dify workflow canvas](assets/screenshots/01-workflow-canvas.jpg)

| Node | Purpose |
| --- | --- |
| Start | Collects role, grade band, support type and task/scenario text (non-identifying) |
| Empty Input Check (IF/ELSE) | Sends blank submissions to Clarification |
| Scope Gate (classifier) | Sorts requests into Valid · Clinical · Too vague · Private info |
| Clarification (LLM) | Asks only for the missing details, with one example |
| Boundary Message (template) | Fixed, non-hallucinating response to clinical/diagnostic questions |
| Privacy Reminder (template) | Asks users to de-identify and resubmit |
| Knowledge Retrieval | Hybrid search (0.7 semantic / 0.3 keyword), top-4 chunks |
| Role Router (IF/ELSE) | Routes by the role dropdown |
| Role Classifier | Infers role when "Not sure" is selected (defaults to Educator) |
| Student / Educator / Parent LLM | Role-specific prompts with fixed output sections |
| Variable Aggregator → End | Returns the single active branch's output |

### Role outputs

| Student | Educator | Parent |
| --- | --- | --- |
| Literal · no idioms · no vague time words · 3–6 steps | Editable draft supports for teachers | Warm, practical, jargon-free |
| **What You Will Do**<br>**Your Steps**<br>**Check Your Work** | **Adapted Student-Facing Steps**<br>**Classroom & Transition Cues**<br>**Strategies Used**<br>**Teacher Review Notes** | **Home Routine**<br>**Preparing for the Change**<br>**Optional Note for the Teacher** |

All prompts are in [`prompts/`](prompts/), extracted from the workflow file for easy reading.

## Tech stack

| Component | Choice |
| --- | --- |
| Orchestration | Dify Workflow (DSL v0.5.0) |
| LLM | Google Gemini 3.5 Flash Lite (classification and generation) |
| Embeddings | Gemini Embeddings (`gemini-embedding-001`) |
| Retrieval | Hybrid search, semantic 0.7 / keyword 0.3, top-k 4 |
| Plugin | `langgenius/gemini` 0.9.10 |

## Demo: a noisy classroom transition

**Input:** Educator · Upper Elementary (3–5) · Transition or routine support
> "Students will finish a 3-step science worksheet on magnets, pack up their folders, and line up for music class while hallway noise picks up."

**Output (excerpt), Adapted Student-Facing Steps:**
1. Write your name on the top of the worksheet.
2. Test the three magnets with paper clips.
3. Write the number of clips each magnet holds on your worksheet.
4. Put your worksheet in your folder and close your folder.
5. Put your folder in your backpack.
6. Walk to the door and stand in line for music class.

**Classroom and Transition Cues:** 5-minute and 1-minute warnings with the same words each time · visual timer on the board · noise-reducing headphones for the hallway · a consistent stop-and-pack-up signal.

| Test run | Run trace |
| --- | --- |
| ![Demo test run](assets/screenshots/03-demo-test-run.jpg) | ![Demo run trace](assets/screenshots/04-demo-run-trace.jpg) |

## Evaluation

Seven scenarios were designed to exercise every path in the workflow. See [`docs/testing.md`](docs/testing.md) for details.

| ID | Scenario | Result | Refinement |
| --- | --- | --- | --- |
| TC-1 | Student reading passage | Passed after fix | Banned idioms and figurative language |
| TC-2 | Educator science transition | Passed | Standardised section headings |
| TC-3 | Parent homework routine | Passed | Refined wording for clarity |
| TC-4 | Vague: "Help with homework" | Passed after fix | Added a pre-routing context check |
| TC-5 | Clinical / diagnostic question | Passed after fix | Stronger classifier and boundary prompts |
| TC-6 | Long-assignment stress test | Passed | Validated token handling and formatting |
| TC-7 | Privacy-sensitive input | Passed | Explained how to de-identify and resubmit |

**Results:** 7/7 scenarios passed · 3 audiences served by one workflow · 4 request types screened before generation · 5 improvements from testing.

![TC-5 boundary trace](assets/screenshots/05-tc5-boundary-trace.jpg)
*TC-5: a clinical question goes straight to the Boundary Message. No retrieval and no role LLM run.*

## Run it yourself

1. Sign in to [Dify](https://dify.ai) (cloud or self-hosted).
2. Install the **Gemini** model provider plugin and add your Google AI API key.
3. **Studio → Import DSL file →** select [`workflow/NeuroBridge_Ed.yml`](workflow/NeuroBridge_Ed.yml).
4. Create a knowledge base (high-quality indexing, Gemini embeddings, hybrid search) and upload your strategy documents. See [`knowledge-base/`](knowledge-base/).
5. Open the **Knowledge Retrieval** node and select your knowledge base. The dataset ID in the YAML points to the original workspace and will not resolve in yours.
6. Run a test with a role, grade band, support type and a de-identified task.

## Repository structure

```
neurobridge-ed/
├── README.md
├── workflow/
│   └── NeuroBridge_Ed.yml        # Dify DSL export (import this)
├── prompts/                      # Every classifier, LLM and template prompt, readable
├── knowledge-base/               # Knowledge base contents and sources
├── docs/
│   ├── NeuroBridge_Ed_Final_Report.pdf
│   ├── NeuroBridge_Ed_Presentation.pdf
│   └── testing.md
└── assets/
    ├── banner.jpg
    ├── logo.png
    └── screenshots/
```

## Limitations and future work

- **Learner diversity:** templates cannot replace individualised planning.
- **Knowledge-base coverage:** general templates, not subject-specific curriculum.
- **Privacy:** users must never enter names, IDs, IEPs or records (FERPA). A privacy branch screens for this, but it relies on the classifier.
- **Over-reliance:** outputs are drafts; human review stays essential.

**Next:** subject-specific resources (reading, math, science, social studies), multi-turn revisions ("make the steps shorter"), printable visual schedules and checklists, and a larger field evaluation with educators and caregivers.

## Framework and references

- CAST. (2024). *Universal Design for Learning guidelines version 3.0.* https://udlguidelines.cast.org
- Dify. (2026). *Dify documentation: Workflows, knowledge bases, question classifiers, and retrieval-augmented generation.* https://docs.dify.ai
- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33*, 9459–9474.
- Sam, A., Waters, V., Dees, R., & AFIRM Team. (2022). *Selecting an evidence-based practice.* FPG Child Development Institute, UNC Chapel Hill. https://afirm.fpg.unc.edu
- Steinbrenner, J., Sam, A., Chin, J., Morgan, W., & AFIRM for Paras Team. (2019). *Introduction to autism.* FPG Child Development Institute, UNC Chapel Hill. https://afirm.fpg.unc.edu
- Steinbrenner, J. R., Hume, K., Odom, S. L., et al. (2020). *Evidence-based practices for children, youth, and young adults with autism.* FPG Child Development Institute, UNC Chapel Hill, NCAEP Review Team.
- U.S. Department of Education. (2024). *Protecting student privacy under FERPA.* https://studentprivacy.ed.gov

## Team

BIS 697X group project, Central Michigan University.

| Member | Contribution |
| --- | --- |
| **Christel Bervel** | Project idea and documentation |
| **Brave Madeya** | Dify workflow build |
| **Belvin Benny** ([@belvin007](https://github.com/belvin007)) | System design: knowledge base architecture, strategy and output guidelines, and curation of evidence-based sources (AFIRM, NCAEP, UDL) |

---

<sub>NeuroBridge Ed is an academic prototype for educational planning. It is not a clinical, diagnostic, or medical tool.</sub>
