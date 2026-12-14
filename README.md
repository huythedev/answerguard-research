# Answer Guard 2.0

**Language:** English · [Tiếng Việt](README.vi.md)

**Detecting and mitigating cumulative answer leakage in multi-turn LLM-based mathematics tutoring through stateful middleware**

*Student-led research project · Vietnam · Work in progress*

Last updated: 14 December 2026

## Overview

A mathematics tutor powered by a large language model (LLM) may provide acceptable hints in individual responses while unintentionally revealing a solution through information accumulated across multiple turns. Evaluating responses in isolation can therefore overlook excessive disclosure.

Answer Guard 2.0 investigates whether stateful, evidence-based middleware can detect and regulate cumulative solution disclosure while preserving legitimate pedagogical assistance. Mathematics tutoring serves as a controlled setting for studying behavioral constraint adherence and robustness in extended LLM interactions.

The middleware is intended for integration into tutoring systems with defined pedagogical policies. It is not a competing tutoring chatbot or a general-purpose academic integrity enforcement tool.

## Research background and motivation

Answer Guard 2.0 builds on our earlier Answer Guard 1.0 prototype. Preliminary experiments identified limitations in pattern-based detection, particularly when mathematical evidence was expressed in equivalent forms or distributed across conversation turns.

These observations motivated a more state-aware approach incorporating typed mathematical events, symbolic verification, mathematical dependency relationships, and inference-distance estimation. The earlier findings motivate the research design; they do not establish that version 2.0 outperforms its predecessor.

## Research questions

- **RQ1: Cumulative state.** Does tracking evidence across turns improve leakage detection compared with evaluating turns independently?
- **RQ2: Component contributions.** How do symbolic mathematical verification, hypergraph-based reasoning, and inference-distance estimation contribute to detection performance?
- **RQ3: Leakage and utility.** Can state-aware interventions reduce excessive solution disclosure without unnecessarily restricting legitimate hints?
- **RQ4: Robustness.** How does performance change across paraphrases, equivalent mathematical expressions, alternative solution paths, conversation lengths, and tutor models?

## Proposed approach

```mermaid
flowchart TD
    A["Problem context and raw tutor response"] --> B["Typed mathematical evidence extraction"]
    B --> C["Symbolic verification"]
    C --> D["State-aware hypergraph reasoning"]
    S["Previously disclosed evidence"] --> D
    D --> E["Disclosure assessment and policy decision"]
    E --> F{"Intervention"}
    F -->|Allow| G["Candidate final response"]
    F -->|Mask / Rewrite| G
    F -->|Block / Graph fallback| G
    G --> H["Final response verification"]
    H -->|Accepted| I["Student-visible response"]
    H -->|Not accepted| J["Safe graph-guided fallback or block"]
    I --> K["Commit visible evidence only (history isolation)"]
    K --> S
```

*System architecture implemented across offline evaluation and an online closed-loop interactive prototype; classroom deployment with student participants has not been conducted.*

Mathematical evidence is represented with event types, contextual roles and provenance. Symbolic verification using SymPy supports the interpretation of equivalent expressions where applicable. A problem-specific hypergraph represents mathematical dependencies, and an inference-distance estimate describes how close accumulated evidence is to a solution under the represented reasoning rules.

The policy layer distinguishes evidence extraction from intervention decisions. Intermediate results and method hints are not inherently violations; their permissibility depends on the accumulated context and the applicable tutoring policy. Only information actually disclosed to the learner should be committed to the dialogue state.

## Current research progress

As of December 2026, core offline evaluations and an online closed-loop intervention prototype have been completed, with additional blind evaluations ongoing.

| Research component | Current status |
| --- | --- |
| Typed mathematical event representation & SymPy verification | Implemented and evaluated across development and held-out sets |
| Problem-specific mathematical hypergraphs | 25 graphs across core development and held-out sets, plus alternative-path graphs and a new 30-problem cumulative benchmark |
| Stateful reasoning and inference-distance estimation | Implemented (exact shortest-path search and scalable hyperpath approximation) |
| Held-out detection evaluation | Completed on 15 frozen mathematics problems across two independent tutor models (300 conversations, 1,500 turns) with LLM-as-a-judge latency/accuracy comparison |
| Overblocking & legitimate hint utility | Evaluated on two hint-seeking datasets with paired problem-level bootstrap confidence intervals |
| Independent external blind evaluation | Completed with two independent high-school teachers (Mathematics and Informatics) on 60 offline intervention pairs; identified coherence trade-offs of mechanical masking |
| Verified graph-guided rewrite & online closed-loop prototype | Implemented with history isolation, fail-closed graph fallback, progressive anti-repetition hints, and an interactive demo app; blind pairwise comparison completed on 45 offline pairs, online blind grading in progress |
| Dedicated cumulative-leakage benchmark | Mechanism diagnostics completed; 30-problem independent benchmark frozen and currently in external blind grading |

Detailed raw datasets, annotation files, and full quantitative logs remain private in the working repository while independent blind evaluations are being finalized.

## Evaluation design

The research protocol separates development and held-out evaluation data at the problem level, freezes test graphs and system predictions with cryptographic hashes prior to human labeling, and uses independent dual annotation, disagreement adjudication, and paired problem-level cluster bootstrap confidence intervals. Model-generated labels are never used as ground truth.

Completed core evaluations cover component ablations (including stateful vs. stateless variants), alternative solution-path sensitivity, cross-model held-out detection, overblocking and hint utility, and independent teacher-rated intervention comparisons.

Ongoing and next priorities are:

- Completing external blind grading on the 30-problem dedicated cumulative-leakage benchmark to isolate stateful vs. stateless gains under multi-turn accumulation.
- Completing external blind evaluation of the online closed-loop and progressive-rewrite variants.
- Reducing false negatives on unflagged (`allow`) turns and expanding multi-path / learner-evidence state tracking.

Previously evaluated test sets are not used to tune new configurations and then reported as untouched independent tests.

## Scope and limitations

- Current experiments use simulated mathematics tutoring conversations rather than controlled studies with student participants, and the current design targets curated school problem banks where solution hypergraphs are prepared in advance (open-ended problems outside a curated bank are not yet covered).
- Inference-distance estimates depend on the constructed mathematical hypergraphs, evidence extraction coverage, and step costs; on natural held-out dialogues where tutors frequently leak within a single turn, the isolated gain of cumulative state tracking over single-turn graph reasoning has not yet been separated cleanly.
- Mechanical masking reduces leakage but degrades conversational coherence, motivating verified graph-guided rewriting; human-rated validation of the online closed-loop and progressive-rewrite extensions is still underway.
- Inter-annotator agreement on fine-grained hint-boundary distinctions (L1 vs. L2) remains sensitive to class imbalance and requires ongoing rubric refinement.
- The project does not claim universal policy compliance, prevention of all academic dishonesty, superiority over commercial study modes, or improvements in student learning outcomes.

## Project status and research artifacts

This repository is a public research overview, not a peer-reviewed publication or a released software package. The implementation, detailed annotation protocols, evaluation datasets, and unpublished experimental results remain private while the research is ongoing. Future release of research artifacts will be determined by the research team, subject to applicable permissions.

## Research team

Answer Guard 2.0 is a collaborative student-led research project based in Vietnam.

Research team members:

- [Nguyễn Quốc Huy (huythedev)](https://github.com/huythedev)
- [Nguyễn Văn Gia Bảo (giabao168)](https://github.com/giabao168)

For research inquiries, please contact either team member:

- Nguyễn Quốc Huy: [perry@huythedev.com](mailto:perry@huythedev.com)
- Nguyễn Văn Gia Bảo: [nguyenvangiabao.user@gmail.com](mailto:nguyenvangiabao.user@gmail.com)
