# DarsMate

**Persian-language K–12 learning support that adapts explanations and practice to curriculum, subject needs, and learner progress.**

DarsMate is a product concept for personalized learning support for Persian-speaking K–12 students. It is intended to adapt explanations, practice, and learning assistance to the learner's curriculum, subject needs, and demonstrated progress.

The exact grade levels, subjects, instructional language, curriculum coverage, and roles of students, teachers, and parents remain open for validation. The product is intended to support learning, not replace educators or make consequential decisions about students.

## Product concept

DarsMate is intended to explore how learning support can be adapted to a student's current needs and curriculum context.

- **Curriculum-aware support:** connect learning activities with relevant curriculum and subject context.
- **Adaptive explanations:** provide explanations appropriate to the learner's current question and demonstrated understanding.
- **Practice:** offer learning practice aligned with the subject and learning goal.
- **Personalization:** adapt the level and style of support to observed learner needs.
- **Progress awareness:** use available learning evidence to help understand where further explanation or practice may be useful.
- **Educator and family context:** validate how teachers and parents participate in learning support and oversight.

These are intended product areas, not claims that adaptive tutoring, curriculum integrations, or progress assessment are implemented.

## Human decision boundary

Teachers and appropriate guardians remain important participants in a student's education. Assessment, grading, educational placement, intervention, and other consequential decisions remain with appropriately authorized educators and institutions.

A system-generated explanation or progress signal is not a definitive judgment about a student's ability or potential. DarsMate does not diagnose learning conditions or guarantee educational outcomes.

## Current status

This repository documents the product concept and its discovery context. The current portfolio disposition is **DEFER** pending accountable ownership, validation of grades/subjects/curriculum and user roles, student-data rights and safeguards, representative acceptance evidence, and completion of the product-readiness gates.

No technical architecture, data model, curriculum engine, language/model provider, adaptive-learning method, assessment approach, runtime, or deployment model is decided in these documents.

**DarsMate is a provisional product name. Persian-language suitability, app-store availability, and trademark checks remain open.**

## Documentation

- [Documentation index](docs/README.md)
- [Product overview](docs/product-overview.md)
- [Product scope](docs/product-scope.md)
- [Competitive landscape](docs/competitive-landscape.md)
- [Naming and brand research](docs/naming-and-brand.md)
- [Discovery and validation](docs/discovery-and-validation.md)

## Product description

Persian-language K–12 tutoring that adapts explanations, practice, and learning support to each student's curriculum, subject needs, and demonstrated progress.

## Repository operation and contributor guidance

This repository also contains a portable engineering baseline for contributors and automated agents. The guidance in this section describes how to collaborate safely in this repository; it is not part of the DarsMate product definition or an implementation decision.

### Agent Skills and recovery

- The public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md). Load a Skill only when its stated task trigger applies.
- Repository-level agent instructions are in [AGENTS.md](AGENTS.md).
- The canonical pending-work and recovery contract is documented in [Pending Work Recovery and Auto-merge Lifecycle](docs/architecture/pending-work-recovery.md). This README points to that contract rather than duplicating its procedure.

### Central Gateway request transport

The central Gateway Issue Inbox does not require a dedicated Gateway tool, MCP server, or connector. An agent can submit and read a request through the authenticated GitHub integration's ordinary Issue operations in the configured Gateway repository. The protected workflow and GitHub App execute the registered operation.

A missing direct connector mutation is a routing signal, not a tooling blocker: first verify the configured instance, target visibility, exact operation, permissions, and compatibility before submitting a request. See [Gateway operation routing](docs/gateway-operation-routing.md) for the full procedure and privacy boundary.

### Adoption overview

This repository was initialized from a reusable GitHub repository template. Its inherited baseline is intended to remain understandable and maintainable through normal reviewed changes.

Use this template when creating a related repository from a template-enabled source. For a Personal account repository, no Organization is required. The standard Gateway path supports both Personal and Organization-owned destinations. The initiating human is identified by a numeric GitHub user ID; actor enrollment and any privileged operation remain subject to the repository's authorization policy.

Template enabled describes the reusable baseline's origin and is not a claim that DarsMate itself is configured as a template source. Organization Projects v2 (GH-018) is optional and is not required for repository initialization or ordinary GitHub collaboration.

GitHub template creation copies files, not repository administration state. Each destination must independently configure its GitHub App installation, Actions settings, environments, secrets, variables, collaborators, and repository protections as applicable. The local initializer is an emergency/developer fallback; it is not the normal agent execution route.

### Run an adoption preview

For an existing repository that needs to adopt the same portable baseline, first perform a read-only preview against an exact reviewed source revision. Review the proposed paths, ownership, conflicts, destination identity, and permissions before any apply operation.

Applying requires destination Contents:write, Workflows:write, Issues:write, and Pull requests:write. A preview is read-only and does not create a branch, commit, Issue, PR, or change repository settings. Do not treat a successful preview as evidence that an apply or merge occurred.

### Propose a shared baseline update

Shared baseline updates use a separate Preview and Apply lifecycle through the configured Gateway. The consumer does not dispatch a target-local privileged workflow or create the update commit directly.

A preview request uses the `bootstrap.adoption` operation and the `template_update_preview` sub-operation. Its result binds the exact destination base SHA and a deterministic plan digest. An Apply request uses `template_update_apply`, a fresh request ID, the same source revision, and the Preview-bound destination state.

The request contract includes these fields:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_preview",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW"
  }
}
```

The Apply request uses `"operation": "template_update_apply"` and must carry the exact `destination_base_sha` and `plan_digest` from its Preview. Its `idempotency_key` is the exact deterministic value returned by Preview, not a substituted value:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_apply",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW",
    "idempotency_key": "EXACT_IDEMPOTENCY_KEY_FROM_PREVIEW",
    "existing_pr": {
      "pull_request_number": 0,
      "tracking_issue_number": 0,
      "head_branch": "EXACT_BRANCH",
      "head_sha": "EXACT_40_CHARACTER_SHA"
    }
  }
}
```

For new changes, the Apply permission set includes Contents:write, Workflows:write, Issues:write, and Pull requests:write. Existing-PR updates use the narrower contract documented by the routing Skill. The updater preserves repository-owned files, stops on digest conflicts, rechecks the exact destination base, and verifies the resulting PR head and file contents. It does not merge or enable per-PR Auto-merge.

## Development and validation

Product implementation and technical choices remain open. When a future change modifies repository policy or automation, follow [AGENTS.md](AGENTS.md), the relevant Skill, and the owning contract before editing.

The inherited repository policy workflow runs its applicable checks on pull requests. A skipped, queued, or missing check is not a passing result. Verify the exact pull-request head and its aggregate `PR gate` before merging.
