# Raw input: contract follow-ons

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on dispatch internals, contract owners and getting the concrete type back, partials and contracts, and splitting a type's implementation |
| Applies To | Questions about contracts that current design deliberately leaves open |
| Owns | Preserved direction, representative source, open questions, activation pressure, and retirement criteria for those questions |
| Does Not Own | Current contract behavior ([Zax contracts](../../language/contracts.md)); roles and fulfillment on types ([composition](../../language/composition.md#abstract-roles-and-explicit-fulfillment)); partials ([Zax partials](../../language/partials.md)) |
| Source / Provenance | Maintainer direction recorded during work item `042`; open questions and captures recorded during work item `043`, 2026-11-30; owning contract pointers and `dynamic outer cast` promoted, and their remaining questions captured, during work item `044`, 2026-12-02; static lens recovery and the recovery test settled, and the non-`loan` recovery and static owner questions captured, during work item `045`, 2026-12-05 |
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

## Recovering a value that is not `loan` from a contract owner

A contract member is always pinned, so a contract owner's pointed-to value is
`loan`, and the value recovered from it stays `loan`:

```zax
// Current design
shapeOwner : Drawable loan * dynamic unique = takeShape()
found : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
consumeCircle(found. as move)      // error: the Circle is loan
```

A heterogeneous collection of owned shapes cannot recover a `Circle` and move
it out by value. Carrying a second, hidden stance that applies only after
recovery was considered and rejected: the pointer's type would not show the
authority it grants, and it would weaken what `loan` promises.

Activate when a collection of owned values of different types needs elements
moved out by value after their concrete type is recovered. Any design must
keep the stance visible in a type.

## Static owners

Static contract owners, such as `Drawable loan * static unique`, and static
pointers to ordinary types used as owners, do not exist. Owners are stored in
members, arrays, and collections, and a collection of static owners could hold
owners for only one concrete type or containment path, which its own type
could not name. A generic parameter names it.

```zax
// Illustrative only; static owners do not exist
keepOne final : ()(shape : Drawable loan * static unique) = {
}

// Current design: the same need, written as a generic over the typed owner
keepOne$ final : (Shape : Drawable)()(shape : Shape * unique) = {
}
```

Activate when a function that takes ownership, destroys the value without
storing it, and needs a copy for each type cannot reasonably be written as a
generic.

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
