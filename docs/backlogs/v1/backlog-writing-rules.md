# by-ecomm v1 Backlog Writing Rules

## 1. Purpose

This document defines the writing standard for `by-ecomm` v1 backlog items.

Its purpose is to make backlog items more consistent, implementation-ready, and review-friendly before work is delegated to a developer-agent or taken by a contributor directly. It is intended to reduce avoidable ambiguity, not to introduce heavy project management.

The standard is suitable for a small team or a solo contributor working with review or self-review. Sprint backlog files should build on this document so that items are written at a similar quality and detail level.

## 2. General Rule

A good backlog item is neither too abstract nor too prescriptive.

It should give enough direction for a developer-agent or contributor to understand what must be delivered, why it matters, and what conditions define done. It should not dictate the full implementation step by step unless a constraint is genuinely required.

A backlog item must stay aligned with the specification and delivery plan, but it must not try to replace them. The specification remains the source of truth. The backlog item should extract the relevant delivery slice and make it executable.

## 3. What a Good Backlog Item Must Contain

Every backlog item must include the minimum information required to start implementation and support review or self-review.

Required fields:

- `ID`
- `Title`
- `Purpose`
- `Scope`
- `Acceptance Criteria`

Conditionally required fields:

- `Dependencies`
  Include when the item depends on another backlog item, shared module, migration, interface, or delivery sequence constraint.
- `Out of Scope`
  Include when the boundary is easy to misunderstand or when adjacent work is likely to be pulled in by accident.
- `Notes / Risks`
  Include when there is a meaningful implementation risk, interpretation risk, or reviewer concern that should stay visible.

Field expectations:

- `ID` must be unique within the sprint backlog and stable enough to reference in branches, notes, or review.
- `Title` must describe the delivery outcome, not a vague activity.
- `Purpose` must explain why the item exists and what delivery problem it solves.
- `Scope` must state the intended implementation slice in practical terms.
- `Acceptance Criteria` must define the observable conditions for calling the item done.
- `Dependencies` must make blocking relationships visible.
- `Out of Scope` must protect the item from accidental expansion.
- `Notes / Risks` should capture only useful context, not general commentary.

## 4. What a Backlog Item Must Not Do

A backlog item must not:

- copy large sections of the specification into the sprint backlog
- drown the item in unnecessary implementation detail
- combine multiple unrelated deliverables into one item
- replace acceptance criteria with vague expectations
- rely on escape phrases such as `cleanup later`, `if needed`, or `handle edge cases`
- leave the done threshold open to interpretation

If a rule is already well defined in the specification, reference it or restate only the part that is necessary for execution and review. The backlog item should clarify the slice, not duplicate the full source material.

## 5. Standard Backlog Item Template

Use the following template for sprint backlog files.

```md
### `<ID>` - <Short outcome-oriented title>

**Purpose**  
<Why this item exists and what delivery outcome it supports>

**Scope**
- <Concrete in-scope delivery point>
- <Concrete in-scope delivery point>
- <Concrete in-scope delivery point>

**Acceptance Criteria**
- <Observable and reviewable result>
- <Observable and reviewable result>
- <Observable and reviewable result>

**Dependencies**
- <Blocking dependency or `None`>

**Out of Scope**
- <Explicit non-goal or `None`>

**Notes / Risks**
- <Useful context, risk, or `None`>
```

## 6. Writing Guidance

Write titles as delivery outcomes, not work labels. Prefer `Add user deactivation application use case` over `Work on deactivate flow`.

Keep `Purpose` short and meaningful. One brief paragraph is usually enough. It should explain the reason for the item, not restate the title with different words.

Write `Scope` as concrete delivery bullets. Each bullet should describe an expected slice of work or behavior boundary that a contributor can act on. Avoid mixing scope with acceptance language. Scope says what the item covers; acceptance criteria say how completion will be judged.

Leave room for implementation judgment. A good backlog item should guide the contributor without prescribing internal code structure line by line unless that structure is required by architecture or specification constraints.

Use outcome-oriented language. Prefer statements about delivered behavior, exposed capability, validation boundary, or reviewable result over statements about effort or intention.

Prefer testable and reviewable wording. If a reviewer cannot tell whether the item was completed from the diff, behavior, or verification notes, the item is too vague.

## 7. Acceptance Criteria Guidance

Acceptance criteria must be observable, measurable, and relevant to the actual slice being delivered.

Where applicable, criteria should make the following visible:

- behavior that must succeed
- validation that must reject invalid input or invalid state
- visibility rules about what is returned, hidden, or excluded
- error handling and mapping expectations
- persistence effects when data creation, update, or storage rules matter
- API or CLI behavior when the item changes channel-facing behavior

Avoid vague phrases such as `works correctly`, `handles errors properly`, or `supports edge cases`. State what must happen instead.

If a behavior is risky or easy to miss, write it explicitly. This includes rules around status transitions, deleted-user visibility, validation after patch merge, exact-match filtering, and channel-specific output behavior when relevant to the item.

Carry forward critical rules from the specification only as far as needed for the item to be implementable and reviewable. Do not paste the full specification into the backlog item.

## 8. Sizing and Slicing Guidance

A backlog item should be small enough to implement, review, and merge without excessive context switching or hidden risk.

An item is probably too large if:

- it spans multiple loosely related behaviors
- it requires a large cross-module change with no clear center
- it is difficult to summarize in a short review note
- it would likely produce a noisy or hard-to-review diff

Split an item when one part can be delivered and reviewed independently, or when the item mixes different concerns such as business rules, persistence wiring, and channel exposure without a clear single slice.

Prefer slicing around one clear behavior, one use case, one adapter boundary, or one deliverable that produces a meaningful increment. This fits the sprint plan better and supports short-lived branches and reviewable merges.

Do not split work into mechanical micro-tasks with no standalone delivery value. The target is reviewable progress, not administrative fragmentation.

## 9. Definition of Ready for Implementation

A backlog item is ready for implementation when its purpose is clear, its scope is clear, and its acceptance criteria make the done threshold reviewable.

At minimum, a ready item must:

- have a clear delivery purpose
- have an explicit implementation scope
- include acceptance criteria
- make important dependencies visible
- have an understandable relationship to the specification and delivery plan

If a contributor or developer-agent would still have to guess what the item is really asking for, the item is not ready yet.

Do not send an item to implementation just because the topic is known. If the slice, outcome, or acceptance threshold is still unclear, tighten the backlog item first. A short refinement pass is cheaper than avoidable rework.
