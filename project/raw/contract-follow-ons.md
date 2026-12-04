# Raw input: contract follow-ons

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on dispatch internals, contract owners and getting the concrete type back, partials and contracts, and splitting a type's implementation |
| Applies To | Questions about contracts that current design deliberately leaves open |
| Owns | Preserved direction, representative source, open questions, activation pressure, and retirement criteria for those questions |
| Does Not Own | Current contract behavior ([Zax contracts](../../language/contracts.md)); roles and fulfillment on types ([composition](../../language/composition.md#abstract-roles-and-explicit-fulfillment)); partials ([Zax partials](../../language/partials.md)) |
| Source / Provenance | Maintainer direction recorded during work item `042`; open questions and captures recorded during work item `043`, 2026-11-30; owning contract pointers and `dynamic outer cast` promoted, and their remaining questions captured, during work item `044`, 2026-12-02 |
| Supersedes | The raw input on contracts and dynamic contract values, whose settled questions now live in current design |

## Why this input exists

[Zax contracts](../../language/contracts.md) defines contract declarations,
taking contracts on, static and dynamic dispatch, contract references and
contract lenses, owning contract pointers, `dynamic outer cast`, and
`satisfies`. Several questions were deliberately left for later. This file
keeps them, with examples, so they are not lost.

All source here is illustrative. Forms marked as errors are errors in current
design; forms marked as invented do not exist.

## Dispatcher internals

The dispatcher is a table, one for each fulfill member: a type with two
fulfill members of the same contract has two dispatchers. Current design
promises:

- dynamic dispatch adds no storage to a container;
- a dynamic reference or pointer holds its dispatcher, and therefore takes
  more space than an ordinary one;
- a bound callable value taken from a dynamically dispatched member holds the
  dispatcher as well;
- a dispatcher can also hold where the original value starts relative to the
  contract member, the original type's destructor and how to free it, and the
  check that `dynamic outer cast` uses; and
- no ABI is promised. Dispatcher and dynamic-reference layout are fixed only
  when compiling to a defined ABI, never within one compilation.

Still open, and not programmer-visible unless an ABI is chosen:

- the dispatcher's layout and how value roles are read through it, for example
  as an offset into the container; one possible layout reserves the first
  entries for the owner and recovery entries, so that the first role entry
  comes third;
- whether dispatchers for one container type are shared or merged across
  contracts;
- how `dynamic outer cast` checks the type when one dispatcher has copies in
  separately linked code. The check must still succeed for every copy, so
  current design promises a correct check, not a single pointer comparison;
  and
- any further restrictions found while implementing dispatch.

C++ virtual interop remains a separate adapter and ABI concern; a dynamic
contract reference is not a C++ virtual call.

Activate when dispatch is implemented, an ABI for contracts is designed, or a
measured cost needs a layout promise.

## Getting the concrete type back from a static contract lens

Current design gets the original value back only from a dynamic contract lens,
with `dynamic outer cast`. A static contract reference has no dispatcher, so
the cast is an error there:

```zax
// Current design
measureAgain final : ()(shape : Drawable readonly loan & static) = {
  circle : Circle readonly loan & ? = shape dynamic outer cast Circle   // error: shape has no dispatcher
}

// Illustrative only; no static form exists
measureOnce final : ()(shape : Drawable readonly loan & static) = {
  circle : Circle readonly loan & ? = shape static outer cast Circle    // invented
}
```

It is possible in principle: every copy of a function with a `& static`
parameter knows its concrete type, so each copy could decide the cast at
compile time. Two reasons keep it out for now:

- a conversion that "fails" at compile time is strange. Code built for each
  concrete type should test the type with compile-time `if` tests, whose
  untaken branches compile away, rather than cast and check for absence;
- static owners, such as a `Drawable loan * static unique`, would need a
  separate compiled copy of the code for each pointer use and each contained
  contract type. That amount of forked code is the larger concern.

In composition, an outer cast that is proved false is a compile error. A
static form would have to give absence or vacancy instead, or every copy for
another type would fail to compile.

Activate when a program needs the concrete type in code built for each type,
and a generic or a dynamic contract lens cannot express it.

## A test before getting the concrete type back

`dynamic outer cast` has no separate test. The cast's optional or vacant
result already is the test, at the same cost of one dispatcher check, and an
owner written `as move` stays usable when the type does not match:

```zax
// Current design
found : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
// vacant on a mismatch, and shapeOwner still owns the shape

// Illustrative only; no such test exists
if shapeOwner is dynamic outer Circle {
  circleOwner : Circle loan * unique = shapeOwner dynamic outer cast Circle as last
}
```

A test would help in two narrow cases: an owner declared `* last`, which can
only be written `as last` and is left usable only for destruction after a
failed cast; and code that wants to decide a transfer, based on the type and
other conditions, before any ownership moves.

Activate when real code needs either case.

## Erasing a contract owner into `OpaqueOwner`

Current design lets an owning contract pointer be erased into an
`OpaqueOwner`. The opaque owner keeps the interior target, as it does for any
interior pointer, and recovery to a contract owner is expected to restore the
dispatcher:

```zax
// Illustrative only; the recovery details are not designed
shapeOwner : Drawable loan * dynamic strong = inner mySharedCircle.drawing as dynamic
opaque : OpaqueOwner strong = shapeOwner
again : Drawable loan * dynamic strong = opaque   // restores the dispatcher?
back : Circle * strong = opaque                   // the whole Circle, or a mismatch?
```

Still open: what the opaque owner's type witness records (the original type,
the fulfill member, or both), and which typed or contract destinations
recovery accepts.

Activate when a program erases contract owners, or when `OpaqueOwner` layout
is designed.

## A shorter spelling for a vacant contract pointer

A vacant contract pointer is formed from a vacant typed pointer, because
something has to supply the dispatcher and the Nothing instance:

```zax
// Current design
emptyShape : Drawable loan * dynamic unique = (: Circle * unique).drawing as dynamic as last

// Illustrative only; invented shorthand
emptyShape : Drawable loan * dynamic unique = nothing Circle
```

A shorthand must mean exactly the same as the long form: a vacant owner with
`Circle`'s dispatcher. `Circle as nothing` was also raised and is less
suitable: `as` after a value means a stance, a dispatch choice, or a
conversion, and here it would be applied to a type instead.

Activate when the long form is a burden in real code.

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
