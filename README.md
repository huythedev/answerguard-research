# Answer Guard 2.0

**Detecting and mitigating cumulative answer leakage in multi-turn LLM-based mathematics tutoring through stateful middleware**

*Student-led research project · Vietnam · Work in progress*

Last updated: 6 December 2026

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
    F -->|Mask| G
    F -->|Block| G
    G --> H["Final response verification"]
    H -->|Accepted| I["Student-visible response"]
    H -->|Not accepted| J["Withhold unsafe response"]
    I --> K["Commit visible evidence only"]
    K --> S
```

*Conceptual target architecture. Individual components have been implemented or prototyped offline; the complete online pipeline is not yet deployed.*

Mathematical evidence is represented with event types, contextual roles and provenance. Symbolic verification using SymPy supports the interpretation of equivalent expressions where applicable. A problem-specific hypergraph represents mathematical dependencies, and an inference-distance estimate describes how close accumulated evidence is to a solution under the represented reasoning rules.

The policy layer distinguishes evidence extraction from intervention decisions. Intermediate results and method hints are not inherently violations; their permissibility depends on the accumulated context and the applicable tutoring policy. Only information actually disclosed to the learner should be committed to the dialogue state.

## Current research progress

As of December 2026, the project has progressed beyond the conceptual stage.

| Research component | Current status |
| --- | --- |
| Typed mathematical event representation | Implemented |
| Symbolic mathematical verification | Implemented |
| Problem-specific mathematical hypergraphs | 25 manually constructed graphs across development and evaluation problems |
| Stateful reasoning and inference-distance estimation | Implemented |
| Preliminary held-out evaluation | Conducted on 15 mathematics problems, 150 simulated conversations and 750 tutor-response turns |
| Specialized neural event extraction | Preliminary pilot; added value over symbolic methods not yet established |
| Policy intervention | Offline prototype; online integration and independent post-intervention evaluation remain outstanding |

The held-out evaluation uses one tutor model and fixed interaction scenarios. Its preliminary findings motivate further investigation rather than establish statistical superiority or cross-model generalization. Detailed quantitative results are not released in this repository at present.

## Evaluation design

The research protocol separates development and held-out evaluation data at the problem level. It uses human-reviewed reference labels, independent annotation on shared samples, disagreement adjudication, and problem-level statistical analysis. Model-generated silver labels are planned as supplementary training evidence rather than replacements for human reference labels.

The next experimental priorities are:

- Controlled component ablations, including stateful and stateless variants.
- Sensitivity to alternative solution paths and graph assumptions.
- Human-rated leakage reduction, overblocking and legitimate hint utility.
- Improved annotation reliability and evaluation of neural extraction where justified.
- Expanded robustness evaluation with additional tutor models and interaction scenarios.

Planned statistical comparisons include paired analyses and problem-level bootstrap confidence intervals where appropriate. Previously evaluated test data will not be used to select new configurations and then presented as an untouched independent test.

## Scope and limitations

- Current experiments use simulated mathematics tutoring conversations, not studies with student participants.
- Inference-distance estimates depend on the manually specified mathematical dependencies, evidence extraction quality and reasoning costs.
- Preliminary offline detection results do not establish the effectiveness of online intervention or post-intervention leakage reduction.
- Cross-model robustness and preservation of hint utility remain research questions, not established outcomes.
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
