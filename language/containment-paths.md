# Zax containment paths

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers who hold a reference or pointer to a stored member and need to reach a container that holds it |
| Applies To | Reaching containers from members: outer casts, static and dynamic dispatch on references and pointers to ordinary types, containment paths, `within`, what a recovered container may do, and static and dynamic receivers; not a formal grammar, ABI, or compiler mapping |
| Implementation State | Not established by this repository |
| Owns | The containment-path model; dispatch on references and pointers to ordinary types (`& static`, `& dynamic`, `* static`, `* dynamic`); forming them with `as static`, `as dynamic`, and `within`; plain, claimed, and `dynamic outer cast` for every kind of operand; outer-cast targets and the type shorthand; exact-origin proof for outer casts and `intent<redundant-outer-check>`; going inward from a dynamic reference; thinning and conversions; the `final`, `varying`, and stance of a recovered container; static and dynamic receivers; equality and vacancy of dynamic pointers; the costs, diagnostics, and source stability of these forms |
| Does Not Own | Contract dispatch, contract lenses, and what recovery through a contract lens keeps ([contracts](contracts.md)); routes that map a result outward, including `dynamic via` ([composition](composition.md)); pointer ownership roles, `inner`, and owners that point inside an allocation ([pointers and arenas](pointers-and-arenas.md)); what a callable slot can hold ([lambdas and callable composition](lambdas-and-callable-composition.md)); word order ([qualifiers](qualifiers.md#canonical-ordering)); the reusable claim and proof model ([safety and analysis](safety-and-analysis.md)); reference origins and lifetimes ([lifetimes and references](lifetimes-and-references.md)) |
| Source / Provenance | The outer-casting teaching formerly in [composition](composition.md), and the dynamic dispatch of [contract lenses](contracts.md#passing-a-contract-to-a-function), extended to references and pointers of every type |
| Supersedes | The outer-casting section of composition, and the `outer tracked` type capability |

## A member does not know its container

A reference to a stored member holds the member's address and nothing else:

```zax
Engine :: type {
  rpm : Integer
  crankshaft : Crankshaft
}

Car :: type {
  engine : Engine
}

Garage :: type {
  car : Car
}

inspect final : ()(engine : Engine readonly loan &) = {
  // engine holds an address; nothing in it says whether this Engine sits inside a Car
}
```

Zax stores nothing inside an `Engine` to say where it sits: storing an
`Engine` inside a `Car` adds nothing to the `Engine`'s bytes and does not
change its layout. So containment never stops a value from being copied byte
for byte, from being stored in a union, or from being laid out exactly as its
type declares it. It also means that `inspect` cannot find a `Car` from
`engine` alone.

Code that needs the container must get that knowledge from somewhere, and you
choose where:

| Where the knowledge comes from | What you write | Cost |
| --- | --- | --- |
| The compiler proves where the reference came from | `engine outer cast Car.engine` | no run-time lookup or check |
| You vouch for where the reference came from | the same cast inside `safe<exact-origin>{...}` | no run-time lookup or check; a false claim has undefined behavior |
| The reference carries the containers it sits in | an `Engine readonly loan & dynamic` parameter, passed with `as dynamic` | a reference that holds more than an address, and a check at each cast |
| Each compiled copy of the function knows the containers | an `Engine readonly loan & static` parameter, passed with `as static` | no run-time check; one compiled copy of the function for each distinct chain of containers that callers pass |

What a dynamic reference carries is a **containment path**: the chain of
containers from the outermost one recorded down to the target. You form the
reference with `as dynamic`, and the path is the member path you wrote:

```zax
findContainers final : ()(view : Engine readonly loan & dynamic) = {
  car : Car readonly loan & ? = view dynamic outer cast Car           // present when view's path passes through a Car
  garage : Garage readonly loan & ? = view dynamic outer cast Garage  // two levels at once
}

myGarage : Garage
findContainers(myGarage.car.engine as dynamic)
// the reference passed in carries the containment path Garage.car.engine, so both casts are present
```

`dynamic outer cast` checks the containment path at run time, so on a
reference it gives an optional result; on a pointer, it gives a pointer that is
vacant on failure.

By default, that is, with no dispatch word written, a reference to a member
holds only the address, as `inspect`'s parameter does above.

## Dispatch on references and pointers

The word written right after `&` or `*`, `static` or `dynamic`, is the
reference's **dispatch**. It says how code gets what the reference needs
beyond its address:

- **`static`:** the compiler builds a separate copy of the function for each
  case, and each copy knows the answer.
- **`dynamic`:** one copy of the function serves every case, and the reference
  carries the answer at run time.

For a [contract lens](contracts.md#static-and-dynamic-dispatch), the answer is
how to reach the container's fulfillments, carried in a dispatcher. For a
reference to an ordinary type, the answer is the containment path.

For an ordinary type, the function's author states what the function needs,
and the caller supplies it:

| Parameter | The function needs | Size at run time | Cost |
| --- | --- | --- | --- |
| `Engine readonly loan &` | only the engine | an address | none |
| `Engine readonly loan & static` | the containment path, known in each copy | an address | one copy of the function per containment path passed |
| `Engine readonly loan & dynamic` | the containment path, carried | an address and a containment path | a check at each `dynamic outer cast` |

```zax
measure final : ()(engine : Engine readonly loan &) = { }          // uses only the engine
report final : ()(engine : Engine readonly loan & static) = { }    // a copy per containment path
notify final : ()(engine : Engine readonly loan & dynamic) = { }   // one copy; the path travels with engine

myCar : Car
measure(myCar.engine)
report(myCar.engine as static)     // builds or reuses report's copy for Car.engine
notify(myCar.engine as dynamic)    // passes the containment path Car.engine
```

The caller writes `as static` or `as dynamic` at every call to a `& static` or
`& dynamic` parameter, including when it passes on a reference that is already
dynamic, so the cost is visible where it is paid. (A call to a member function
with a `static` or `dynamic` receiver is different; see
[receivers that know their container](#receivers-that-know-their-container).) An unmarked reference to an ordinary type carries
only the address. That differs from a contract parameter, where an unmarked
`&` lets the caller choose the dispatch. A function taking a contract needs
only the contract's roles, so the caller picks the cost: extra compiled
copies with `as static`, or a wider reference and indirect calls with
`as dynamic`. For an ordinary type, the function's author knows whether the
body needs the containment path, so the author writes `& static` or
`& dynamic` on the parameter.

Pointers take the same words: `Engine readonly loan * dynamic` is a borrowing
pointer that carries a containment path. On any pointer, the dispatch comes
first after `*`, before an ownership role or pointer stance, as in
`Engine * dynamic strong` or `Engine * dynamic last`.
[Canonical ordering](qualifiers.md#canonical-ordering) gives the complete word
order.

## Outer casts

An **outer cast** starts from a reference or pointer to a stored member and
gives a reference or pointer to a container that holds it. There are three
forms: proved, claimed, and checked. Code built per containment path with
`& static` uses the proved form, because each copy knows its path.

### Proved, claimed, and checked

```zax
inspectKnownCar final : ()(car : Car readonly loan &) = {
  engine : Engine readonly loan & = car.engine
  sameCar : Car readonly loan & = engine outer cast Car.engine
  // proved: engine can only have come from car.engine
}

inspectClaimed final : ()(engine : Engine readonly loan &) = {
  safe<exact-origin>{
    claimed : Car readonly loan & = engine outer cast Car.engine
    // claimed: you vouch that every caller passes an engine stored at Car.engine
  }
}

inspectCarried final : ()(engine : Engine readonly loan & dynamic) = {
  checked : Car readonly loan & ? = engine dynamic outer cast Car
  if ?checked {
    use(checked.)
  }
}
```

- **Plain `outer cast`** is valid only when the selected language contract
  proves that every origin reaching the cast is the named member path. (The
  selected language contract is the set of analysis rules every compiler must
  apply; it is unrelated to a Zax `contract` declaration, and
  [safety and analysis](safety-and-analysis.md) describes it.) The cast gives
  a non-optional result and performs no run-time lookup or check. Without
  that proof, it is an error: it never quietly turns into a checked operation.
- **Inside `safe<exact-origin>{...}`**, you vouch for the origin instead. The
  claim can wrap either form. Around plain `outer cast`, it supplies the origin
  the compiler could not prove; around `dynamic outer cast`, it skips the
  run-time check, so a reference operand gives a non-optional result. A false
  claim has undefined behavior. When a later language contract proves the
  origin, delete the claim around a plain cast and the cast underneath is
  already correct; a claimed `dynamic outer cast` becomes the plain form.
- **`dynamic outer cast`** checks at run time. The word `dynamic` in the cast
  means "checked using what the operand carries at run time", which is one of:
  - a containment path, on a reference or pointer to an ordinary type whose
    dispatch is `dynamic`;
  - a dispatcher, on a [dynamic contract lens](contracts.md#getting-the-concrete-type-back);
  - a control block, on a `strong`, `weak`, or `unique shareable` pointer,
    even when its own dispatch is not `dynamic`.

  Writing `dynamic outer cast` on an operand whose type can carry none of these
  is an error. (A vacant dynamic pointer still has such a type; its cast simply
  gives a vacant result.) When an operand carries both a containment path and
  a control block, the cast uses the containment path.

  Around `dynamic outer cast`, a `safe<exact-origin>` claim skips only the
  check: you vouch that the recorded path passes through a container of the
  named type, and the cast still uses the recorded path to find that
  container.

The checked form reports failure in the shape of its operand:

```zax
checkShapes final : (
)(
  engineView : Engine readonly loan & dynamic,   // where these came from is not known here
  engineOwner : Engine * strong                  // an interior pointer, perhaps from inner someCar.engine
) = {
  checkedRef : Car readonly loan & ? = engineView dynamic outer cast Car   // reference in, optional out
  checkedOwner : Car * strong = engineOwner dynamic outer cast Car         // pointer in, vacant on failure
}
```

A reference operand gives an optional reference, because a reference cannot
be vacant. A pointer operand gives a pointer of the same ownership role, which
is vacant on failure, like a failed ownership claim or weak acquisition.

### Naming the target

Plain `outer cast` names the member path from the container down to the
operand's place. The path tells apart members of the same type:

```zax
TwoEngineCar :: type {
  engine : Engine
  spare : Engine
}

checkSpare final : ()(engine : Engine readonly loan &) = {
  safe<exact-origin>{
    car : TwoEngineCar readonly loan & = engine outer cast TwoEngineCar.spare   // fine
    other : TwoEngineCar readonly loan & = engine outer cast TwoEngineCar
    // error: TwoEngineCar holds two Engines, at TwoEngineCar.engine and TwoEngineCar.spare; name one
  }
}
```

When the container holds the operand's type in exactly one place, you may name
the container's type alone. `engine outer cast Car` means `engine outer cast
Car.engine`. If a second `Engine` member is added to `Car` later, the compiler
rejects the shorthand with an error that names both paths; the compiler never
picks one. On a contract lens, plain `outer cast` always names the original
type, as [contracts](contracts.md#what-a-contract-can-never-be) explains.

A path may cross several levels. `engine outer cast Garage.car.engine` gives
the `Garage` directly, and so does `engine outer cast Garage` while `Garage`
holds exactly one `Engine`.

`dynamic outer cast` always names a type, because what the operand carries
already identifies the member. Through a containment path, the result is
present (or, for a pointer, not vacant) when the path passes through a
container of that type, at any level.

A target always names stored members: a member path, or a container type that
identifies exactly one such path. A function, an alias, or a
[composition](composition.md) shortcut such as a published short name or a
forwarded operation is never a target. The outer-cast
forms are protected language operations, not overloadable operators. The
[operator catalog](operator-catalog.md#outer-cast-forms) records how they
group.

### What a proof covers

```zax
inspectKnownCar final : ()(car : Car readonly loan &) = {
  engine : Engine readonly loan & = car.engine
  sameCar : Car readonly loan & = engine outer cast Car.engine
}
```

At this cast, `engine` can only have come from `car.engine`. The proof is
about the origins that can reach the cast, not every `Engine` in the program.
Code elsewhere building a standalone `Engine` does not matter if that value
cannot reach `inspectKnownCar`. These can defeat the proof when they can reach
the cast:

- two members of the same type that can both reach the cast, for example a
  reference chosen at run time between `car.engine` and `car.spare`;
- an `Engine readonly loan &` parameter of unknown origin;
- callbacks;
- raw pointers, or pointers and references recovered from an opaque observer;
- an exported function that accepts standalone engines.

A proof that the origin is one of several member paths is not an exact-origin
proof, so a checked cast there is not redundant. The checked form tests which
container type holds the member; it does not tell apart two members of the
same type in one container, because it names only a type.

Which proofs a compiler must make is set by the selected language contract. A
compiler may prove more on its own, to optimize or to advise, but that never
changes which source is valid: an origin the selected contract does not prove
still needs a claim in source, so that the program compiles with every
compiler.
You can still ask a compiler that proves the claim to keep checking it, as
[safety and analysis](safety-and-analysis.md#asking-a-compiler-to-verify-a-claim)
describes.

How each form behaves:

| Situation | Plain `outer cast` | `dynamic outer cast` | Plain `outer cast` inside `safe<exact-origin>` |
| --- | --- | --- | --- |
| The selected contract proves the origin | Gives the non-optional result | Error unless wrapped in `intent<redundant-outer-check>{...}`, which keeps the checked result | Error: the claim is redundant |
| The selected contract does not prove it | Error | Performs the checked operation | Gives the non-optional result under your claim |
| The program selects a stronger extension contract whose proof succeeds | Gives the non-optional result under that contract | Error unless wrapped in `intent<redundant-outer-check>{...}` | Error: the claim is redundant under that contract |
| Any compiler proves that the member is not inside such a container | Error | Gives absent or vacant | Error: a claim cannot contradict a known fact |

The last row is about where the member sits. When the member does sit inside
the named container but the declared result asks for a `final`, `varying`,
`immutable`, access, or stance that the container's place does not allow, a
mismatch the compiler can see is an error for every form, as
[what a recovered container may do](#what-a-recovered-container-may-do)
explains.

The proof described here is a conceptual model of what a contract can
require, not a finished formal algorithm.

When a proof makes the checked form redundant, the checked form looks like a
mistaken request for run-time work. The usual repair is the proved plain cast.
To keep the optional result on purpose, acknowledge it:

```zax
inspectKnown final : ()(car : Car readonly loan &) = {
  engine : Engine readonly loan & dynamic = car.engine as dynamic
  maybe : Car readonly loan & ? =
    intent<redundant-outer-check>{
      engine dynamic outer cast Car
    }
}
```

The acknowledgement keeps the optional result and accepts the cost of the
check. Like every [intent acknowledgement](intent-acknowledgements.md), it
does not force the check to run when ordinary optimization can remove it.

The same rules apply to a dynamic contract lens:

```zax
// assumes a selected contract that proves what lies behind a local lens
drawLocal final : ()() = {
  myCircle : Circle
  shape : Drawable readonly loan & dynamic = myCircle as dynamic
  circle : Circle readonly loan & = shape outer cast Circle   // the proved form for a lens
}
```

### Managed pointers

An outer cast on a `strong`, `weak`, or `unique shareable` pointer gives a
pointer of the same role that shares the operand's control block:

```zax
car : Car final * strong = makeCar()               // this Car's place can never be replaced
engine : Engine * strong = inner car.engine        // an interior pointer sharing car's control block
sameCar : Car final * strong = engine outer cast Car.engine   // proved: one more strong owner of the same Car

recoverCar final : (result : Car * strong)(someEngine : Engine * strong) = {
  return someEngine dynamic outer cast Car         // checked through the control block; vacant if not in a Car
}
```

This is how an [interior pointer](pointers-and-arenas.md#interior-pointers)
returns to its container without losing ownership. A false
`safe<exact-origin>` claim on a managed pointer is still undefined behavior,
but it cannot corrupt the reference counts, because the result shares the
operand's real control block.

The control block knows the allocation root and its type, and the pointer
knows its own target. `inner` paths go only through direct members, so the
root's type and the target's offset identify the containment path. A checked
cast can therefore reach any container between the root and the target:

```zax
Axle :: type {
  wheel : Wheel
}

Cart :: type {
  axle : Axle
}

findAxle final : (result : Axle * strong)(wheel : Wheel * strong) = {
  return wheel dynamic outer cast Axle   // not vacant when the wheel was formed from inner cart.axle.wheel
}
```

Finding a container through a control block searches the root type's layout
at run time. A dynamic pointer finds the container with one read from its
containment path, so code that casts outward often should form its pointers
with `as dynamic`. When places of zero size share an offset, the cast succeeds
if every candidate gives the same container address. If those candidates
record different `final` or `varying` for that container, the declared result
must allow both (type-side `varying`, declaration-side `final`; see
[`final` and `varying`](#final-and-varying)), or the result is vacant.

### Temporaries and expired origins

No outer cast accepts an operand that refers to a temporary value or to a
place whose origin has ended, and no outer cast revives a member that has
ended. Reference origins and lifetimes
follow [lifetimes and references](lifetimes-and-references.md#published-paths-and-outer-casts).

## Forming a dynamic reference or pointer

You form a dynamic reference or pointer by writing `as dynamic` after a member
path. The path becomes the containment path:

```zax
fleet : Car[8]
first : Engine readonly loan & dynamic = fleet[0].engine as dynamic   // records Car.engine
alone : Engine
lone : Engine readonly loan & dynamic = alone as dynamic              // records no container
```

- A containment path records only direct members, at fixed offsets inside
  their container types. Writing `as dynamic` on a member path that goes
  through a pointer, a reference, an optional payload, a variant alternative,
  or an array element is an error, because none of those is a fixed member
  offset. The written path may *start* at one of them: `fleet[0].engine`
  starts at an element of `fleet`, and the recorded path is `Car.engine`.

  ```zax
  Fleet :: type {
    cars : Car[8]
  }

  myFleet : Fleet
  crossing : Engine readonly loan & dynamic = myFleet.cars[0].engine as dynamic
  // error: the path goes through the array element cars[0]
  ```

- Forming a dynamic reference from a standalone value records no container,
  because the compiler can see that the value has none. Every outward cast
  from it is absent (or vacant, for a pointer).
- When nothing at all is known about where the operand sits, not even its
  immediate container, writing `as dynamic` on it directly is an error. The
  result would carry an empty containment path, and every outward cast from it
  would be absent, which is rarely what the programmer means. To form it
  anyway, acknowledge that the path is empty with
  `intent<unknown-containment-path>`. A member path below such a reference
  needs no acknowledgement, because it records at least the path from the
  reference's type down:

  ```zax
  pass final : ()(engine : Engine readonly loan &, car : Car readonly loan &) = {
    notify(engine as dynamic)          // error: nothing is known about where engine sits
    intent<unknown-containment-path>{
      notify(engine as dynamic)        // fine: an empty containment path, formed on purpose
    }
    notify(car.engine as dynamic)      // fine: records Car.engine, and nothing above the Car
  }
  ```

  When the selected language contract proves where such a reference came
  from, for example because the function is called from only one place it
  can see, the path records that origin and no acknowledgement is needed.

A containment path records only what was known where it was formed. When the
selected language contract proves where a plain reference came from, the path
includes that proved origin:

```zax
inspectGarage final : ()(garage : Garage readonly loan &) = {
  carView : Car readonly loan & = garage.car
  view : Engine readonly loan & dynamic = carView.engine as dynamic
  // the selected contract proves carView came from garage.car, so view records Garage.car.engine
}
```

Only the selected contract's rules decide this, never one compiler's extra
analysis, because the recorded path changes what later casts return.

`dynamic outer cast` is present when the containment path passes through a
container of the named type, and absent otherwise. So absent means that the
path does not show the reference inside such a container, not that the
reference is certainly outside one:

```zax
inspectAny final : ()(carView : Car readonly loan &) = {
  view : Engine readonly loan & dynamic = carView.engine as dynamic   // records Car.engine only
  garage : Garage readonly loan & ? = view dynamic outer cast Garage
  // absent, even when the Car happens to sit inside a Garage
}
```

When code depends on reaching a particular container, make that a requirement
where the reference is formed, in one of two ways.

**State the path with `within`.** It goes right before `as dynamic` or
`as static`. Its left side is the path being formed, here `carView.engine`; its
right side names the exact member path at which the start of that path,
`carView`, must sit. The compiler rejects the formation unless the selected
contract proves it:

```zax
Depot :: type {
  garage : Garage
}

deliver final : ()(depot : Depot readonly loan &) = {
  carView : Car readonly loan & = depot.garage.car
  view : Engine readonly loan & dynamic = carView.engine within Depot.garage.car as dynamic
  // view records Depot.garage.car.engine; an error if the contract cannot prove carView's origin
}
```

`within` changes no value or type; it only makes the expectation a compile-time
check, so a later change that breaks the proof fails at this line instead of
returning absent at run time. When the outer type holds the starting value's
type in exactly one place, you may name the outer type alone: `within Depot`
works here because `Depot` holds a `Car` only at `Depot.garage.car`. Like the
outer-cast shorthand, the type-only form becomes an error naming each path
when a second place is added. A proof that reaches further than `within`
states still records the longer path; `within` sets only how far out the
recorded path must reach.

**Ask the caller for the knowledge.** A parameter declared `& static` or
`& dynamic` receives each caller's containment path, so one call's knowledge
is not lost to another's:

```zax
inspectEach final : ()(carView : Car readonly loan & dynamic) = {
  garage : Garage readonly loan & ? = carView dynamic outer cast Garage
}

standalone : Car
inspectEach(myGarage.car as dynamic)   // carries Garage.car: the cast is present
inspectEach(standalone as dynamic)     // carries no container: the cast is absent
```

A `& static` parameter does the same per compiled copy, as
[static dispatch for ordinary types](#static-dispatch-for-ordinary-types)
shows.

## Results that stay dynamic, and going inward

The result of an outward cast can stay dynamic: write `& dynamic?` on the
result to keep the part of the path above the recovered container, or `& ?`
to keep only the reference:

```zax
walkOut final : ()(view : Engine readonly loan & dynamic) = {
  dynamicCar : Car readonly loan & dynamic? = view dynamic outer cast Car
  // if view recorded Garage.car.engine, dynamicCar records Garage.car

  plainCar : Car readonly loan & ? = view dynamic outer cast Car
  // plainCar records nothing, so no run-time cast from plainCar can reach the Garage
}
```

Going inward from a dynamic reference through a direct stored member keeps the
whole path and needs no check, because every `Engine` has a `crankshaft`
member. The same limits apply as when forming a path: going inward never
crosses a pointer, reference, optional payload, variant alternative, or array
element.

```zax
walkIn final : ()(view : Engine readonly loan & dynamic) = {
  crank : Crankshaft readonly loan & dynamic = view.crankshaft as dynamic
  // if view recorded Garage.car.engine, crank records Garage.car.engine.crankshaft,
  // even though this code never names Garage

  back : Garage readonly loan & dynamic? = crank dynamic outer cast Garage
}
```

The cost is static data. When you write `as dynamic` on a member path, the
compiler emits containment-path data for every member nested inside the
target's type, so code elsewhere can go inward without knowing the outer
types.

## Dropping a containment path

Converting a dynamic reference or pointer to one with no dispatch written
drops the containment path. This is called **thinning**, and it is always
allowed for a reference or a borrowing pointer:

```zax
view : Engine readonly loan & dynamic = myGarage.car.engine as dynamic
plain : Engine readonly loan & = view   // fine: plain holds only the address
```

- Thinning is permanent. Making `plain` dynamic again needs a visible path or a
  proof, like any plain reference.
- The plain reference borrows only the `Engine`, not the containers in the
  path (see [what a recovered container may do](#what-a-recovered-container-may-do)).
  `view` itself still borrows them for as long as `view` is used.
- A dynamic `unique` or owning raw pointer may point inside an allocation, and
  its containment path is then how it finds the allocation to free
  ([interior owners](pointers-and-arenas.md#owners-that-point-inside-an-allocation)).
  It can thin only where it is known to point at its allocation root: the
  compiler proves it, an `->isAllocationRoot()` test that the compiler can
  follow established it, or a `safe<allocation-root>` claim vouches for it. A
  false claim has undefined behavior, because the thin owner would free the
  wrong address. A `strong`, `weak`, or `unique shareable` pointer can thin,
  because its control block also leads to the allocation. The one exception is
  a `threaded` pointer whose path passes through a gated member: its grants need
  the path to find that member's mutex, so thinning it is checked and gives a
  vacant pointer; see
  [interior pointers through gated members](pointers-and-arenas.md#interior-pointers-through-gated-members).

  ```zax
  consumeWhole final : ()(engine : Engine move * dynamic unique) = {
    if engine->isAllocationRoot() {
      tested : Engine move * unique = engine as last   // fine: the test established it in this branch
    }
  }

  consumeClaimed final : ()(engine : Engine move * dynamic unique) = {
    safe<allocation-root>{
      claimed : Engine move * unique = engine as last  // you vouch engine points at its allocation root
    }
  }

  consumeUnknown final : ()(engine : Engine move * dynamic unique) = {
    unknown : Engine move * unique = engine as last    // error: not proved, tested, or claimed
  }
  ```

  Writing `dynamic` where it turns out not to be needed is never an error; a
  lint may point it out.

A containment path describes where a value of the pointed-to type sits, not
another type at the same address. Any conversion that changes the pointed-to
type therefore drops the containment path:

```zax
// EngineView is a type compatible with Engine
asView : EngineView readonly loan & = view as shape EngineView readonly loan &
// fine: a same-storage view with no containment path

asDynamicView : EngineView readonly loan & dynamic = view as shape EngineView readonly loan & dynamic
// error: the containment path describes an Engine, not an EngineView
```

This covers every conversion to another pointed-to type, including
`unsafe cast`. On a dynamic owner that cannot thin, as described above, such a
conversion is an error instead. On a dynamic reference or borrowing pointer,
an `unsafe cast as` that changes only the stance keeps the containment path.
On a dynamic owner, every `unsafe cast` is an error, so that no unchecked
operation can make the owner's containment path disagree with the value it
owns.

## What a recovered container may do

A dynamic reference can reach every container in its containment path, so the
dynamic reference counts as a loan of every container in that path, the way a
[contract lens](contracts.md#what-a-recovered-reference-may-do) counts as a
loan of its whole original value. Using the dynamic reference after any of
those containers has been replaced or has ended is an error, under the
[renewal rules](lifetimes-and-references.md#direct-member-references-cross-a-renewal-boundary):

```zax
garageSlot varying : Garage varying
engineView : Engine readonly loan & dynamic = garageSlot.car.engine as dynamic
garageSlot .= makeGarage()   // replaces the whole Garage, including the engine engineView refers to
use(engineView)              // error: engineView is used after the Garage it borrows was replaced
```

**The reference's own qualifiers describe its target**, as for any reference.
The compiler checks them against the member's declaration where the reference
is formed.

**The access written on the reference, `readonly` or `writable`, is the most
it grants at every level.** Code that recovers a container through it gets that
access or less, so a `readonly` reference never hands back a `writable`
container. `writable` on an `immutable` target changes nothing about the
target, because an `immutable` value cannot change, but it still carries
outward. That lets a mutable container that holds an `immutable` member be
recovered as `writable`:

```zax
FrozenEngineCar :: type {
  engine : Engine immutable
}

myFrozenEngineCar : FrozenEngineCar mutable
view : Engine immutable writable loan & dynamic = myFrozenEngineCar.engine as dynamic
// writable changes nothing about the immutable engine, but it carries outward

recoverWritable final : ()(view : Engine immutable writable loan & dynamic) = {
  car : FrozenEngineCar mutable writable loan & ? = view dynamic outer cast FrozenEngineCar
  // present for myFrozenEngineCar: writable was granted
}

peek : Engine immutable readonly loan & dynamic = myFrozenEngineCar.engine as dynamic
// readonly is the programmer's choice here; any container recovered through peek is readonly
```

**Nothing inside an `immutable` container can be modified.** A member with no
mutability of its own takes the container's, so every such member, at every
depth, is `immutable` too, and `writable` access to it allows no change. A
member declared `mutable` stays `mutable` in its type, but
[a member's `mutable`](qualifiers.md#local-aliases-and-members) does not allow
changing it through an `immutable` container, so any path to that member
through the container is `readonly`:

```zax
LoggedCar :: type {
  engine : Engine                 // takes the container's mutability
  log : Log mutable               // declared mutable
}

frozenCar : LoggedCar immutable = makeLoggedCar()

reader : Engine immutable readonly loan & dynamic = frozenCar.engine as dynamic   // fine
writer : Engine immutable writable loan & dynamic = frozenCar.engine as dynamic   // fine, but:
writer.rpm = 5     // error: the engine is immutable, whatever access the path has

logView : Log mutable readonly loan & dynamic = frozenCar.log as dynamic          // fine
logWriter : Log mutable writable loan & dynamic = frozenCar.log as dynamic
// error: the path to log goes through an immutable LoggedCar, so it is readonly
```

That `readonly` is the most `logView` grants at every level, so any container
recovered through `logView` is `readonly` as well, even a mutable one further
out. Code that needs `writable` access to such a container holds a reference to
it, or to a place above the `immutable` one, instead.

The containment path records whether each place is `mutable` or `immutable`,
as it does for `final` and `varying`. A recovered container may be declared
`immutable` only when the path recorded it as `immutable`.

### `final` and `varying`

Zax writes `final` or `varying` in two positions. On the type, after the colon,
it says whether the place itself can ever be replaced. On the declaration
name, before the colon, it says whether this particular path may replace it
([qualifiers](qualifiers.md#type-side-truth-versus-declaration-side-permission)
explains both). A member can be replaceable on its own inside a container
that can never be replaced, so a member's `final` or `varying` says nothing
about its container's place. A containment path records the type-side `final`
or `varying` of every place along it:

- each member place is declared in its container's type, so it is the same
  wherever that type is used;
- the outermost place is known from its declaration where the reference is
  formed.

The same record holds each place's `mutable` or `immutable`, described above,
and its transfer stance, described below.

A checked cast compares the declared result with that record:

```zax
ReplaceableCar :: type {
  engine varying : Engine varying          // the engine can be replaced on its own
}

parked final : ReplaceableCar final = makeReplaceableCar()   // this car's place can never be replaced

service final : ()(view : Engine writable varying loan & dynamic) = {
  // view's own type-side varying describes the engine's place, which can be replaced on its own

  asFinal : ReplaceableCar writable final loan & ? = view dynamic outer cast ReplaceableCar
  // present when the car's place really is final, as parked's is

  asVarying : ReplaceableCar writable varying loan & ? = view dynamic outer cast ReplaceableCar
  // absent for parked: its place is final, so it cannot be presented as varying
}

service(parked.engine as dynamic)
```

When the compiler can see the origin, through a proof or `within`, it makes
the same comparison while compiling, and a mismatch is an error instead of an
absent result. Each way of settling the origin gives the recovered
container's place this `final` or `varying`:

| How the origin is settled | The recovered container's `final` or `varying` |
| --- | --- |
| A proof | Its actual `final` or `varying`, known from its declaration |
| A containment path | Its actual `final` or `varying`, recorded in the path and checked against the declared result |
| A control block, for a managed pointer | Its actual `final` or `varying`, which the control block records for the allocation root |
| A `safe<exact-origin>` claim | Type-side `varying` and declaration-side `final`, whatever the actual declaration |

The last row follows the ordinary
[qualifier rules](qualifiers.md#type-side-truth-versus-declaration-side-permission).
You vouch only for where the member came from, not for how its container's
place is declared. A place that might be `varying` cannot be presented as
`final`, and code cannot replace a place through a path that does not know
whether the place is `varying`:

```zax
inspectClaimedCar final : ()(engine : Engine writable loan &) = {
  safe<exact-origin>{
    car final : ReplaceableCar writable varying loan & = engine outer cast ReplaceableCar.engine
    car .= makeReplaceableCar()   // error: car is declaration-side final, so it cannot replace the car
    use(car.engine)               // fine: car can still be used like any writable ReplaceableCar reference
  }
}
```

### Transfer stances

When a pointer is formed, its pointed-to value is given a stance. Every pointer
made from it to the same target afterward keeps that stance or makes it `loan`:
handing a pointer over moves the handle, not the value, so the value keeps
exactly what it was given, as it would through a reference. Any stance can
become `loan`, because a `loan` allows no copy or move of the value.
[Transfer stances](transfer-stances.md#pointers) states the rule for every
pointer.

Recovering a container follows the same rule, place by place. When the dynamic
reference or pointer is formed, its containment path records the stance
available through that path at each level. A container recovered through it
later can be declared with that recorded stance or `loan`, never with a wider
stance the container might have had through some other path:

| Place | The stance the recovered container may be declared with |
| --- | --- |
| The target | The member's declared stance or `loan`, written on the dynamic reference or pointer and checked where it is formed |
| Any container, recovered through an owner or a borrower | The stance recorded for that level, or `loan` |
| Any container, when the target was written `loan` | `loan`: moving or copying a container would move or copy the pinned target |

What a borrower can then do with the recovered stance follows the ordinary
[borrower rules](transfer-stances.md#owners-and-borrowers), as for any
reference. Because the stance at each level is part of the record, capturing
the same member through a `copy` path and through a `loan` path gives two
different containment paths:

```zax
garage : Garage                                                     // declared stance copy
viaCopy : Engine copy & dynamic = garage.car.engine as dynamic   // records copy at each level
viaLoan : Engine loan & dynamic = garage.car.engine as dynamic   // the target is pinned (loan): through viaLoan, every level records loan

inspectViaLoan final : ()(engine : Engine loan & dynamic) = {
  back : Garage copy & ? = engine dynamic outer cast Garage
  // error: the target is written loan, so every container recovered through engine is loan
}
```

You write the stance you want on the destination's declaration, and the
compiler, or the cast at run time, compares it with the recorded stance. The
transfer written after the cast applies only to the source pointer: `as move`
hands ownership over on success and keeps the source usable if the cast fails,
while `as last` treats the source as finished either way. After a failed
`as last` cast, code can no longer use the source pointer, but the source
pointer still owns the value and destroys it when the source pointer's scope
ends:

```zax
Package :: type {
  label : Label move
  weight : Integer
}

first : Package move * unique = @
labelOwner : Label move * dynamic unique = inner first.label as dynamic as last
// labelOwner owns the whole Package and records Package.label, with the Package given move

back : Package move * unique = labelOwner dynamic outer cast Package as move
// fine: the Package keeps the move it was given

second : Package move * unique = @
otherOwner : Label move * dynamic unique = inner second.label as dynamic as last
copied : Package * unique = otherOwner dynamic outer cast Package as move
// error: an unmarked Package * unique asks for copy, but this Package was given move

third : Package move * unique = @
lentOwner : Label move * dynamic unique = inner third.label as dynamic as last
lent : Package loan * unique = lentOwner dynamic outer cast Package as move   // fine: loan is always allowed
```

`copied` is an error because the compiler can see where `otherOwner` was
formed. Where only the run-time containment path knows the recorded stance,
the same mismatch gives a vacant result, and the source keeps ownership:

```zax
recoverAsCopy final : (result : Package * unique)(owner : Label move * dynamic unique) = {
  return owner dynamic outer cast Package as move   // vacant if the Package was given move
}
```

When the target was written `loan`, the error is known from the types:

```zax
fourth : Package * unique = @
weightOwner : Integer loan * dynamic unique = inner fourth.weight as dynamic as last
moved : Package * unique = weightOwner dynamic outer cast Package as move
// error: weight is pinned, so a Package recovered through weightOwner must be declared loan
```

## Static dispatch for ordinary types

A `& static` or `* static` parameter asks for the containment path to be known
in each compiled copy. The compiler builds one copy of the function for each
containment path that callers pass:

```zax
report final : ()(engine : Engine readonly loan & static) = {
  if compile engine is recoverable as Car readonly loan & {
    car : Car readonly loan & = engine outer cast Car   // proved in this copy
    use(car)
  }
}

Truck :: type {
  engine : Engine
}

myTruck : Truck
report(myCar.engine as static)          // a copy for Car.engine
report(myTruck.engine as static)        // another copy; the Car branch is compiled away

reportAny final : ()(plainEngine : Engine readonly loan &) = {
  report(plainEngine as static)         // error: where plainEngine sits is not known here
}
```

A contract lens's `static` means "a copy per concrete type and fulfill
member". On an ordinary type, it means "a copy per containment path". In both cases the knowledge is
fixed in each compiled copy instead of being carried.

- **The caller needs a known path** to write `as static`: a visible member
  path, a proof, `within`, or another static reference.
- **Test with `if compile`.** In `if compile x is recoverable as Car readonly loan &`,
  the test asks whether `x` sits inside a `Car` that can be recovered with the
  qualifiers and stance written there. The compiler answers it separately for
  each copy and compiles away the branch that cannot run. Inside the branch
  that remains, a plain `outer cast` to that container is proved. Writing the
  test with a plain `if` is an error on a static reference, because the answer
  is already known in every copy and a plain `if` would suggest a run-time
  test. `dynamic outer cast` is an error too: a static reference carries
  nothing to check at run time, and its optional result would hide that each
  copy already knows the answer.
- **Parameters and local variables only.** A static member would make every
  type that stores one a different type for each containment path. That is a
  generic, and a generic lists its type parameters where it is declared.
- **No static owners,** not even as local variables or parameters. Owners are
  usually stored: in members, in arrays, in collections. A collection of
  static owners could hold owners for only one containment path, and the
  collection's type would have no way to name that path. Code that needs
  separate compiled code for each kind of owned value is written as a
  [generic](generics.md) over the owner's type, and the generic's type
  parameter names that kind.
- **One-body functions cannot take static parameters.** A function stored as a
  callable value, placed in a replaceable `varying` slot, used to fulfill a
  contract's role, or exported must compile to exactly one body, so it cannot
  take a `& static` or `* static` parameter. A contract role cannot declare
  one either. Contract parameters follow the
  [same rule](contracts.md#restricting-the-dispatch-a-parameter-accepts). An
  [abstract role in a type](composition.md#abstract-roles-and-explicit-fulfillment)
  is not affected, because the type's own code never calls it through a
  dispatcher.

  ```zax
  onReport : ()(engine : Engine readonly loan & static) = report
  // error: a callable value needs one body; declare the parameter & dynamic

  reportCarEngine final : ()(car : Car readonly loan &) = {
    report(car.engine as static)    // fine: a wrapper with a fixed path
  }
  onCarEngine : ()(car : Car readonly loan &) = reportCarEngine
  ```

On a dynamic reference, the test runs at run time. As with a test on an
[opaque observer](pointers-and-arenas.md#safe-owner-recovery), a cast that
follows the test needs no second check, but only when the compiler can see
that the test established exactly what the cast asks for: the same operand,
unchanged between the test and the cast, the same container type, and a
declared result that asks for no more than the test did. Inside such a branch,
the plain `outer cast` gives a non-optional result:

```zax
serviceIfInCar final : ()(engine : Engine writable loan & dynamic) = {
  if engine is recoverable as Car readonly loan & {
    car : Car readonly loan & = engine outer cast Car            // fine: exactly what was tested
    use(car)
    wide : Car writable loan & = engine outer cast Car           // error: writable was not tested
    garage : Garage readonly loan & = engine outer cast Garage   // error: Garage was not tested
  }
}
```

The test establishes which container type holds the member, not which member
path, so the plain cast inside the branch follows the ordinary
[target rules](#naming-the-target): `engine outer cast TwoEngineCar` stays an
error, because `TwoEngineCar` holds two `Engine` members. Use
`dynamic outer cast` there.

How to test for a container depends on what the code knows:

| The reference | Test |
| --- | --- |
| Known `static` | `if compile ... is recoverable as` |
| Known `dynamic` | `if ... is recoverable as`, checked at run time |
| A contract parameter that lets the caller choose | `if ... is recoverable as`, decided in each static copy and checked at run time in the shared copy |
| A value whose type is a generic's type parameter | `if ... is recoverable as`, because an instantiation may be a contract whose dispatch the caller chose |
| A plain reference | An error: a plain reference carries nothing to test. Use a proved plain `outer cast`, or have the caller pass a `static` or `dynamic` reference |

## Receivers that know their container

A member function can ask for its receiver's containment path with a
`dynamic` or `static` receiver. Inside the function, `_` is the receiver, the
value the function was called on; `bound` means the function has one:

```zax
Motor :: type {
  owningCar final : (result : MotorCar readonly loan & ?)() bound readonly dynamic = {
    return _ dynamic outer cast MotorCar
  }

  report final : ()() bound readonly static = {
    // a separate copy for each containment path it is called with
  }
}

MotorCar :: type {
  motor : Motor
}

myMotorCar : MotorCar
myMotorCar.motor.owningCar()     // the compiler passes the containment path MotorCar.motor

myMotorCar.motor.report()        // uses report's copy for MotorCar.motor

callThrough final : ()(motorView : Motor readonly loan & dynamic, plainMotor : Motor readonly loan &) = {
  motorView.owningCar()          // passes the containment path motorView carries
  plainMotor.owningCar()         // error: where plainMotor sits is not known here
}
```

- A `static` receiver is allowed only on a `final` function, because a
  replaceable `varying` slot holds one body. A function with a `static`
  receiver cannot be exported. Binding it into a callable value is allowed
  only where the containment path is known, because the binding picks the
  copy.
- A `dynamic` receiver works with every kind of `bound` storage. Storing a
  binding whose containment path is known only at run time needs a slot
  declared `bound dynamic`, as
  [storage capacity](lambdas-and-callable-composition.md#storage-capacity-and-installed-target)
  explains.

Routes that map a contained result outward use the same knowledge: a route
written `dynamic via` performs a checked outward cast on a dynamic result, as
[composition](composition.md#forwarding-values-stances-and-results) explains.

## Equality and vacancy

Two dynamic pointers are equal when they point at the same place, even if
their containment paths differ. A containment path is extra knowledge about a
place, not part of its identity: one path may simply have been better known
than the other.

```zax
compare final : ()(garage : Garage readonly loan &, carView : Car readonly loan &) = {
  fromCar : Engine readonly loan * dynamic = carView.engine as dynamic       // records Car.engine
  fromGarage : Engine readonly loan * dynamic = garage.car.engine as dynamic // records Garage.car.engine
  same := fromCar == fromGarage   // true when carView is garage.car
}
```

A dynamic pointer to an ordinary type can start vacant without a source, and
all vacant dynamic pointers compare equal:

```zax
empty : Engine readonly loan * dynamic   // vacant, with no containment path
```

Contract pointers compare differently, because a vacant contract pointer still
stands for one original type; see
[every contract pointer has a dispatcher](contracts.md#every-contract-pointer-has-a-dispatcher).

## Costs

This table describes the cost model; the exact instructions are the
compiler's choice.

| Choice | What it costs |
| --- | --- |
| Plain `outer cast`, proved or claimed | No run-time lookup or check, only the address adjustment to the container |
| `& dynamic` or `* dynamic` on an ordinary type | A reference or pointer that holds a containment path as well as the address |
| A `dynamic` receiver | A hidden containment-path argument on each call |
| `dynamic outer cast` through a containment path | Reading the path and comparing it with the requested container and qualifiers |
| `dynamic outer cast` through a control block, below the root | A search of the root type's layout |
| Writing `as dynamic` at a place | Static containment-path data for every member below that place |
| `& static`, `* static`, or a `static` receiver | One copy of the function for each containment path passed |
| Binding a function with a `dynamic` receiver when the containment path is known only at run time | A `bound dynamic` slot, which holds the containment path beside the receiver |

The compiler and target choose how a containment path is represented. The
choice is predictable and documented for each compiler and target. It is the
same throughout one compilation and never introduces undefined behavior.
Programs behave the same apart from size and speed; the size of a dynamic
pointer may differ between targets, as the size of any pointer does. An
exported function needs the representation fixed by an ABI.

## Diagnostics

Required diagnostics include:

- an outer-cast target that is not a member path or type, or a type that holds
  the operand's type in more than one place, naming each path;
- a plain `outer cast` with neither a selected-contract proof nor a
  `safe<exact-origin>` claim;
- a redundant `safe<exact-origin>` claim, or a redundant `dynamic outer cast`
  without `intent<redundant-outer-check>`, where the selected contract proves
  the origin;
- an outer cast whose relationship is proved false, except the checked form;
- `dynamic outer cast` on an operand whose type can carry no containment path,
  dispatcher, or control block, or on a static reference;
- an outer cast from a temporary or an expired origin;
- `as dynamic` or `as static` on a path that crosses a pointer, reference,
  optional payload, variant alternative, or array element, and `as dynamic`
  on an operand about whose place nothing is known, without
  `intent<unknown-containment-path>`;
- `within` that the selected contract cannot prove, a type-only `within` with
  more than one candidate path, or `within` anywhere except before `as dynamic`
  or `as static`;
- `as static` where the containment path is not known;
- a plain `if` with `is recoverable as` on a static reference, `if compile`
  where the answer is not known at compile time, and `is recoverable as` on a
  plain reference;
- a static member, a static owner, or a `& static` or `* static` parameter on a
  function stored as a callable value, placed in a `varying` slot, used to
  fulfill a contract's role, or exported;
- a `static` receiver on a non-`final` function or an exported function;
- `dynamic` on the destination of a conversion that changes the pointed-to
  type;
- dropping `dynamic` from a dynamic `unique` or owning raw pointer, or
  converting it to another pointed-to type, unless a proof, an
  `->isAllocationRoot()` test, or a `safe<allocation-root>` claim establishes
  that it points at its allocation root;
- any `unsafe cast` on a dynamic owner;
- a destination for a recovered container whose `final`, `varying`,
  `mutable`, `immutable`, access, or transfer stance conflicts with what the
  compiler can see of the origin or with the operand's type (where only the
  run-time record shows the conflict, the result is absent or vacant instead);
- a plain `outer cast` after `is recoverable as` that asks for more than the
  test established, or for a different container;
- replacing a container through a result whose origin only a
  `safe<exact-origin>` claim established.

## Source stability

- Adding a second member of the same type to a container breaks every
  type-only outer-cast target and `within` that relied on there being one.
- Changing a member path breaks outer-cast targets and `within` paths that name
  it.
- Changing a parameter between plain `&`, `& static`, and `& dynamic` breaks
  every caller, because calls write `as static` for `& static`, `as dynamic`
  for `& dynamic`, and neither for plain `&`.
- Selecting a language contract that newly proves an origin can make a claim
  redundant or require `intent<redundant-outer-check>` around a checked cast.
  It can also lengthen a recorded containment path, so a `dynamic outer cast`
  that was absent can become present. Code that needs a particular container
  states that with `within`, and code should not rely on a cast staying
  absent.

## Boundaries and maturity

This document describes current conceptual design, not a formal grammar,
specification, ABI, or compiler lowering. It does not establish:

- the representation of a containment path or a dynamic pointer;
- the exact set of origin proofs that a selected contract requires;
- a checked cast with an optional result on a static reference, for shared
  code that handles static and dynamic references alike; or
- a way to ask a dynamic reference which containment path it recorded.

Future work may add these without storing hidden placement state in values or
letting a compiler's own analysis change what a cast returns.
