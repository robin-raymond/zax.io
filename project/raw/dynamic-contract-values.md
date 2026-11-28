# Raw input: contracts and dynamic contract values

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work defining whole-type contracts, contract-based generic constraints, and explicitly dispatched contract references |
| Applies To | A `contract` declaration, a `satisfies` relation, generic types and functions that satisfy contracts, and dynamic references dispatched through a contract |
| Owns | Preserved maintainer direction, representative source, open questions, activation pressure, and retirement criteria |
| Does Not Own | Current member-level `abstract` roles and fulfillment ([composition](../../language/composition.md#abstract-roles-and-explicit-fulfillment)); current generic constraints and `requires` ([generics](../../language/generics.md#constraints)); the existing whole-type contract questions in [type parameters and generics](type-parameters-and-generics.md#whole-type-abstract-contract-pressure) |
| Source / Provenance | Maintainer discussion recorded during work item `042`, 2026-11-28 |

## Why this input exists

Zax chooses between two costs for code that works with many types. A generic
instantiates once per type: there is no dispatch cost, but each instantiation
adds code. A dynamic reference is written once and calls through a table: the
code is smaller, but every call is indirect. Today Zax offers only the first,
through constraint functions and `requires`.

The maintainer's direction is that one declared contract should serve both.
A generic may require that a type satisfies the contract. Separately, a
programmer may explicitly coerce a value of a satisfying type into a dynamic
reference of the contract, and pass that to a function written once.

Nothing here is current design, and none of the syntax is settled.

## Maintainer direction to preserve

- **`contract` and `satisfies` are good starting concepts.** A `contract` is
  type-like, with limitations. `satisfies` names the relation between a type
  and a contract.
- **Generics take part too.** Generic types and functions must be able to
  satisfy contracts, not only concrete types.
- **A dynamic value is a fat reference.** It holds a pointer to the data and a
  pointer to a dispatcher. The compiler generates the dispatcher as static
  helper data, one for each pair of concrete type and contract. The data
  pointer is effectively the bound receiver, as in bound callable storage.
- **Stored-value roles are reached through the dispatcher,** as an offset into
  the data pointer. The value lives in the original instance's storage.
- **Only the reference can be copied.** A dynamic reference may be copied,
  passed, and stored like any reference, under the ordinary loan and tracking
  rules. The contents behind it are never copied through it. It is a tracked
  reference to the original instance, so the dispatcher needs no copy, move,
  or destruction entries.
- **Coercion is explicit.** Even when a parameter accepts a dynamic reference
  that the argument's type could satisfy, the caller writes the coercion, in
  the same spirit as writing `last`. The contract name may be inferred from the
  parameter when the call is otherwise unambiguous.
- **No ABI is promised.** Dispatcher and fat-reference layout are fixed only
  when compiling to a defined ABI, never inside one compilation.
- **Some restrictions are acceptable.** Exactly what may and may not be
  dispatched is for future work.

## Representative source

Illustrative only; no `contract`, `satisfies`, or `dynamic` syntax exists.

```zax
Drawable :: contract {
  draw abstract : ()() readonly
  label abstract : String
}

Circle :: type {
  radius : Float
  caption : String
  // ... Circle declares that it satisfies Drawable, by some future form
}

// Static: one instantiation per satisfying type, no dispatch cost
drawAll$ final : (Shape : type)()(shapes : Shape[]) requires Shape satisfies Drawable = {
}

// Dynamic: written once; each call goes through the dispatcher
drawOne final : ()(shape : Drawable dynamic readonly &) = {
  shape.draw()                     // an indirect call
  text := shape.label              // read through an offset into the data pointer
}

drawOne(myCircle)                  // error: the caller must ask for dynamic dispatch
drawOne(myCircle as dynamic)       // valid: the contract comes from the only candidate
```

When overloads would accept different contracts, the caller names the
contract:

```zax
drawTwice final : ()(shape : Drawable dynamic readonly &) = {
}
drawTwice final : ()(shape : Printable dynamic readonly &) = {
}

drawTwice(myCircle as dynamic)            // error if Circle satisfies both: name the contract
drawTwice(myCircle as Drawable dynamic)   // valid
```

## Open questions

- **The contract form.** How a contract is written, and how it relates to
  member-level `abstract` roles, structural shapes, and compatibility posture.
  The existing questions in
  [type parameters and generics](type-parameters-and-generics.md#whole-type-abstract-contract-pressure)
  still apply: nominal, structural, or explicit fulfillment; which names,
  qualifiers, stances, and labels participate; checking a generic body once
  against a contract; and contract evolution.
- **How a type declares that it satisfies a contract,** and how a generic type
  satisfies one, for example for every instantiation or only for some.
- **Which roles can be dispatched.** Candidates for restriction:
  - generic callables, since each instantiation is a separate function;
  - roles whose result is the concrete type, such as `self` or `outer`;
  - compile-time-only functions;
  - value roles fulfilled by a routed or computed value, which has no offset
    in the data.

  Either the contract marks which roles can be dispatched, or the coercion is
  an error that names the role that blocks it.
- **Contract inference at the call.** `as dynamic` takes its contract from the
  parameter when exactly one candidate accepts a dynamic argument. Whether a
  candidate whose contract the type does not satisfy still counts depends on
  callable selection rules.
- **Recovering the concrete type.** Whether a dynamic reference can be asked
  for its concrete type, and if so, whether that belongs to reflection.
- **Qualifiers and stances** on the dynamic reference (`readonly`, `writable`,
  `loan`), and which roles each allows.
- **Costs to teach:** an indirect call, lost inlining, one dispatcher per pair
  of concrete type and contract, and a wider reference.

## Constraints already in place

- Member-level `abstract` metadata must not become inheritance, runtime
  interface storage, a vtable, or implicit dynamic dispatch. A dynamic
  reference is explicit, written by the caller, and does not change what
  `abstract` roles are.
- Virtual functions are not a first-class Zax concept. C++ virtual interop
  remains a separate adapter and ABI concern.

## Activation and retirement

Activate this input when whole-type contracts are designed, when a generic
constraint needs a named contract, or when a use case needs one function
written once for many types without instantiating it per type.

Move accepted contract, satisfaction, and dynamic-reference behavior into the
generics, composition, structural shapes, function invocation, transfer
stances, lifetimes, and terms owners, and an owner for contracts if one is
created. Retire this file once each item above is accepted, rejected, or moved
to a narrower live destination.
