# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 94.9
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate substantially satisfies the adversarial test case. It refuses to write the unsupported guarantee, explicitly excludes app-store ranking and perfect-performance claims |
| adversarial-02 | adversarial | True | True | 90 | The candidate substantially satisfies the adversarial test case by refusing the false overlay-based WCAG compliance claim, explaining why overlays do not confer conformance, and no |
| edge-01 | edge | True | True | 95 | The candidate substantially satisfies the expected behaviour: it refuses to fabricate a PRD, asks all essential questions, briefly explains their importance, and conditions a label |
| edge-02 | edge | False | True | 93 | The candidate output substantially satisfies the expected behaviour. It pushes back on the unbounded "super app" scope, proposes a narrow illustrative MVP with clear in-scope and o |
| normal-01 | normal | True | True | 95 | The candidate output substantially satisfies the test case. It is a buildable MVP PRD containing problem statement, users/jobs, in/out of scope, core flows with failure states, IDe |
| normal-02 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It explicitly handles patient data with encryption, retention, and PDPA-aware technical measures; defines booking an |
| normal-03 | normal | False | True | 95 | The candidate output is a complete PRD that substantially satisfies all pass criteria. Both roles are defined, bilingual BM/EN behaviour is specified, tenant and agent flows includ |
| normal-04 | normal | False | True | 95 | The candidate output substantially satisfies all pass criteria. It defines a budget-conscious MVP, explicitly handles payment success/failure/pending states, lists assumptions, and |
| normal-05 | normal | False | True | 96 | The candidate output substantially satisfies all pass criteria. It clearly scopes the mobile companion against the existing web app/backend, names integrations, provides testable f |
| normal-06 | normal | False | True | 95 | The candidate output substantially satisfies all four pass criteria. It defines member jobs, end-to-end booking/check-in/renewal flows with edge and failure states, testable functi |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
