# 045: Dynamic pointers and placement information

| Field | Value |
| --- | --- |
| Status | Active working material / non-normative / not started |
| Work Item | `045` |
| Created | 2026-12-04 |
| Owns | The bounded re-examination of how a pointer or reference can know more than its address: whether `dynamic` should become a general pointer and reference property carrying a static description of where its target sits, what that would mean for `outer tracked`, outer and inner casts, the opaque facilities, and claims, and how its representation costs are chosen |
| Does Not Own | Current behavior, which stays with its owners until a promotion is authorized: contracts and contract owners ([contracts](../../language/contracts.md)), outer casts and `outer tracked` ([composition](../../language/composition.md#outer-casting-to-an-immediate-container)), pointer roles, interior pointers, and opaque facilities ([pointers, allocation, and arenas](../../language/pointers-and-arenas.md)); any ABI; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `045` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Several current features attach information to a pointer, a reference, or a
value so that code can learn more than an address tells it:

- `outer tracked` stores hidden placement metadata inside every value of a
  type, so `tracked outer cast` works from any reference;
- a control block (`shareable`, `strong`, `weak`) knows the allocation root
  and its type, which enables interior pointers and outer casts on managed
  pointers;
- a `dynamic` contract lens carries a dispatcher, a static per-fulfill-member
  table that can find, destroy, and free the original value and check its
  type for `dynamic outer cast`;
- `OpaqueOwner`, `OpaqueObserver`, and `OpaqueReferenceObserver` carry a
  private record of the erased type.

The maintainer asks whether these are, in effect, forms of one "fat pointer"
idea, and whether a more general `dynamic`, available on any pointer or
reference rather than only on contracts, could replace `outer tracked` and
unify the others. The work must re-examine the tradeoffs and run through the
implications. It must not assume that the generalization is the right
approach.

### Starting input

- The maintainer's framing: `shareable` and `dynamic` may both be ways of
  saying "fat pointer", and API uniformity depends on whether they are. Going
  inner, outer, or `tracked` all hinge on the fat-pointer idea, and contracts
  have the same concern.
- A general dynamic pointer would carry a static description of its target's
  placement, so an outer cast would need no per-value `outer tracked` data.
  A plain pointer could become dynamic only where its origin is known (inside
  a container or not, and by which path).
- An empty contract was raised as a possible replacement for the opaque
  facilities, with the noted limit that it works only for types that declare
  the contract.
- A shared dynamic pointer may be "very fat" (address, control block, and
  dispatcher) or "fat" (for example, reaching the control block or the
  dispatcher through other data). The maintainer's position: this is a
  compiler tradeoff, possibly CPU-dependent (a target with many registers may
  favor one representation), and the result is compiler and target defined
  behavior, not undefined behavior, possibly with the choice exposed to the
  programmer.
- Performance matters to the language structure: a design that is clean on
  paper but performs badly is not acceptable, so representation consequences
  must be traced.
- Carried from 044, unresolved:
  - when the compiler can prove the original type, is a `safe<exact-origin>`
    claim on `dynamic outer cast` reported as redundant, as it is for
    composition's `outer cast`?
  - when the compiler can prove the original type, does a plain
    `dynamic outer cast` stay optional (as `dynamic` promises a run-time
    check) or become non-optional?
- Representative, illustrative source from the closing discussion of 044:

  ```zax
  // Illustrative only; general dynamic pointers do not exist
  myCar : Car
  engineView : Engine readonly loan & dynamic = myCar.engine as dynamic   // carries "Car.engine"
  carAgain : Car readonly loan & ? = engineView dynamic outer cast Car    // no outer tracked on Engine
  ```

### Starting boundaries

- Current contract, outer-cast, pointer, and opaque behavior keeps its
  meaning until a promotion is authorized.
- No ABI or exact layout is promised; the language may describe what a
  pointer carries and the qualitative costs without promising a word count.
- Representation choices must not introduce undefined behavior; where a
  choice is left to the compiler and target, programs must behave the same
  apart from size and speed.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the decisions this question raises, each with concrete Zax
examples, the realistic options (including keeping `outer tracked`), what
each costs in programmer-visible behavior and performance, and a
recommendation.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, the writing rules, and the review
  prompts.
- [Zax composition](../../language/composition.md): "Outer casting to an
  immediate container" and all its subsections - the current outer-cast,
  proof, tracking, claim, and container-stance rules, and `outer tracked`
  costs.
- [Zax contracts](../../language/contracts.md): "Static and dynamic
  dispatch", "Owning a value through a contract", and "Getting the concrete
  type back" - the dispatcher, contract owners, and `dynamic outer cast`.
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md):
  "Pointer ownership roles", "Ownership transitions", "Type-erased ownership
  and observation", "Interior pointers", and "Costs" - control blocks, interior
  targets, opaque facilities, and the current representation statements.
- [Zax structural shapes and compatibility](../../language/structural-shapes-and-compatibility.md):
  "`outer tracked` participates in structure" - what removing per-value
  tracking would remove.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax safety and analysis](../../language/safety-and-analysis.md), when
  `safe<exact-origin>`, `safe<opaque-type>`, or proof rules are in question.
- [Zax function invocation](../../language/function-invocation.md), when
  `tracked via` or routed outer results are affected.
- [Zax type definitions](../../language/type-definitions.md), when the
  `outer tracked` type declaration is affected.
- [Zax intent acknowledgements](../../language/intent-acknowledgements.md),
  when `intent<redundant-outer-tracking>` is affected.
- [Zax lifetimes and references](../../language/lifetimes-and-references.md),
  when dynamic references change reference origins or renewal.
- [Zax operator catalog](../../language/operator-catalog.md), when new or
  changed forms need grouping rules.
- [Pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md), when
  managed-pointer or `OpaqueOwner` layout, thread transfer, or opaque recovery
  is in question.
- [Contract follow-ons](../raw/contract-follow-ons.md), "Dispatcher
  internals", when dispatcher identity or layout is in question.
- [What compilers must agree on](../raw/compiler-agreement-principle.md), when
  a compiler's own analysis or representation choice could change which
  programs are accepted.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Contract owners and `dynamic outer cast`
  came from `project/archive/work/044-contract-ownership.md`; outer casting and
  `outer tracked` from `project/archive/work/020-own-and-composition.md`.

## Working record

Not started.
