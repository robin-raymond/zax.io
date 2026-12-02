# 044: Contract ownership and type recovery

| Field | Value |
| --- | --- |
| Status | Active working material / non-normative / not started |
| Work Item | `044` |
| Created | 2026-12-01 |
| Owns | The bounded review of owning pointers to a contract and of recovering a concrete type from a contract reference or pointer |
| Does Not Own | Borrowing contract references and pointers, `static` and `dynamic` dispatch, fulfill members, and `satisfies`, which keep their current meaning ([contracts](../../language/contracts.md)); dispatcher layout and any ABI; the other questions in `project/raw/contract-follow-ons.md`; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `044` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Current contracts only borrow: a contract reference or pointer is always
`loan`, and `unique`, `strong`, `weak`, and raw `move` or `last` pointers to a
contract are rejected because they are not designed. Code that holds a dynamic
contract reference also cannot get back to the container's concrete type:
`outer cast` from a contract reference is an error. To settle:

- whether, and how, an owning pointer to a contract can exist, and which
  owning roles it supports;
- what a dispatcher must provide for an owner to destroy and free the whole
  container whose type it hides;
- whether, and how, a contract reference or owner can be turned back into the
  container's concrete type, checked or `unsafe`, including `outer cast` from
  a contract reference; and
- how both interact with stances, control blocks, and the existing opaque
  owners.

### Starting input

- The maintainer considers owning contract pointers possible and wants them
  reasoned out from the contract concepts already accepted: an owner would
  hide its container's type, and the dispatcher would also record how to
  destroy and free the whole container.
- Such an owner must use dynamic dispatch, because a static reference or
  pointer has no dispatcher to hold that information.
- Recovering the concrete type is expected to work in a similar way to the
  existing opaque owners, which hide a type and can restore it.
- Owning pointers and recovery belong together because both depend on the
  dispatcher knowing the container's concrete type.
- Representative, illustrative source preserved from the raw input:

  ```zax
  // Illustrative only; owning contract pointers do not exist
  myCircleOwner : Circle * unique = @
  shapeOwner : Drawable * unique dynamic = myCircleOwner as last   // the Circle's type is hidden
  // destroying shapeOwner destroys and frees the whole Circle through the dispatcher

  paint final : ()(shape : Drawable readonly loan & dynamic) = {
    circle : Circle readonly & = shape outer cast Circle.drawing     // error in current design
  }
  ```

### Starting boundaries

- Borrowing contract references and pointers, `static` and `dynamic`
  dispatch, fulfill members, and `satisfies` keep their current meaning.
- No dispatcher layout and no ABI is promised.
- A recovered concrete reference or owner must not allow more than the
  contract reference or owner it came from; the written stance is the limit.
- The other questions in `project/raw/contract-follow-ons.md` (dispatcher
  internals, partial members counting for `satisfies`, splitting a type's
  implementation across partials, and fixed-function roles) stay there unless
  a consequence of this work requires one of them.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the issues owning contract pointers and type recovery raise,
and present a workable set of decisions the maintainer can act on, each with
concrete Zax examples, the realistic options, what each costs, and a
recommendation. Supporting evidence and tensions sit underneath the decisions.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, the writing rules, and the review
  prompts.
- [Zax contracts](../../language/contracts.md) - the accepted contract model
  this work extends, especially "Static and dynamic dispatch", "Passing a
  contract to a function", "Restricting the dispatch a parameter accepts",
  "What a contract can never be", and "Boundaries and maturity".
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md):
  "Which pointers own what they point to", "Pointer ownership roles",
  "Ownership transitions", and "Type-erased ownership and observation" - the
  owning roles, control blocks, and opaque owners this work must fit.
- [Zax composition](../../language/composition.md): "Outer casting to an
  immediate container" and its subsections - the existing outward cast, its
  proof, tracking, and claimed forms.
- [Contract follow-ons](../raw/contract-follow-ons.md): "Owning pointers to a
  contract" and "Recovering the concrete type" - the preserved direction and
  questions.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax transfer stances](../../language/transfer-stances.md), when an owner's
  stance or a transfer into or out of a contract owner is in question.
- [Zax lifetimes and references](../../language/lifetimes-and-references.md),
  "Contract members" and outer casts, when recovery affects reference origins.
- [Zax construction and destruction](../../language/construction-and-destruction.md),
  when destroying a container through an owner raises lifecycle questions.
- [Zax safety and analysis](../../language/safety-and-analysis.md), when a
  recovery form needs a `safe<...>` claim or an `unsafe` operation.
- [Reflection](../raw/reflection.md), when recovery is better expressed as a
  reflection query.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Contracts came from
  `project/archive/work/043-contracts.md`.

## Working record

Not started.
