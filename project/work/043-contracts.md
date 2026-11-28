# 043: Contracts

| Field | Value |
| --- | --- |
| Status | Active working material / non-normative / not started |
| Work Item | `043` |
| Created | 2026-11-28 |
| Owns | The bounded review of whole-type contracts: a `contract` declaration, the `satisfies` relation, how concrete and generic types satisfy a contract, and how `requires` names one |
| Does Not Own | Member-level `abstract` roles and their fulfillment, which keep their current meaning (composition); the design of dynamic contract references, which this item must keep possible but not design; current generic, composition, and structural behavior, which stays with its owners until a promotion is authorized; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `043` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Zax has no whole-type contract. Generic constraints are `Boolean` functions or
`requires` expressions, and `abstract` roles are member-level requirements that
an `own` member places on its immediate container. To settle:

- how a `contract` is declared, and what it may hold;
- what `satisfies` means between a type and a contract, and how a type comes to
  satisfy one;
- how a generic type or function satisfies a contract;
- how `requires` names a contract; and
- how contracts relate to `abstract` roles, structural shapes, and
  compatibility posture.

### Starting input

- The maintainer likes `contract` as a type-like declaration with limitations,
  and `satisfies` as the relation. Both are starting points to refine, not
  settled syntax.
- Generics must be able to satisfy contracts, not only concrete types.
- Representative, illustrative source from the discussion that raised this
  item:

  ```zax
  // Illustrative only; no contract or satisfies syntax exists.
  Drawable :: contract {
    draw abstract : ()() readonly
    label abstract : String
  }

  drawAll$ final : (Shape : type)()(shapes : Shape[]) requires Shape satisfies Drawable = {
  }
  ```

- The same contract is later meant to support an explicitly coerced dynamic
  reference. That form is a fat reference: a data pointer plus a generated
  dispatcher, with value roles read through an offset into the data. Its
  contents are never copied, and the caller always writes the coercion. The
  maintainer's direction for it is preserved in
  `project/raw/dynamic-contract-values.md`.

### Starting boundaries

- Member-level `abstract` roles keep their current meaning. A contract must not
  turn them into inheritance, runtime interface storage, a vtable, or implicit
  dynamic dispatch.
- Dynamic contract references are a follow-on. This item must not close off
  the direction in the raw input, but it does not design dynamic dispatch,
  dispatcher layout, or its coercion syntax.
- No ABI is promised.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the issues contracts raise, and present a workable set of
decisions the maintainer can act on, each with concrete Zax examples, the
realistic options, what each costs, and a recommendation. Supporting evidence
and tensions sit underneath the decisions.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, and the writing rules.
- [Zax generics](../../language/generics.md): "Constraints", including
  "The short form" and "`requires` clauses", and "What a failed constraint
  does" - the current constraint model that contracts must fit.
- [Zax composition](../../language/composition.md): "Abstract roles and
  explicit fulfillment" and its subsections - the member-level roles a
  contract must stay distinct from.
- [Zax structural shapes and compatibility](../../language/structural-shapes-and-compatibility.md):
  "Five questions that must remain separate" and "Compatibility posture" - the
  accepted meanings of identity, shape, operation permission, and whole-type
  conformance.
- [Type parameters and generics](../raw/type-parameters-and-generics.md),
  "Whole-type abstract-contract pressure" - the existing open questions.
- [Contracts and dynamic contract values](../raw/dynamic-contract-values.md) -
  the maintainer's direction and the follow-on this item must keep possible.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax generics](../../language/generics.md), specialization ranking and
  checking generic bodies, when a contract affects ranking or body checking.
- [Zax partials](../../language/partials.md), hooks, when a partial is asked to
  help a type satisfy a contract.
- [Zax function invocation](../../language/function-invocation.md), callable
  selection, when a contract changes which overload is viable.
- [Zax transfer stances](../../language/transfer-stances.md), when a contract
  role states a stance.
- [Reflection](../raw/reflection.md), when a contract must be reflected.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Generics came from
  `project/archive/work/036-generics.md`; composition and `abstract` roles came
  from `project/archive/work/020-own-and-composition.md`.

## Working record

Not started.
