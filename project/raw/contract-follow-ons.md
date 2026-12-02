# Raw input: contract follow-ons

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on dispatch internals, owning pointers to a contract, recovering a concrete type from a contract reference, partials and contracts, and splitting a type's implementation |
| Applies To | Questions about contracts that current design deliberately leaves open |
| Owns | Preserved direction, representative source, open questions, activation pressure, and retirement criteria for those questions |
| Does Not Own | Current contract behavior ([Zax contracts](../../language/contracts.md)); roles and fulfillment on types ([composition](../../language/composition.md#abstract-roles-and-explicit-fulfillment)); partials ([Zax partials](../../language/partials.md)) |
| Source / Provenance | Maintainer direction recorded during work item `042`; open questions and captures recorded during work item `043`, 2026-11-30 |
| Supersedes | The raw input on contracts and dynamic contract values, whose settled questions now live in current design |

## Why this input exists

[Zax contracts](../../language/contracts.md) defines contract declarations,
taking contracts on, static and dynamic dispatch, contract references, and
`satisfies`. Several questions were deliberately left for later. This file
keeps them, with examples, so they are not lost.

All source here is illustrative. Forms marked as errors are errors in current
design; forms marked as invented do not exist.

## Dispatcher internals

The dispatcher is a table, one for each pair of container type and contract.
Current design promises:

- dynamic dispatch adds no storage to a container;
- a dynamic reference or pointer holds its dispatcher, and therefore takes
  more space than an ordinary one;
- a bound callable value taken from a dynamically dispatched member holds the
  dispatcher as well; and
- no ABI is promised. Dispatcher and dynamic-reference layout are fixed only
  when compiling to a defined ABI, never within one compilation.

Still open, and not programmer-visible unless an ABI is chosen:

- the dispatcher's layout and how value roles are read through it, for example
  as an offset into the container;
- whether dispatchers for one container type are shared or merged across
  contracts; and
- any further restrictions found while implementing dispatch.

C++ virtual interop remains a separate adapter and ABI concern; a dynamic
contract reference is not a C++ virtual call.

Activate when dispatch is implemented, an ABI for contracts is designed, or a
measured cost needs a layout promise.

## Recovering the concrete type

Inside code that received a contract with `as dynamic`, the concrete type of
the container is unknown, and going back to static dispatch is an error. Two
routes could recover it, and both are denied for now.

**`outer cast` from a contract reference.** It would name the container type
and member, as an outer cast does for ordinary members. For a dynamic
reference that means going from dynamic back to static. It depends on the
tracking and exact-origin model in composition, which is complex.

```zax
// Illustrative only
paint final : ()(shape : Drawable readonly loan & dynamic) = {
  circle : Circle readonly & = shape outer cast Circle.drawing          // error in current design
  maybe : Circle readonly & ? = shape tracked outer cast Circle.drawing // error in current design
  claimed : Circle readonly & = shape unsafe outer cast Circle.drawing  // invented: a conceivable unsafe form
}
```

A checked form would need a way to test the dispatcher's container type at
runtime. An `unsafe` form would trust the programmer.

**Reflection.** Asking a dynamic reference for its concrete type may belong to
reflection; see [reflection](reflection.md).

Activate when code holding a dynamic contract reference genuinely needs the
concrete container, and passing the container separately is impractical.

## Owning pointers to a contract

Current design rejects owning pointers to a contract: a contract pointer or
reference only borrows a fulfill member inside its container. The maintainer
does not consider this a permanent limit. A dynamic owning pointer could hide
its container's concrete type, provided the dispatcher also records how to
destroy and free the whole container. It would have to be dynamic, because a
static pointer has no dispatcher to hold that entry.

```zax
// Illustrative only; owning contract pointers do not exist
myCircleOwner : Circle * unique = @
shapeOwner : Drawable * unique dynamic = myCircleOwner as last   // the Circle's type is hidden
// destroying shapeOwner destroys and frees the whole Circle through the dispatcher
// a Drawable * strong dynamic pointer could share ownership by the same route
```

Questions to settle:

- which owning roles apply (`unique`, `unique shareable`, `strong`, `weak`),
  and how a control block and the dispatcher coexist;
- whether the concrete type can be restored, as the existing opaque owners
  allow, and whether that is checked or `unsafe`; this overlaps with
  [recovering the concrete type](#recovering-the-concrete-type);
- how the pointed-to container is constructed and destroyed when the contract
  member is not at offset zero; and
- whether static dispatch can ever apply, given that the concrete type is
  hidden.

Activate when a program needs to own values of many types through one
contract, for example a collection of `Drawable` owners of different concrete
types.

## Requiring a fixed function for a type's role

A contract's callable roles must be fulfilled by `final` functions, because a
`varying` slot might hold no function when the contract's code calls the role,
and every call would need an extra indirection. A role on a type, and a
hook-point role, still accept either a `final` function or a `varying` slot,
and no spelling exists for a type's role to require a fixed function: words
after a role's parameter list qualify the receiver.

```zax
// Illustrative only; neither spelling exists
StartParts :: type {
  start abstract final : ()()              // candidate: final before the colon means "fulfill with a fixed function"
}

StartFunction :: alias type ()()
OtherParts :: type {
  start abstract : StartFunction final     // candidate: name the prototype, then write type-side final
}
```

Questions: whether hook-point roles, which the type does call, should follow
the contract rule, since an empty `varying` slot in a partial raises the same
problem; and whether either spelling is worth adding.

Activate when a type's author needs every container to supply a fixed
function, or when hook-point fulfillments with `varying` slots cause problems.

## Partial members that count for `satisfies`

A partial may add a contract fulfill member, but that member never counts
toward `satisfies` and the `as static` shorthand never finds it. A
generic's `requires` is worked out once per type and reused everywhere,
including in generic code that has no grant for the partial, so it cannot
depend on grants.

```zax
// Current design
MyDrawing :: partial Library.MyCatalog {
  drawing static fulfill : Drawable
  // ... fulfillments
}

drawAll(myCatalogs)      // error: MyCatalog does not satisfy Drawable
```

Making it count needs one answer everywhere. One possibility, raised by the
maintainer and not endorsed as the right approach: a type names, up front,
the partials it expects, and the type is not complete until those partials
are resolved. Every use then sees the same type.

```zax
// Illustrative only; the clause naming expected partials is invented
MyCatalog :: type seal open storage expects partial MyDrawing {
  // ...
}

drawAll(myCatalogs)      // would be fine: MyCatalog is complete only with MyDrawing
```

Another possibility is a program-wide, acknowledged exposure of the partial,
similar in spirit to `expose partial` in an import injection.

Activate when a library type must be used with a generic constrained by a
contract its author did not fulfill.

## Splitting a type's implementation across partials

A type author may want to split a large type into segments, so that not every
fulfillment sits in one definition. Today a partial cannot fulfill a role of a
member the type itself declares, because a type must be complete in its own
module.

```zax
// Current design
MyEditor :: type {
  doc static fulfill : Document
}

MyEditorSaving :: partial MyEditor {          // same module as MyEditor
  save final fulfill doc : ()() = {           // error: doc is MyEditor's own member
  }
}
```

Partials in the type's own module are included automatically, so a future
design could relax the rule for them. The concern is the goal, splitting a
type's implementation, not this mechanism; another design may serve it
better.

Activate when a type's fulfillments grow large enough that one definition is
hard to read or maintain.

## Retirement

Move each item into its owner when it is designed (contracts, composition,
partials, reflection, or an ABI owner), or record its rejection. Retire this
file when every item is resolved.
