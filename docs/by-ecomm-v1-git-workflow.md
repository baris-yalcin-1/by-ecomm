# by-ecomm v1 Git Workflow

## 1. Purpose

This document defines the expected Git workflow for `by-ecomm` v1.

The goal is to keep collaboration, traceability, reviewability, and delivery speed in balance. The process should be clear enough for a new contributor to follow without guesswork, but light enough to avoid slowing down normal delivery.

This is a good-enough process for a small team or a solo contributor working from a backlog and sprint plan. It is not intended to introduce heavy ceremony, complex branch models, or approval layers that do not add practical value.

## 2. Branching Strategy

The repository uses a simple short-lived branch model.

- `main` is the integration branch and must remain clean, buildable, and shareable.
- All implementation work must happen on short-lived branches created from `main`.
- A branch should usually map to one backlog item, one small deliverable, or one clearly related slice of work.
- Work should be merged back frequently. Avoid long-running branches that drift from `main` and become difficult to review.

This aligns with sprint and backlog-based delivery: backlog items are implemented in small branches, reviewed or self-reviewed, merged, and then closed in a steady flow.

Do not introduce GitFlow-style release branches, long-lived integration branches, or parallel permanent streams unless there is a specific project need and the team agrees on it explicitly.

## 3. Branch Naming

Branch names must be short, readable, and descriptive. Use lowercase kebab-case.

Recommended format:

- `<type>/<ticket-or-backlog-id>-<short-description>`

Recommended branch types:

- `feature`
- `fix`
- `docs`
- `chore`

Examples:

- `feature/byev1-123-user-create-api`
- `fix/byev1-145-delete-visibility`
- `docs/byev1-090-git-workflow`
- `chore/byev1-101-gradle-wrapper`

Rules:

- Include the ticket or backlog ID when one exists.
- Keep the description short and outcome-oriented.
- Do not use vague names such as `test`, `updates`, or `work`.
- Do not overload one branch with multiple unrelated tasks.

If no ticket exists yet, use a short descriptive suffix and record the backlog linkage in the PR or pre-merge notes as soon as possible.

## 4. Commit Rules

Commits must be small, meaningful, and easy to review.

- One commit should represent one coherent change.
- Do not mix unrelated refactoring, formatting, and behavior changes in the same commit.
- Keep intermediate noise out of the final branch history when possible.
- Before opening a PR or merging directly after review, clean up obvious WIP-only commits if that improves reviewability.

Temporary WIP commits are acceptable during active development, especially on a personal branch. They should not dominate the branch history once the change is ready for review or merge.

Recommended commit style:

- Use a short imperative subject line.
- Add a short body only when context, rationale, or tradeoffs are not obvious from the diff.
- Prefer a light conventional style, but keep it practical rather than strict.

Suggested subject patterns:

- `feat: add user create API endpoint`
- `fix: exclude deleted users from repository reads`
- `docs: define by-ecomm v1 git workflow`
- `chore: update Gradle wrapper`

Examples with body:

```text
fix: enforce passive-only delete transition

Align delete behavior with the v1 specification and prevent
ACTIVE -> DELETED transitions through the application service.
```

```text
feat: add reference data listing use case
```

## 5. Pull Request Rules

Pull requests must stay reviewable. Prefer small to medium PRs over large multi-topic batches.

- A PR should usually cover one backlog item or one tightly related slice of work.
- Avoid the pattern of keeping work local for too long and opening one large PR at the end.
- If a task is still in progress but early feedback would help, open a draft PR.
- Split oversized work into smaller PRs when the slices can stand on their own.

When working in a shared repository, use the PR as the normal review and merge unit. When working solo, use the same structure as a pre-merge change summary and checkpoint, even if no separate reviewer is involved.

Each PR description or pre-merge note should include at minimum:

- purpose
- scope
- test or verification notes
- risk, limitations, or open points

Recommended additions:

- backlog or ticket reference
- spec reference when behavior is driven by [docs/by-ecomm-v1-spec.md](docs/by-ecomm-v1-spec.md)
- delivery-plan reference when the change maps to a sprint slice in [docs/by-ecomm-v1-delivery-plan.md](docs/by-ecomm-v1-delivery-plan.md)

Practical PR or pre-merge note template:

```text
Purpose
- Implement user deactivation use case and API exposure

Scope
- application service
- REST controller and DTO mapping
- related tests

Verification
- ran application tests for deactivation flow
- verified API error mapping for invalid transition

Risk / Open Points
- conflict handling depends on final repository adapter behavior
```

## 6. Review Expectations

The purpose of review is not to hunt for minor imperfections. It is to check whether the change is correct, safe enough, aligned with the specification, and maintainable over time.

Review may be performed by another contributor or as a self-review before merge. In both cases, the goal is the same: decide whether the change is good enough to merge, or whether there is a real issue that must be addressed first.

Expected review focus:

- behavior correctness
- spec alignment
- architectural boundary violations
- test gaps
- accidental complexity
- regression risk

Feedback should clearly distinguish blocking and non-blocking comments.

Blocking feedback means:

- the behavior is incorrect
- the implementation violates the spec or agreed design
- the change introduces material regression risk
- an important test is missing for a risky path
- the code adds avoidable complexity that materially harms maintainability

Non-blocking feedback means:

- readability suggestions
- naming improvements
- small refactoring ideas
- optional cleanup that can be handled now or later

Use explicit labels when possible:

- `blocking:` for must-fix issues before merge
- `non-blocking:` for suggestions or follow-up improvements

The same distinction applies in self-review: blocking points must be fixed before merge, while non-blocking points can be addressed immediately or captured as follow-up work.

Review tone and notes should remain constructive, direct, and practical. The intent is to reduce risk and improve clarity, not create unnecessary friction.

## 7. Merge Strategy

The default merge approach for feature work is squash merge.

Why:

- it keeps `main` history compact and readable
- it reduces noise from temporary branch-level commits
- it preserves a clear connection between merged work and backlog items
- it works well for both shared delivery and solo delivery

Before merge:

- the branch should be updated with the latest `main` when needed
- conflicts must be resolved by the branch owner
- blocking review or self-review comments must be resolved
- minimum safety checks must be completed

`main` should reflect clean, understandable delivery steps rather than raw development history.

## 8. Working Agreement

The following habits keep work moving without adding heavy process, whether the repository is shared or primarily maintained by one person.

- Do not revert or overwrite changes that are not yours unless there is clear agreement.
- Do not add unrelated refactors to a task branch unless they are required to complete the task safely.
- Do not expand a PR or branch beyond the original task scope just because related ideas appeared during implementation.
- If a change affects specification interpretation, delivery planning, or architectural boundaries, call that out in the PR or pre-merge notes.
- Keep branches short-lived and scoped to the task they were created for.
- Prefer incremental mergeable progress over hidden long-running work.
- If implementation details changed from the backlog expectation, document that briefly in the PR or pre-merge notes.
- Raise uncertainty early when behavior, scope, or boundary decisions are unclear.

If the work is solo, these rules still apply as personal discipline: keep scope controlled, document meaningful deviations, and avoid creating avoidable cleanup for your future self.

The working rule is simple: optimize for clean delivery, understandable history, and low review friction.

## 9. Minimum Safety Checks

Before merge, the branch should meet the minimum checks below.

- Relevant tests were run for the changed behavior.
- The affected build or module path passes at a basic level.
- New or changed behavior is explained in the PR description or pre-merge notes.
- Documentation is updated when behavior, usage, or team process changed.
- Reviewer-visible or self-review-visible risks or open points are called out explicitly.
- The change does not include unrelated edits that make review harder.

These checks are intentionally light. They are the minimum discipline required to protect quality without slowing delivery unnecessarily.
