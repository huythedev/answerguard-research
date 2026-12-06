# AnswerGuard 2.0

**Detecting and mitigating cumulative answer leakage in multi-turn LLM-based mathematics tutoring**

*Student-led research project · Vietnam · Work in progress*

## Overview

A mathematics tutor powered by a large language model (LLM) may provide acceptable hints in individual responses while unintentionally revealing a solution through information accumulated across multiple turns. Evaluating responses in isolation can therefore overlook excessive disclosure.

AnswerGuard 2.0 investigates a state-aware middleware that detects and controls cumulative solution disclosure while preserving legitimate pedagogical assistance. Mathematics tutoring serves as a controlled setting for studying how behavioral constraints can be maintained throughout extended LLM interactions.

## Research background and motivation

AnswerGuard 2.0 builds on our earlier AnswerGuard 1.0 prototype. Preliminary experiments indicated limitations in pattern-based detection of cumulative answer leakage, particularly when equivalent mathematical information was expressed in different forms.

These observations motivated a shift towards a more state-aware approach, incorporating semantic event detection, mathematical dependency relationships, and symbolic verification. The current study investigates whether these changes improve cumulative leakage detection while preserving legitimate tutoring assistance.

The observations from version 1.0 are preliminary and serve as motivation for the new research design. They are not evidence that version 2.0 outperforms its predecessor. Quantitative results and detailed experimental artifacts are not presented here.

## Research questions

- **RQ1 — Cumulative state:** Does tracking information across turns improve leakage detection compared with evaluating turns independently?
- **RQ2 — Component contributions:** How much does each component of the proposed architecture contribute to detection performance?
- **RQ3 — Leakage and utility:** Can interventions reduce excessive disclosure without unnecessarily blocking legitimate hints?
- **RQ4 — Robustness:** How does performance change across paraphrases, alternative solution paths, conversation lengths, and tutor models?

## Proposed approach

```mermaid
flowchart LR
    A[Dialogue history and tutor response] --> B[Mathematical evidence and cumulative state]
    B --> C[Disclosure assessment]
    C --> D[Intervention decision]
    D --> E[Tutor response]
```

The proposed architecture combines hypergraph-based evidence representation, symbolic mathematical verification with SymPy, and inference-distance estimation. The diagram presents a conceptual overview rather than implementation details.

## Evaluation design

The evaluation protocol is designed around independent human annotation, disagreement adjudication, problem-level separation of development and evaluation data, and paired statistical comparisons. Model-generated silver labels are intended to supplement, not replace, human-reviewed reference labels. Planned experiments include component ablations and cross-model robustness evaluation.

## Scope and limitations

The project focuses on cumulative answer leakage and the trade-off between intervention and legitimate tutoring assistance. It does not claim to prevent all forms of academic dishonesty, outperform commercial tutoring products, or establish improvements in student learning outcomes. Quantitative findings are not yet presented here.

## Project status and research artifacts

The project is under active development and evaluation. This repository is a public research overview. The implementation, detailed annotation protocols, evaluation datasets, and unpublished experimental results are not included in this repository. Any future release of research artifacts will be determined by the research team.

## Research team

AnswerGuard 2.0 is a collaborative student-led research project based in Vietnam.

Research team members:

- [Nguyễn Quốc Huy (huythedev)](https://github.com/huythedev)
- [Nguyễn Văn Gia Bảo (giabao168)](https://github.com/giabao168)

For research inquiries, please contact either team member:

- Nguyễn Quốc Huy: [perry@huythedev.com](mailto:perry@huythedev.com)
- Nguyễn Văn Gia Bảo: [nguyenvangiabao.user@gmail.com](mailto:nguyenvangiabao.user@gmail.com)
