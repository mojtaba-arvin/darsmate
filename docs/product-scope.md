# Product scope

## Product boundary

DarsMate is intended to provide Persian-language K–12 learning support that adapts explanations and practice to curriculum, subject needs, and demonstrated learner progress.

The product focus is tutoring and personalized learning support. It is not a school-management system, formal assessment authority, student-diagnosis tool, or replacement for teachers and parents/guardians.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Curriculum context | Connect learning support to relevant curriculum and subject goals. | Part of the stated concept; curriculum sources and grade coverage remain open. |
| Adaptive explanations | Tailor explanations to a learner's question and current needs. | Part of the stated concept; instructional methods and validation remain open. |
| Practice | Offer practice aligned with subject and learning goals. | Part of the stated concept; formats, difficulty, and feedback remain open. |
| Personalization | Adapt support using available context and learning evidence. | Intended capability; personalization signals and controls remain open. |
| Progress awareness | Help identify topics where further practice or explanation may be useful. | Intended capability; progress measures and evidence thresholds remain open. |
| Educator/family context | Clarify roles for teachers, parents/guardians, and schools. | Required discovery area; authority and access boundaries remain unresolved. |

## Product-level expectations

Future outputs should:
- identify the subject, curriculum context, and learning objective where known;
- distinguish learning evidence from assumptions about a student's ability;
- make incomplete progress evidence and uncertainty visible;
- use age-appropriate language and content for the supported learner context;
- allow educators or guardians to understand the role of the system where required; and
- preserve educator authority over grading, placement, and interventions.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Student and educator authority boundary

Students remain active learners, while teachers, schools, and parents/guardians retain their appropriate educational and supervisory responsibilities.

Formal assessment, grading, educational placement, diagnosis, and consequential intervention decisions remain with authorized educators and institutions. DarsMate is not documented as an autonomous educational decision-maker.

## Non-goals and boundaries

- **Not a full learning-management system.** The product focus is tutoring and learning support, not school administration.
- **Not a grading authority.** Personalized feedback does not replace formal assessment or teacher grading.
- **Not student diagnosis.** Learning signals do not diagnose a learning condition or determine a student's potential.
- **Not autonomous educational placement.** The product does not decide a student's grade, track, or eligibility.
- **Not guaranteed outcomes.** No improvement in grades, test scores, or learning speed is guaranteed.
- **Not unrestricted child-data collection.** Student information requires appropriate authorization, purpose, privacy, and access controls.
- **Not a proven deployed product.** This documentation does not establish implementation, school adoption, or measured learning outcomes.

## Scope still to be resolved

Supported grades and subjects; curriculum coverage; Persian instructional-language boundary; primary user and buyer; parent/teacher roles; content rights and sources; explanation and practice formats; adaptation methodology; progress measures; student safeguards; privacy, consent, retention, and audit; and measurable learning evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe a learning architecture, content-generation model, curriculum engine, assessment algorithms, student profile schema, database, APIs, programming languages, model providers, deployment topology, or release processes.
