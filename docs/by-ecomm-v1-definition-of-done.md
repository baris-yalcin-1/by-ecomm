# by-ecomm v1 Definition of Done

## 1. Purpose

This document defines the minimum completion standard for `by-ecomm` v1 backlog items, tasks, and mergeable changes.

Its purpose is to make done decisions more consistent across developer-agents, reviewers, and self-review. It is intended to improve quality without introducing unnecessary process or perfectionism.

This is a definition of real completion, not a definition of perfect implementation. A change may still have minor non-blocking improvement opportunities and be done, as long as it is safe, coherent, and practically ready to merge.

## 2. General Rule

A change is done only when it is merge-ready in terms of behavior, testing, documentation, and review readiness.

Code being written is not enough. A change is not done if important behavior is still unverified, if critical gaps are knowingly left for later, or if the current state depends on "we will fix it afterwards" to become acceptable.

## 3. Delivery Completeness

The delivered change must satisfy the defined scope of the backlog item without drifting into unnecessary extra work.

Relevant acceptance criteria must be met. The change must not be functionally half-finished, dependent on hidden TODOs, or dependent on manual explanation to cover missing behavior.

If follow-up work is needed, it is acceptable only when it is genuinely non-blocking, does not weaken the delivered behavior, and is explicitly recorded.

## 4. Specification Alignment

The change must not conflict with the relevant specification, delivery-plan expectation, or backlog intent.

When behavior is spec-driven, the implementation must follow it directly. Known deviation is acceptable only when it is intentional, clearly documented, and visible to review.

Silent divergence is not acceptable, especially in behavior, visibility rules, validation, status transitions, formatting, and persistence expectations.

## 5. Code and Design Expectations

The code must be appropriate for the task it solves.

It should preserve existing architectural boundaries, avoid unrelated edits, and avoid unnecessary complexity, abstraction, or refactoring. The result should be understandable and maintainable by the next contributor.

The standard is not "as elegant as possible." The standard is "good enough, correct enough, and clean enough to keep." It does not need to be perfect, but it must not be obviously fragile, confusing, or over-engineered.

## 6. Testing Expectations

Tests must match the risk of the change. New or changed behavior should have added or updated verification where it materially reduces uncertainty.

Relevant tests must be run before the change is called done. This does not require maximal test expansion for every small edit, but it does require a risk-based check that the changed behavior is actually validated.

If a test gap remains, it must be clear why that gap is temporarily acceptable or why the missing verification is non-blocking. Behavior changes without a verification trail should not be considered done.

## 7. Review Readiness

The change must be ready for review or self-review.

Its purpose, scope, and main risks should be easy to summarize. The change set should be reasonably scoped so the reviewer can understand the diff without unnecessary noise.

A change with a known blocking issue is not done. Non-blocking improvements may be kept separate and handled independently.

## 8. Documentation and Traceability

Relevant documentation must be updated when the change affects behavior, usage, or project understanding in a meaningful way.

The relationship between the change and its backlog item, ticket, or specification reference should be traceable. If behavior or usage changed, that change should be visible either in the appropriate document or in the review summary.

This does not mean every minor code edit requires documentation. Documentation is required when it materially helps future delivery, review, or understanding.

## 9. Not Done Means Not Done

If the build is broken, it is not done.

If critical behavior is not verified, it is not done.

If the implementation conflicts with the specification, it is not done.

If a known blocking issue remains, it is not done.

If the change only appears to work but is not yet safe to merge, it is not done.
