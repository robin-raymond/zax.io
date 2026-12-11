# 045: Dynamic pointers and placement information

| Field | Value |
| --- | --- |
| Status | Historical / non-normative / audit-only; completed 2026-12-05 |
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

### Status of this record

Restructured on 2026-12-04 after the first review discussion. The initial
reconstruction is preserved in Git (the maintainer staged it as a
checkpoint); this version replaces it. Updated the same day after the review
of the open items: former O1 to O6 are now aligned findings, a capture, or a
rejected position. A later update closed O7 as finding Q and added R14. No
open items remain.

- **Aligned** findings below were agreed in discussion. They remain
  non-authoritative until a promotion is separately aligned and authorized.
- **Open** items still need a maintainer decision or a check against a
  current owner.
- Source marked "Current design" restates current owners. Source marked
  "Illustrative" uses invented forms; spellings in it are not settled unless
  a finding says so.

The header table still says "not started"; the edits authorized so far
covered only this section.

Readings consulted beyond the required scope, and why:

- [Lifetimes and references](../../language/lifetimes-and-references.md),
  "Published paths and outer casts": the `outer tracked` example and outer-cast
  origin rules.
- [Safety and analysis](../../language/safety-and-analysis.md): the
  `exact-origin` claim and the proof-status table that settle the questions
  carried from 044.
- [Function invocation](../../language/function-invocation.md) and
  [type definitions](../../language/type-definitions.md): `tracked via` and the
  `outer tracked` capability.
- [Unions](../../language/unions.md): admissibility of `outer tracked` values.
- [Lambdas and callable composition](../../language/lambdas-and-callable-composition.md),
  "Callable prototypes and storage": bound receivers and slot capacity.
- [Transfer stances](../../language/transfer-stances.md), "Locals and
  members", "Members", "Everything derived from a loan stays on loan", and
  "Pointers": member stances and pointed-to stances on recovery.
- Contracts, "Optional and relaxed roles": the `is fulfilled` precedent.
- [Generics](../../language/generics.md), contract constraints, and
  [partials](../../language/partials.md), "Asking at compile time whether a
  hook is fulfilled": whether the strict test rule reaches them.
- [Qualifiers](../../language/qualifiers.md), "Canonical ordering": where
  receiver words would go.
- [Pointers and arenas](../../language/pointers-and-arenas.md), "Stances on
  pointed-to values" and the `OpaqueObserver` recovery wording.
- The three raw inputs listed under consequence-driven reading.

### The model in brief

A pointer or reference knows an address. Outward casts, role calls, owners,
and opaque recovery need to know more: where the target sits inside its
containers, what the original type is, or where the allocation starts. That
knowledge is a **static description of a position**: a container type, the
member path down to the target, and what each place along the path allows.
The description is the same for every value at that position.

The programmer chooses who carries it:

| Who carries the knowledge | Form | Cost lands on |
| --- | --- | --- |
| The pointer or reference | `& dynamic`, `* dynamic` | each dynamic pointer, which is wider |
| Each compiled copy of a function | `& static`, `* static`, `static` receivers | code size: one copy per position passed |
| The allocation | the control block of `unique shareable`, `strong`, `weak` | managed pointers, which already record their block |
| A proof the selected contract requires | plain `outer cast`, `within` | nobody at run time |
| The programmer's claim | `safe<exact-origin>` | nobody at run time; a false claim is undefined behavior |
| (retired) the value itself | `outer tracked` | every value of the type |

```zax
// Illustrative only
myGarage : Garage
view : Engine readonly loan & dynamic = myGarage.car.engine as dynamic
// view records Garage.car.engine

car : Car readonly loan & dynamic ? = view dynamic outer cast Car
// checked at run time against view's description; still dynamic, recording Garage.car

garage : Garage readonly loan & ? = view dynamic outer cast Garage
// two levels at once; the result here is thin
```

### Aligned findings

#### A. `outer tracked` retires

Zax does not need to recover a container from a plain reference whose path
carried no knowledge. This is an accepted cost:

```zax
// Current design: recovery from any Engine reference
Engine :: type outer tracked {
  rpm : Integer
}

onStall final : ()(engine : Engine readonly loan &) = {
  car : Car readonly loan & ? = engine tracked outer cast Car.engine
}
```

```zax
// Illustrative only: the code between origin and cast must carry the knowledge
onStall final : ()(engine : Engine readonly loan & dynamic) = {
  car : Car readonly loan & ? = engine dynamic outer cast Car
}
```

Why: per-value hidden state makes every value larger, needs repair on every
copy, move, and replacement, blocks byte relocation, and keeps the type out of
`union unsafe`, to serve the few sites that cast outward. Code that knows an
origin but cannot prove it keeps the zero-cost `safe<exact-origin>` claim.

Removing `outer tracked` also removes an apparent authority gap: current
owners let a plain writable member reference recover a writable container,
possibly with replacement permission, and no current lifetime rule treats
that member reference as a loan of the whole container. After this change, a
thin reference reaches its container only through a proof, which the compiler
checks, or a `safe<exact-origin>` claim, which is the programmer's
responsibility. A dynamic reference's type shows that it can reach its
containers (finding G). (Corrected during promotion: an earlier wording said
only a dynamic reference can reach a container.)

#### B. Ownership state and placement knowledge are separate concepts

A control block is changing shared state, one per allocation. A description
is fixed static data, one per position. Both make a pointer wider, and they
combine freely (`* dynamic strong`), but they mean different things.

Documentation lesson: teach them as two different kinds of knowledge a pointer
can carry, not as two keywords to compare. "Words" was discussion vocabulary
only.

#### C. Forming a dynamic reference or pointer

- `as dynamic` is written at each use, so the choice stays visible.
- The path from the recorded container to the target is fixed: it cannot cross
  a pointer, an optional payload, a variant alternative, or an array element.
  It may *start* at an array element: `myCars[3].engine as dynamic` records
  `Car.engine`.
- A standalone value records "no container": every outward cast from it is
  absent.
- A plain reference with no known origin cannot become dynamic.
- **A containment path records only what was known where it was formed.**
  `dynamic outer cast` is present when the path passes through a container of
  the named type, and absent otherwise. Absent therefore means "the containment
  path does not show it inside one", not necessarily "not inside one". (Aligned
  during promotion, replacing an earlier wording that absent always means "not
  inside one"; the cast site cannot tell an unproved origin from a standalone
  value.)

  ```zax
  // Illustrative only
  inspect final : ()(carView : Car readonly loan &) = {
    view : Engine readonly loan & dynamic = carView.engine as dynamic   // records Car.engine only
    garage : Garage readonly loan & ? = view dynamic outer cast Garage  // absent, even if the Car is in a Garage
  }
  ```

  Two remedies keep the stronger knowledge. `within` makes the compiler reject
  the formation unless the path is proved. A parameter that asks for the
  knowledge (`& static`, or `& dynamic` formed by the caller) carries each
  caller's containment path in:

  ```zax
  // Illustrative only
  inspect final : ()(carView : Car readonly loan & static) = {
    if compile carView is recoverable as Garage readonly loan & { }   // decided separately in each copy
  }

  inspect(myGarage.car as static)   // this copy knows the Car sits at Garage.car
  inspect(standalone as static)     // this copy knows the Car is in nothing
  ```
- **A description may record a proved origin**, but only under the selected
  contract's rules, never one compiler's private analysis, because the
  description changes run-time results:

  ```zax
  // Illustrative only
  inspect final : ()(garage : Garage readonly loan &) = {
    carView : Car readonly loan & = garage.car
    view : Engine readonly loan & dynamic = carView.engine as dynamic
    // the contract proves carView came from Garage.car, so view records Garage.car.engine
  }
  ```

  The result is deterministic but can surprise: a refactoring that breaks the
  proof shortens the description silently, and the change only appears at run
  time.
- **The `within` assertion** fixes that. It goes on the path, before
  `as dynamic` or `as static`, names an exact member path, and is a compile
  error unless the selected contract proves that path:

  ```zax
  // Illustrative only; `within` and its grouping (finding J2) are aligned
  Depot :: type {
    garage : Garage
  }

  Garage :: type {
    car : Car
    spareCar : Car
  }

  view : Engine readonly loan & dynamic = carView.engine within Depot.garage.car as dynamic
  // error unless the contract proves carView is exactly Depot.garage.car;
  // view records Depot.garage.car.engine, or more if the proof reaches further
  ```

  A description needs one exact path: a plain `carView` carries nothing to say
  which of two candidate cars it is, so the assertion names the path. A
  type-only shorthand (`within Depot`) is allowed when exactly one candidate
  path exists. Like the contract shorthand, it breaks when a second candidate
  is added, with an error naming each path.

#### D. The four reference forms for outward recovery

| Form | Outward recovery |
| --- | --- |
| `&` | Only proved (`outer cast` under a selected-contract proof) or claimed (`safe<exact-origin>`) |
| `& ?` | The result of a checked cast |
| `& dynamic` | Carries a description; checked casts give `?`; proved or claimed casts give a non-optional result |
| `& dynamic ?` | The result of a checked cast that keeps the rest of the description |

**Thinning.** Dropping `dynamic` is always allowed when the destination does
not declare it:

```zax
// Illustrative only
carThin : Car readonly loan & ? = view dynamic outer cast Car           // the description is dropped
carFat : Car readonly loan & dynamic ? = view dynamic outer cast Car    // still records Garage.car
```

- Dropping is permanent without a visible path or proof.
- It narrows the loan to what the destination can reach.
- Contract lenses thin only by casting to the concrete type.
- An interior owner cannot thin (finding M).

#### E. Outward casts

**Plain `outer cast`** stays unchanged in meaning. It never fails at run time,
needs a selected-contract proof or a `safe<exact-origin>` claim, and is a
compile error otherwise.

**The target may be a type** when exactly one path exists. Full multi-level
paths are also allowed. This is the nested-path form composition left as
future work, without arbitrary ancestor discovery:

```zax
// Illustrative only
proved : Car & = engineRef outer cast Car                // Car holds exactly one Engine
far : Garage & = engineRef outer cast Garage.car.engine  // a full path across two levels
```

**`dynamic outer cast Type` replaces `tracked outer cast`.** The operator word
means "checked at run time, using the knowledge the operand carries at run
time":

- a dynamic pointer uses its description;
- a contract lens uses its dispatcher;
- a managed pointer uses its control block;
- an operand with none of these is an error.

`tracked outer cast` cannot become plain `outer cast`. For references, the
result types differ (`& ?` against `&`). For pointers, the types match, but a
mismatch would look exactly like a vacant source.

**Control blocks reach every level.** The control block knows the root type and
address, and the pointer knows its target. `inner` paths cross only direct
members, so root type plus offset identifies the path:

```zax
// Illustrative only
engine : Engine * strong = inner car.axle.engine
axle : Axle * strong = engine dynamic outer cast Axle   // present
```

This costs a run-time search of the root type's layout. A dynamic pointer does
the same with one load, so teach `as dynamic` for code that casts often.
**Zero-size places:** if every candidate gives the same container address, the
cast succeeds. If the candidates record different `final` or `varying` for that
container, the destination must fit all of them, or the result is absent.

**An outward result may stay dynamic**, recording the rest of the path. Going
outward drops path parts from the end, so each description names its parent
statically.

**Under a selected-contract proof**, `dynamic outer cast` follows
composition's three-way rule. This settles both questions carried from 044:

```zax
// Illustrative only; assumes a selected contract that requires this proof
drawLocal final : ()() = {
  myCircle : Circle
  shape : Drawable readonly loan & dynamic = myCircle as dynamic

  circle : Circle readonly loan & = shape outer cast Circle
  // the proved form

  safe<exact-origin>{
    again : Circle readonly loan & = shape dynamic outer cast Circle
  }
  // error: a redundant claim

  maybe : Circle readonly loan & ? = shape dynamic outer cast Circle
  // error unless inside intent<redundant-outer-check>
}
```

Without such a contract, a compiler's private proof changes nothing. A
compiler can be asked to verify a claim, which proves the claim safe where
the specification does not. That never makes the claim unnecessary or
changes acceptance.

#### F. Going inward

Going inward keeps the full path and never fails. Each description has one
child entry per member of its target type, at a fixed slot. The code that
writes `as dynamic` knows the root, so it emits the description for that
position with everything below it:

```zax
// Illustrative only
crank : Crankshaft readonly loan & dynamic = view.crankshaft as dynamic
// one load from view's description: crank records Garage.car.engine.crankshaft
back : Garage readonly loan & dynamic ? = crank dynamic outer cast Garage   // can reach Garage again
```

Cost: static table size. Each position where `as dynamic` is written brings in
descriptions for every member position nested below it. Only whole-program
compilation can prune unused entries.

#### G. Qualifiers, stances, and loans on recovery

**The reference's own qualifiers describe the target**, as for any reference.
They are checked where the reference is formed against the member's
declaration. Access (`readonly`, `writable`) written on the reference is the
most it grants at any level. A dynamic reference counts as a loan of
everything its description can reach, as a contract lens counts as a loan of
its whole original value.

**`final` and `varying` are recorded per level.** Member places are fixed by
the container type; the outermost place is known where the reference is
formed. Recovery checks the destination against the record:

```zax
// Illustrative only
Car :: type {
  engine varying : Engine varying          // the engine can be replaced on its own
}

parked final : Car final = makeCar()

view : Engine writable varying loan & dynamic = parked.engine as dynamic
view. .= makeEngine()                      // fine: the engine's place is varying

asFinal : Car writable final loan & ? = view dynamic outer cast Car       // present
asVarying : Car writable varying loan & ? = view dynamic outer cast Car   // absent: the Car's place is final
```

A managed root's `final` or `varying` is already recorded in its control
block; current composition relies on this.

**A pointed-to value keeps the stance it was given, or becomes `loan`.** This
holds for every pointer, owning ones included, and for every recovery:

- **Why handovers cannot change it.** Handing over a value by value builds a
  new value, so the new owner's declaration governs. Handing over a pointer
  moves the handle; the pointed-to value stays in the same place and keeps
  exactly what was granted, as for a reference. Without this rule, a `move` or
  pinned declaration could be defeated by passing the pointer through
  `as last` into a pointer whose pointed-to stance is different.
- **`loan` is always allowed.** Any stance can become `loan`, because a loan
  builds nothing. A target can always be written `loan` when the pointer is
  formed, and a recovery destination can always declare `loan`.
- **A pinned target pins every container recovered from it.** Moving or copying
  a container would move or copy the target inside it.

```zax
// Illustrative only
first : Package move * unique = @
pinned : Package loan * unique = first as last    // fine: move becomes loan; the Package is pinned from now on

second : Package move * unique = @
widened : Package * unique = second as last       // error: second's Package was given move;
                                                  // a handover keeps move or changes it to loan
```

| Place | The recovered declaration's stance |
| --- | --- |
| The target | The member's declared stance or `loan`, written on the dynamic pointer and checked when it is formed |
| A container in between | That member's declared stance (recorded) or `loan`; `loan` only, if the target was written `loan` |
| The outermost container, for an owner | The pointed-to stance the source owner held (recorded) or `loan`; `loan` only, if the target was written `loan` |
| The outermost container, for a borrower | `loan` |
| A contract lens | `loan`: the contract member is always pinned |

When the target keeps its declared stance, copying or moving a recovered
container is the container type's own business, including any user-defined
copy that builds a fresh member instead of copying it.

```zax
// Illustrative only
Package :: type {
  label : Label move
  weight : Integer
}

first : Package move * unique = @
labelOwner : Label move * dynamic unique = inner first.label as dynamic as last
// the description records: Package.label, outermost stance move

back : Package move * unique = labelOwner dynamic outer cast Package as move
// fine: the Package keeps the move it was given

copied : Package * unique = labelOwner dynamic outer cast Package as move
// the Package was given move, not copy: an error where the formation is visible;
// otherwise copied is vacant and labelOwner keeps ownership

safeBack : Package loan * unique = labelOwner dynamic outer cast Package as move   // fine: loan is always allowed

second : Package * unique = @
weightOwner : Integer loan * dynamic unique = inner second.weight as dynamic as last
moved : Package * unique = weightOwner dynamic outer cast Package as move
// error: weight is pinned, so a Package recovered through weightOwner must be declared loan
```

The destination's declaration decides the recovered stance. The transfer after
the cast (`as move` or `as last`) applies only to the source pointer:

- `as move` keeps the source usable if the cast fails;
- `as last` finishes the source either way.

A pinned target is known from the types, so a destination that is not `loan`
is a compile error there. The check against recorded stances is made
at compile time when the formation is visible, proved, or fixed by `within`.
Otherwise it is made at run time, and a mismatch gives absent or vacant.

#### H. `& static` and `* static`

These are the per-copy counterparts of `dynamic` for placement, and they apply
to references and pointers to ordinary types. The compiler builds one copy of
the function for each position passed, and each copy knows the full path.

For ordinary types, the callee states what it needs, and the caller supplies
it:

| Form | What the callee asks for | Run-time size | Cost |
| --- | --- | --- | --- |
| `Engine &` | nothing beyond the target | thin | none |
| `Engine & static` | the position, fixed in each copy | thin: nothing is carried | one copy of the function per position passed |
| `Engine & dynamic` | the position, carried at run time | wider: address plus description | a check on each outward cast |

**Teaching: one meaning of `static`.** On a contract reference, `static` means
"per concrete type"; on a reference to an ordinary type, it means "per
position". Both mean that the knowledge is fixed in each compiled copy
rather than carried. Teach that shared meaning so readers do not see two
unrelated uses of the word.

```zax
// Illustrative only
report final : ()(engine : Engine readonly loan & static) = {
  if compile engine is recoverable as Car readonly loan & {
    car : Car readonly loan & = engine outer cast Car   // proved in this copy
    use(car.)
  }
}

report(myGarage.car.engine as static)   // a copy for Garage.car.engine
report(myTruck.engine as static)        // another copy; the Car branch is compiled away
report(plainEngine as static)           // error: plainEngine's position is unknown here
```

- `as static` needs a position known at the call, from a visible path, a
  proof, `within`, or another static reference.
- **Parameters and locals only.** Static members would make every type that
  contains one effectively generic, with incompatible versions. An explicit
  generic says that honestly.
- **No static owners.** A container of static owners could hold only one
  concrete type, and the container type has no way to name it. A generic
  parameter is exactly that way. Without containers, a static owner lives
  only inside one tree of calls, where a generic over the typed owner says the
  same thing. Teach this reason rather than presenting the asymmetry with
  `& static` as arbitrary. The same applies to `* static strong` and the
  other managed roles.
- **One-body functions cannot take static parameters.** A function stored as
  a callable value, placed in a replaceable `varying` slot, used to fulfill a
  contract role, or exported needs one body. It therefore cannot take a
  `& static` or `* static` parameter, and a contract role cannot declare one.
  This is the existing contract rule applied to the same situation, and the
  compiler never adds `dynamic` for you. A role in a type is unaffected.

  ```zax
  // Illustrative only
  onReport : ()(engine : Engine readonly loan & static) = report
  // error: a callable value needs one body; declare the parameter & dynamic

  reportCarEngine final : ()(car : Car readonly loan &) = {
    report(car.engine as static)    // a wrapper with a fixed path is fine
  }
  onCarEngine : ()(car : Car readonly loan &) = reportCarEngine
  ```

- **No checked `?` cast on a static reference.** `dynamic outer cast` on it is
  an error, as for a static contract lens today. The optional would mislead,
  and its dead branch would have to compile in every copy.
- **The recovery test:**

  | What the code knows | Test |
  | --- | --- |
  | Known `static` | `if compile ... is recoverable as` only |
  | Known `dynamic` | `if ... is recoverable as`, checked at run time |
  | A contract parameter that lets the caller choose | `if ... is recoverable as` |
  | A value whose type is a generic's type parameter | `if ... is recoverable as`, because an instantiation may be a contract whose dispatch the caller chose |
  | A plain reference | Error: use `within` or a proved `outer cast` |

  The run-time form is also the "test before getting the concrete type back"
  that the contract follow-ons input left open.

#### I. The `is fulfilled` test follows the same rule

This changes current contracts:

```zax
// Illustrative only: the two lines that change
checkStatic final : ()(target : Notifying readonly loan & static) = {
  if compile target.notify is fulfilled { }   // fine
  if target.notify is fulfilled { }           // error: target is static; write if compile
}

if myAlarm.alerts.notify is fulfilled { }     // error: Alarm is known here; write if compile
```

The contract's own functions, parameters that let the caller choose, and
`& dynamic` parameters are unchanged.

**Generics follow the caller-chooses rules, not the strict rule.** A generic
is built per instantiation. But if a type parameter can be a contract, an
instantiation such as `ring$(Drawable)` receives a lens whose dispatch the
caller chose. One generic body serves both kinds of instantiation, so it
follows the rules for a parameter that lets the caller choose:

```zax
// Illustrative only; `as dispatched` is finding Q
ring$ final : (Target : type)()(target : Target readonly loan &) = {
  if target.notify is fulfilled { }   // fine: compile time for a concrete type,
                                      // run time for a contract passed as dynamic
  drawOne(target as dispatched)       // forwards whatever the caller chose
  if compile target.notify is fulfilled { }
  // error in any instantiation where the answer is not known at compile time
}
```

So the strict `if compile` rule applies only where code knows it is static:
a `& static` parameter or a value of a known concrete type. The maintainer
confirmed that a type parameter can be instantiated with a contract, and that
generics use `as dispatched` and plain `if` for both cases (finding Q). The
generics owner does not state this today, so promotion must state it there.

The [partials](../../language/partials.md) hook-point test already uses
`if compile`, because it asks about a type, so partials need no change.

#### J. Receivers and callable values

A member function reaches its container through a placement receiver:

```zax
// Illustrative only
Engine :: type {
  owningCar final : (result : Car readonly loan & ?)() bound readonly dynamic = {
    return _ dynamic outer cast Car
  }

  report final : ()() bound readonly static = {
    // one copy per position this is called at
  }
}

myCar.engine.owningCar()   // the compiler passes the Car.engine description
plainRef.owningCar()       // error: plainRef carries no description
```

- **`static` receivers** are allowed only on `final` functions, because a
  replaceable `varying` slot holds one body. A static-receiver function cannot
  be exported. Binding one into a callable value is allowed only where the
  position is known, because the binding picks the copy.
- **`dynamic` receivers** work with every `bound` form. `bound dynamic R`, for
  an owning or observing role `R`, stores its receiver exactly as a
  `* dynamic R` pointer would. Plain `bound dynamic` borrows like `& dynamic`.
  Each role follows the pointer role of the same name, including interior
  targets (finding M) and weak invocation being empty after release:

  ```zax
  // Illustrative only
  sharedEngine : Engine * dynamic strong = inner sharedCar.engine as dynamic

  kept : (result : Car readonly loan & ?)() bound dynamic strong = sharedEngine.owningCar
  // holds its receiver as an Engine * dynamic strong: shares sharedCar's block, keeps Car.engine

  watched : (result : Car readonly loan & ?)() bound dynamic weak = sharedEngine.owningCar
  // holds an Engine * dynamic weak; calling it is empty once the Car is released
  ```

  `strong` does not imply `dynamic`. If it did, every pointer with a control
  block would carry a description, or would point into a per-target slot
  inside the block, whether or not any code needed it.
- **Callable slots.** `bound dynamic` slot capacity is needed only for a
  function with a dynamic receiver bound from a description known only at run
  time. An ordinary or static receiver needs only `_`. A dynamic receiver bound
  at a known position fits plain `bound`, because the compiler builds a body
  that passes the description itself.

  ```zax
  // Illustrative only
  slot : (result : Car readonly loan & ?)() bound
  slot = myCar.engine.owningCar        // fine
  slot = view.owningCar                // error: plain bound has no room for a run-time description

  wideSlot : (result : Car readonly loan & ?)() bound dynamic
  wideSlot = view.owningCar            // fine
  ```

- **Order of the words after a function's parameter list:**

  1. `bound`;
  2. the access and stance of `_`;
  3. `dynamic` or `static`;
  4. a lifetime role;
  5. `atomic`.

  ```zax
  // Illustrative only
  owningCar final : (result : Car readonly loan & ?)() bound readonly dynamic = { }
  wideSlot : (result : Car readonly loan & ?)() bound readonly dynamic strong atomic
  ```

  This mirrors a pointer type, `Drawable readonly loan * dynamic strong atomic`:
  the words describing the value come first, then the description word, then
  the ownership role. The qualifiers owner defines no order for these words
  today, so its canonical ordering needs this rule. As for every word list, the
  compiler enforces the order and never fixes it; a formatter may reorder.

#### J2. Forming `within` and owner paths

- `within` binds to the path on its left and is allowed only directly before
  `as dynamic` or `as static`. It changes no value or type.
- `inner path as dynamic as last` groups as `((inner path) as dynamic) as last`.
  As for contract owners today, `as last` transfers the pointer at the start of
  the path, never the member.

The operator catalog records both groupings.

#### K. Routes and intent

- `tracked via` becomes `dynamic via`. The routed function must return a
  dynamic result. `= existing` and automatic `expose` never discover it.

  ```zax
  // Illustrative only
  possibleOwner final : (result : Car loan & ?)() = dynamic via engine.selectedPeer
  // selectedPeer returns Engine loan & dynamic
  ```

- `intent<redundant-outer-tracking>` becomes `intent<redundant-outer-check>`.
  It covers `dynamic outer cast` and `dynamic via` when the selected contract
  already proves the origin.

#### L. Equality and vacancy

- Two dynamic pointers are equal when they point at the same place. A
  description is extra knowledge, not part of identity.
- All vacant general dynamic pointers are equal.
- A general dynamic pointer may start vacant without a source.

Contract pointers keep their current rule (equal only with the same
dispatcher). Why the rules differ: a vacant contract pointer can stand for
different original types, each with its own Nothing instance. A general
dynamic pointer always has one pointed-to type, and its descriptions may
differ only because one path was better known than another.

#### M. Owners of a contained value

A **thin** blockless `unique` or owning raw pointer still must point at its
allocation root, because it holds one address. A **dynamic** one may point
inside the allocation: its description leads to the root, and the root's
allocation record gives the destructor and arena. Contract owners lose their
root requirement the same way.

```zax
// Illustrative only
consume final : ()(engine : Engine move * dynamic unique) = {
  // owns the whole Car, sees only the Engine; ending engine destroys and frees the whole Car
}

carOwner : Car move * unique = @
consume(inner carOwner.engine as dynamic as last)   // carOwner is vacant; nothing is dereferenced

fourth : Drawable loan * dynamic unique = inner myScene.circle.drawing as dynamic as last
// legal now: owns the whole Scene, seen through Circle's Drawable member
```

**`inner` is required whenever a path that forms an owner crosses an ordinary
member.** Without it, `container.b as last` means "move `b` out". If `b` is a
pointer member, it means "hand over `b`'s allocation":

```zax
// Illustrative only
MyType :: type {
  b : MyInnerType
  p : MyInnerType * unique
}

container : MyType * unique = @
narrowed : MyInnerType * dynamic unique = inner container.b as dynamic as last
taken : MyInnerType * unique = container.p as last             // moves the member pointer out
wrong : MyInnerType * dynamic unique = inner container.p as dynamic as last
// error: the result would point at the pointer member, so its type is MyInnerType * unique * dynamic unique
```

- A contract owner formed directly on the root value's own contract member
  needs no `inner`, as today: `myCircleOwner.drawing as dynamic as last`.
- Forming a reference needs no `inner`: `func(container.b as dynamic)`.
- `inner` keeps its sharing role for `strong` and `weak`, and with it the
  intent for an interior pointer that follows replacement.

What changes in current pointer rules:

| Today | With dynamic owners |
| --- | --- |
| Interior targets cannot be blockless `unique` or owning raw | They can, if the pointer is dynamic |
| `inner` on a `unique` root is an error (a second owner) | With `as last` and a dynamic result, it is a transfer; without them it stays an error |
| Thinning | Allowed only at the root: dropping `dynamic` from an interior owner is an error, or vacant when not known; cast outward to the root first |
| Claims from `strong` | `Engine * dynamic strong` to `Engine * dynamic unique` works for an interior target when it is the only owner and no `weak` pointers remain; the block is retired |
| Thread transfer | A dynamic `unique` crosses threads directly, even when interior |
| `is allocation root` | Unchanged: false for an interior target |
| `unsafe cast` | Error on a dynamic owner |

Teaching cost: `consume` can keep a much larger allocation alive than its
parameter type suggests.

**Moving the target out is ordinary member behavior.** An interior owner is an
owner, so the owner rules apply through it, limited by the stance written on
the target:

```zax
// Illustrative only
consume final : ()(engine : Engine move * dynamic unique) = {
  spare : Engine = engine. as move   // fine: moves the Engine out of the Car
}   // ending engine destroys the whole Car, including its moved-from engine member
```

Transfer stances already say a member can be moved or taken through writable
access, and that destructors must cope with what `last` leaves behind. A
pointer written `Engine loan * dynamic unique` could not move the engine out.
Nothing here needs special teaching.

#### N. Other consequences of retiring `outer tracked`

- Construction, copy, move, and replacement no longer set up placement
  metadata. Byte relocation has no placement exception.
- Structural shapes lose the hidden root component and its anchor rules.
- `union unsafe` loses the `outer tracked` exclusion. A raw `* dynamic`
  borrower is admissible exactly when a raw borrower of the same pointed-to
  type is. Dynamic references and managed dynamic pointers stay excluded.
- Dynamic pointers are their own structural leaves, not compatible with thin
  pointers.
- The composition table of recovered `final` or `varying` loses its
  `outer tracked` row and gains a description row.

#### O. The opaque facilities stay

An empty contract is not a replacement. It works only for types that opt in,
it reads as an object-oriented root `Object`, which fits Zax poorly, and its
pointed-to value is always pinned, so it could never recover `copy`. The
facilities may be explained as pointers whose pointed-to type is erased and
which carry a type-and-stance record. Their spelling is unchanged.

#### P. Representation

The compiler and target choose the representation. The choice is predictable
and documented per compiler and target, never undefined behavior, and the
same throughout one compilation. Size is observable and may differ between
targets. Exported functions need the choice fixed by an ABI. Layouts
discussed, all valid choices:

- **three words:** address, control block, description;
- **two words:** address and description, with the control block found from
  the allocation root;
- **a control-block slot:** the pointer points to a per-target entry inside the
  control block, which holds the description and leads back to the block.

The second layout cannot find a detached control block unless the allocation
record links to it. That constrains the future arena and control-block
interface; it is not a language decision (capture C2).

#### Q. Forwarding the caller's dispatch choice with `as dispatched`

Inside a function that lets the caller choose, current design lets the
parameter be passed on only with `as dynamic`. A static copy therefore falls
back to dynamic dispatch as soon as it passes the value on, and no code can
ask which choice the caller made:

```zax
// Current design
drawTwice final : ()(shape : Drawable readonly loan &) = {
  drawOne(shape as dynamic)   // drawTwice's static copy for Circle now calls drawOne's shared copy
}
```

**`as dispatched` forwards whatever dispatch the caller chose.** The cost stays
visible at the call, because it reads as "the same cost my caller accepted".
**`if compile x is static` and `if compile x is dynamic` ask which choice
was made.** Each compiled body answers separately, so a static-only branch can
use forms such as `if compile ... is recoverable as` or a proved plain
`outer cast`:

```zax
// Illustrative only
drawTwice final : ()(shape : Drawable readonly loan &) = {
  drawOne(shape as dispatched)  // static copy: passes as static; shared copy: passes as dynamic

  if compile shape is static {
    // built only into static copies: the concrete type is known here
    if compile shape is recoverable as Circle readonly loan & {
      circle : Circle readonly loan & = shape outer cast Circle
    }
  } else {
    // the shared copy: run-time forms only
  }
}
```

- Both forms apply to a contract parameter that lets the caller choose and to
  a value of a generic's type parameter. A type parameter can be a contract, so
  generic bodies use `as dispatched` and plain `if`, and the right choice is
  made for each instantiation (finding I). In an instantiation for a concrete
  type, `as dispatched` passes as static, because that copy knows its type.
- The query is allowed only with `if compile`. Every compiled body, including
  the shared copy, knows which form it is, so a plain `if` would wrongly
  suggest a run-time test.
- The spelling reuses the dispatch words and the existing `is` test form.
- **Why `as dispatched`.** It names what is forwarded: the dispatch, which is
  the name for the `static`/`dynamic` choice on every reference (finding S).
  `as given` was the earlier candidate, but it leaves open what was given.
  Rust's framing of `dyn` versus `impl` as a choice of dispatch method
  supports naming the forwarded thing after dispatch. Also considered:
  `as received`, `as chosen`, `as passed`, `as forwarded` (which suggests
  stance forwarding, as C++'s `std::forward` does), `as either`, and
  `as current`. **Risk:** many programmers hear "dispatched" as "dynamically
  dispatched". Teaching states the rule in the same sentence: "`as dispatched`
  passes on the dispatch your caller chose, static or dynamic. It never forces
  dynamic dispatch."
- **No stance version is needed.** A parameter's stance is written in its type
  and the caller's stance must match it, so the body always knows the stance
  and can write it explicitly. Generic bodies are already checked per
  instantiation for stances. Dispatch is different because a caller-chooses
  parameter really has two compiled forms, and the body cannot know which one
  it is in.

#### S. Teaching terms

This record's discussion words are not teaching vocabulary. Promotion uses
these terms:

| Discussion word in this record | Teaching term |
| --- | --- |
| description, placement knowledge, position (what a dynamic reference carries) | **containment path**: the chain of containers from the outermost one recorded down to the target, for example `Garage.car.engine` |
| the `static`/`dynamic` word on any reference or pointer | **dispatch**: how code gets what a reference needs beyond its address, either built into each compiled copy (`static`) or carried at run time (`dynamic`). For contracts, that is the role table; for ordinary types, the containment path. |
| placement receivers | static and dynamic receivers |
| `as given` | `as dispatched` (finding Q) |

- **Why "containment path".** "Placement" already has other meanings, for
  example control-block placement in pointers. "Path" alone is too generic,
  "origin" belongs to lifetimes, "provenance" to pointers, and "route" to
  `via`. "Containment" is composition's word for stored members, so the term
  says exactly what is carried.
- **Why widen "dispatch".** The qualifiers owner already calls the word after
  `&` or `*` "the dispatch". One name for that position in a type is clearer
  than two. Teaching must state that an unmarked reference means different
  things in the two cases: for an ordinary type it carries nothing, and for a
  contract parameter the caller chooses (R14).
- **The `dynamic` in `dynamic outer cast`** means "checked at run time, using
  whatever the operand carries", which can be a control block on a pointer
  whose own dispatch is not `dynamic` (finding E). Teaching defines the cast's
  word separately so readers do not think the operand must be dynamic.
- **The concept owner** is `language/containment-paths.md`, "Zax containment
  paths: reaching containers from members".

#### T. Conversions drop the containment path

A containment path describes where a value of the pointed-to type sits. It
does not describe a different type at the same address:

```zax
// Illustrative only
asView : EngineView readonly loan & = view as shape EngineView readonly loan &
// fine: a thin same-storage view; the containment path is dropped

asDynamicView : EngineView readonly loan & dynamic = view as shape EngineView readonly loan & dynamic
// error: the containment path describes an Engine, not an EngineView
```

- Any conversion that changes the pointed-to type gives a thin result.
  Writing `dynamic` on its destination is an error. This covers compatibility
  views, coercive views, identity-type conversions, and `unsafe cast` to
  another type.
- An interior dynamic owner cannot become thin, so such a conversion on it is
  an error (finding M).
- On a dynamic borrower, `unsafe cast as S`, which changes only the stance,
  keeps the containment path. On a dynamic owner, every `unsafe cast` stays an
  error (finding M).

### Open items

None. Former O1 to O6 are settled: O1 in finding I, O2 in finding G, O3 and
the ordering in finding J, O4 dissolved into finding G (R11), O5 in finding M,
and the groupings in finding J2. Former O7 is finding Q, with R14. The first
dry run's questions F1 to F4 are settled in findings S, T, and H and in the
structure proposal.

### Captures and deferrals

Each capture is listed with its proposed destination and what reopens it.

- **C1. Representation hint.** A source hint that does not change meaning.
  Destination: [pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md),
  "Managed-pointer and `OpaqueOwner` layout". Reopen when a measured cost
  needs it.
- **C2. Locating a detached control block** from the allocation root.
  Destination: pointer and arena mechanics, the arena and control-block
  interface sections. Reopen when those interfaces are designed.
- **C3. Opaque facilities as erased-type dynamic pointers.** Destination:
  pointer and arena mechanics, beside the opaque recovery revalidation. Reopen
  with any review of type-erased ownership.
- **C4. Asking a dynamic reference which path it recorded.** Destination:
  [reflection](../raw/reflection.md), which also loses its `outer tracked`
  components. Reopen when debugging or serialization needs it.
- **C5. Recovering a non-`loan` value from a contract owner.** Destination:
  [contract follow-ons](../raw/contract-follow-ons.md). Reopen when a
  collection of owned values of different types needs elements moved out by
  value after recovery. A hidden recovery stance was rejected (R5).
- **C6. Static owners.** The current-owner teaching keeps the reason, and the
  reopening pressure goes to contract follow-ons: a function that takes
  ownership and destroys without storing, needs a copy per type, and for which
  a generic is clearly awkward.
- **C7. An escape for `?` on a static reference.** Destination: this record
  until promotion, then the owner of `& static`. Reopen if shared code that
  handles both static and dynamic references cannot be written cleanly.
- **C8. Contract follow-ons sections settled here.** "Getting the concrete type
  back from a static contract lens" and "A test before getting the concrete
  type back" are answered by finding H. They retire or shrink at promotion.
- **C9. Retyping a blockless `unique`.** The pointer-mechanics item on
  disposal information for a retyped blockless `unique` interacts with finding
  M's error on `unsafe cast` of a dynamic owner. Revisit together at
  promotion.
- **C10. Stance wording in the pointers owner.** Current
  [pointers and arenas](../../language/pointers-and-arenas.md) says, for
  `OpaqueObserver` recovery, "narrow to a stance whose permitted operations all
  fit inside what was put in" and "loan permits nothing, so it fits inside
  copy", and says a borrowing pointer's pointed-to stance "can only narrow".
  "Fit inside" reads as size and does not say what happens. At promotion,
  rewrite all three as "keeps the same stance or becomes `loan`", and state
  the rule for owning pointers too (finding G). Turning `writable` into
  `readonly` is a separate access rule and stays. Destination: the pointers
  owner, inside this promotion's change set.

### Rejected or superseded during discussion

- **R1. Restarting a description when going inward**, and the claim that a
  complete inward table cannot exist under separate compilation. Superseded by
  finding F.
- **R2. A type-level guarantee** (`& dynamic within Garage` in the type). Code
  that needs a carried guarantee uses `& static`.
- **R3. Static members and static owners.** Reasons are in finding H.
- **R4. An empty contract replacing the opaque facilities.** Reasons are in
  finding O.
- **R5. A hidden recovery stance for contract owners.** It would give
  authority the pointer's type does not show, and weaken the promise of
  `loan`.
- **R6. "Qualifiers describe the outermost container."** Superseded by finding
  G: qualifiers describe the target, and `final` and `varying` are recorded
  per level.
- **R7. One stance ceiling for every level**, based on the claim that a
  container's stance is always valid on its member. Declared stances belong
  to places, and members follow their own. Superseded by the per-place table
  in finding G.
- **R8. Letting a new owner's declaration widen the stance at a pointer
  handover**, based on the by-value precedent. A pointer handover moves the
  handle, not the value.
- **R9. Keeping `tracked outer cast` for managed pointers.** Superseded by
  `dynamic outer cast` (finding E).
- **R10. Shareable and dynamic as one "fat pointer" concept.** Superseded by
  finding B.
- **R11. Requiring a recovered container's stance to suit the stance written
  on the target**, which would have rejected copies a user-defined copy never
  makes. Superseded by "keeps its stance or becomes `loan`" in finding G: the
  target's stance is either the member's declared stance or `loan`, and only
  `loan` constrains containers.
- **R12. The strict `if compile` rule inside generics.** An instantiation may
  be a contract whose dispatch the caller chose. Superseded by finding I.
- **R13. "Fit inside" and "narrow" as stance vocabulary.** Replaced by "keeps
  its stance or becomes `loan`" (finding G, capture C10).
- **R14. A caller-chooses parameter form for placement.** For contracts, the
  caller really chooses: the callee needs only the contract, and dispatch is a
  cost tradeoff that belongs to the caller. For ordinary references, the
  callee states its need with `&` (deliberately thin), `& dynamic`
  (deliberately wider), or `& static` (deliberately per position), and the
  caller supplies it. A caller-chooses form would be a category mistake, not
  just an unneeded extra.

### Likely owners affected by promotion

Retiring `outer tracked`, `tracked outer cast`, `tracked via`, and
`redundant-outer-tracking` reaches:

- [composition](../../language/composition.md);
- [type definitions](../../language/type-definitions.md);
- [structural shapes](../../language/structural-shapes-and-compatibility.md);
- [unions](../../language/unions.md);
- [intent acknowledgements](../../language/intent-acknowledgements.md);
- [function invocation](../../language/function-invocation.md);
- [declarations and bindings](../../language/declarations-and-bindings.md);
- [operator catalog](../../language/operator-catalog.md);
- [terms](../../language/terms.md);
- [safety and analysis](../../language/safety-and-analysis.md);
- [lifetimes and references](../../language/lifetimes-and-references.md);
- the public `index.md`;
- raw `reflection.md`, `safety.md`, and `callable-selection.md`; and
- the one [teaching-debt log](../teaching-debt-log.md) entry that mentions
  `outer tracked`.

The new model also reaches:

- [contracts](../../language/contracts.md): dispatch and lenses, owners without
  the root requirement, `is fulfilled`, recovery stances, equality, and
  `as dispatched` and the `is static` / `is dynamic` query (finding Q);
- [pointers and arenas](../../language/pointers-and-arenas.md): dynamic owners,
  `inner`, interior rules, claims, costs, and the stance wording (C10);
- [transfer stances](../../language/transfer-stances.md): a pointed-to stance
  keeps its stance or becomes `loan`, and recovery;
- [lambdas and callable composition](../../language/lambdas-and-callable-composition.md):
  `bound dynamic` and its roles;
- [qualifiers](../../language/qualifiers.md): canonical ordering of the words
  after a function's parameter list;
- [generics](../../language/generics.md): `is fulfilled`, `is recoverable as`,
  and forwarding inside generic bodies (findings I and Q), and that a type
  parameter can be a contract. Partials need no
  change;
- raw [contract follow-ons](../raw/contract-follow-ons.md) and
  [pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md).

General dynamic pointers would otherwise be reconstructed from contracts,
pointers, and composition, so the dry run proposes a dedicated concept owner.

## Dispositions and promotion dry run

### First dry run, 2026-12-04: FAIL

The first run found four questions that blocked promotion. All four are now
aligned:

| Question | Disposition |
| --- | --- |
| F1. What to call what a dynamic reference carries, and the `static`/`dynamic` word | **Containment path**, and **dispatch** widened to every reference; `as dispatched` for forwarding (findings S and Q) |
| F2. Conversions on dynamic references and pointers | A conversion that changes the pointed-to type gives a thin result (finding T) |
| F3. One-body functions with `& static` parameters | The contract rule applies: such functions cannot take static parameters (finding H) |
| F4. A dedicated concept owner | `language/containment-paths.md`; "placement" was rejected because it has other meanings |

### Second dry run, 2026-12-05: PASS

Read-only, rerun with the F1 to F4 answers. Every aligned finding, from A to
T, maps to one lasting owner. Every capture has a destination, and the change
set below is complete. No new design, ownership, or integration question was
found. PASS does not authorize promotion.

Points checked in the rerun that needed no new alignment:

- Teaching must state that an unmarked reference carries nothing for an
  ordinary type, while an unmarked contract parameter lets the caller choose.
  This is a teaching obligation (finding S), not an open question.
- The `dynamic` in `dynamic outer cast` is defined separately from a
  reference's dispatch (finding S).
- In a generic instantiated for a concrete type, `as dispatched` passes as
  static (finding Q).
- No raw file is created or retired, so `project/raw/README.md` needs no
  change. `project/README.md` changes only at closure.
- The header table still says "not started". Closure marks the file
  historical.

#### Structure proposal

- **New owner** `language/containment-paths.md`, "Zax containment paths:
  reaching containers from members". It owns:
  - the model: a containment path, who carries it, and dispatch on ordinary
    references (findings B, S, and the model in brief);
  - `& dynamic`, `* dynamic`, `& static`, and `* static` on ordinary types;
  - forming them, including `within` and its shorthand (C, J2);
  - the four reference forms and thinning (D);
  - conversions that drop the containment path (T);
  - every outer-cast form, including the type shorthand, multi-level paths,
    `dynamic outer cast` across operands, and the three-way proof rule (E);
  - going inward (F);
  - recovered qualifiers and stances (G, except the general pointer stance
    rule);
  - static dispatch for ordinary types, its tests, and the one-body rule (H);
  - static and dynamic receivers (J, except slot capacity and ordering);
  - equality and vacancy (L);
  - the representation statements (P);
  - why `outer tracked` does not exist (A), as one short consequence-led
    paragraph, not as history;
  - in its boundaries section, the possible escape for `?` on a static
    reference (C7), stated by subject.
- **Composition** keeps routes. "Outer casting to an immediate container"
  becomes a short handoff with one example. `dynamic via` stays in its route
  sections.
- **Contracts** keeps dispatch for contracts, lenses, contract owners,
  `as dispatched`, the `is static` / `is dynamic` query, and the lens-specific
  parts of getting the concrete type back (`loan`, original type, nested
  contracts). It defines dispatch once in a way that also covers ordinary
  references, and links to containment paths for the general cast rules.
- **Pointers and arenas** keeps ownership roles, `inner`, interior dynamic
  owners (M), control-block recovery to any level, opaque facilities, and
  costs.
- **No other directory or index structure changes.** `index.md` gains one
  routing entry.
- **Raw files:**
  - `contract-follow-ons.md` loses two settled sections (C8) and gains C5 and
    C6;
  - `pointer-and-arena-mechanics.md` gains C1, C2, C3, and C9;
  - `reflection.md` gains C4 and loses `outer tracked`;
  - `safety.md` and `callable-selection.md` lose `outer tracked` and
    `tracked via`;
  - `pointer-ownership-deferrals.md` updates its "neither can point inside an
    allocation" comparison for dynamic forms.

  No raw file retires, and the raw index entries stay accurate.
- **Focused reading reaches containment paths** from `index.md`, from
  composition's handoff, and from the contracts and pointers links where outer
  casts are used. Raw material stays out of the ordinary reading paths.

#### Ownership map

| Finding | Lasting owner |
| --- | --- |
| A. `outer tracked` retires | Containment paths (the short paragraph); removals in composition, type definitions, structural shapes, unions, lifetimes, safety, intent acknowledgements, function invocation, declarations and bindings, operator catalog, terms, `index.md`, raw reflection, safety, and callable selection |
| B. Separate concepts | Containment paths, mental model |
| C. Forming, proof-extended containment paths, `within` | Containment paths |
| D. Four forms, thinning | Containment paths |
| E. Outward casts | Containment paths (all forms); contracts (lens-specific recovery); pointers ("Returning to the container", control-block recovery to any level); safety (`exact-origin` description and proof example); operator catalog (forms) |
| F. Going inward | Containment paths |
| G. Recovered qualifiers and stances | Containment paths (recovery table); transfer stances, "Pointers" (keeps its stance or becomes `loan`); pointers, "Stances on pointed-to values" (same rule, C10 wording) |
| H. `& static`, the one-body rule | Containment paths; contracts (one meaning of `static`) |
| I. `is fulfilled` rule, generics | Contracts, "Optional and relaxed roles"; generics (a type parameter can be a contract) |
| J. Receivers, slots, ordering | Containment paths (receivers); lambdas and callable composition (`bound dynamic` capacity and roles); qualifiers, canonical ordering |
| J2. Groupings | Operator catalog; containment paths |
| K. `dynamic via`, intent rename | Composition and function invocation (routes); declarations and bindings; intent acknowledgements |
| L. Equality and vacancy | Containment paths |
| M. Owners of a contained value | Pointers and arenas (unique, interior pointers, `inner`, shared to unique, thread transfer, costs, diagnostics); contracts, "Forming an owner"; raw pointer-ownership deferrals |
| N. Other consequences | Type definitions, structural shapes, unions, composition |
| O. Opaque facilities stay | No change beyond C10 |
| P. Representation | Containment paths; pointers, costs |
| Q. `as dispatched`, `is static` | Contracts, "Passing a parameter on"; generics |
| S. Teaching terms | Containment paths (definitions); contracts (dispatch defined once for every reference); qualifiers (the dispatch slot on ordinary references); terms |
| T. Conversions | Containment paths (rule); structural shapes and casting (local statements at compatibility views and `unsafe cast`) |

Rejected positions R1 to R14 stay in this record. Only the reasons that a
reader needs (for example, why there are no static members or owners) are
taught in owners.

#### Proposed change set

New:

- `language/containment-paths.md`.

Current owners changed:

- `composition.md`:
  - the outer-cast section becomes a handoff;
  - `tracked via` becomes `dynamic via`;
  - the recovered-stance table moves to containment paths;
  - Costs, Diagnostics, and Boundaries are updated.
- `contracts.md`:
  - static and dynamic dispatch, with dispatch defined once for every
    reference;
  - passing a parameter on (`as dispatched`, the query, the one-body rule
    shared with ordinary static parameters);
  - forming an owner (`inner` through ordinary members, no root requirement
    for dynamic owners);
  - getting the concrete type back (link to containment paths; the proved
    form);
  - optional roles (`is fulfilled`);
  - Costs, Diagnostics (including `as dispatched` wherever a call must write
    `as static` or `as dynamic`), and Boundaries.
- `pointers-and-arenas.md`:
  - stances on pointed-to values (C10);
  - unique ownership;
  - interior pointers (`inner` with `as last`, the root table, returning to
    the container);
  - shared to unique;
  - thread transfer;
  - opaque wording (C10);
  - Costs, Diagnostics, and Source stability.
- `transfer-stances.md`, "Pointers": keeps its stance or becomes `loan`, and
  recovery.
- `lambdas-and-callable-composition.md`, "Storage capacity": `bound dynamic`
  and its roles.
- `qualifiers.md`, canonical ordering: the words after a parameter list, and
  the dispatch slot on ordinary references and pointers.
- `generics.md`: contract instantiation, `as dispatched`, plain `if`.
- `type-definitions.md`: remove "`outer tracked` is an explicit type
  capability" and its metadata mentions.
- `structural-shapes-and-compatibility.md`: remove "`outer tracked`
  participates in structure"; dynamic pointers as leaves; compatibility views
  give thin results (T).
- `unions.md`: admissibility.
- `lifetimes-and-references.md`, "Published paths and outer casts": rewrite
  the example; a dynamic reference lends everything it can reach.
- `safety-and-analysis.md`: the `exact-origin` row and the proof example.
- `intent-acknowledgements.md`: `redundant-outer-check`.
- `function-invocation.md`: the `dynamic via` passage. This resolves the
  teaching-debt entry on its composition `via` paragraph.
- `declarations-and-bindings.md`: `dynamic via`.
- `casting.md`: "Does Not Own" points outer casting to containment paths;
  `unsafe cast` gives thin results, and is an error on a dynamic owner (T).
- `operator-catalog.md`: outer-cast forms, `within`, the `inner` grouping,
  `as dispatched`.
- `terms.md`: outer cast, dynamic outer cast, containment path, dispatch,
  static and dynamic references, and `as dispatched`.

Routers and project files:

- `index.md`: the type definitions line and a containment paths entry.
- `project/teaching-debt-log.md`: remove or resolve the entry.

Raw:

- `contract-follow-ons.md`;
- `pointer-and-arena-mechanics.md`;
- `pointer-ownership-deferrals.md`;
- `reflection.md`;
- `safety.md`;
- `callable-selection.md`.

#### Terminology and navigation

- **New terms:** containment path, static and dynamic references for ordinary
  types, `as dispatched`, and `within`.
- **Widened term:** dispatch, now the name for the `static`/`dynamic` choice
  on every reference and pointer.
- **Retired terms:** `outer tracked`, `tracked outer cast`, `tracked via`,
  `redundant-outer-tracking`, and "placement capability" in the `outer tracked`
  sense. "Placement" keeps its other meanings, such as control-block
  placement.
- **Links:**
  - every link to `composition.md#outer-casting-to-an-immediate-container` and
    its subsections moves to containment paths (contracts, pointers, operator
    catalog, terms, safety, lifetimes, casting);
  - links to `structural-shapes-and-compatibility.md#outer-tracked-participates-in-structure`
    are removed.

#### Material that stays out of current owners

- **Deferred to raw:** C1 to C6 and C9. C7 goes to the boundaries section of
  containment paths, by subject. C8 and C10 are carried out in this change
  set.
- **Future specification or implementation pressure, recorded qualitatively
  only:**
  - the exact layouts in P;
  - the static table size in F;
  - the search cost of control-block recovery.
- **Kept in this record only:** R1 to R14 and the discussion history.

#### Relocations and archive effects

Composition's outer-cast teaching relocates to containment paths. Nothing moves to
the archive until closure. At closure, this record archives unchanged, and no
current owner cites it.

#### Teaching plan for changed sections

| Section | Why the reader is there | What they already know | What changes for them | What they might wrongly try |
| --- | --- | --- | --- | --- |
| Containment paths, opening | They have a member and need its container | References, members, composition | Getting back to a container is something a reference must carry, prove, or claim; what it carries is a containment path | Expecting any `Engine &` to find its `Car` |
| Containment paths, dispatch and costs | Choosing a parameter type | Contract `& static` and `& dynamic` | The same dispatch words on ordinary types, with the callee choosing; an unmarked ordinary reference carries nothing | Expecting the caller to choose, as for contracts; storing a static-parameter function as a callable value |
| Containment paths, outer casts | Writing the cast | Optional results and claims | One checked form, one proved or claimed form, type shorthand, several levels; the cast's `dynamic` means "checked at run time" | Writing `tracked`; putting a `?` cast on a static reference; thinking the operand must be dynamic |
| Containment paths, recovery rules | Declaring the recovered type | Stances and qualifiers | `final` and `varying` and stances are recorded; the result keeps its stance or becomes `loan` | Widening a stance; expecting `varying` on a `final` root |
| Containment paths, `within` | A view must reach a container | Selected-contract proof | Asserting the path where the reference is formed | Expecting a proved containment path to grow silently and reliably |
| Containment paths, conversions | Viewing or casting a dynamic reference | Compatibility views, `unsafe cast` | A conversion to another type gives a thin result | Writing `dynamic` on the converted destination |
| Contracts, passing on | Forwarding a lens | Caller-chooses parameters | `as dispatched` and the `is static` query | Passing on with `as dynamic` and losing static dispatch; reading `as dispatched` as "dynamic" |
| Pointers, interior owners | Handing over part of an allocation | `unique`, `inner`, interior `strong` | A dynamic `unique` can own through a member | Using a thin `unique` into a member; omitting `inner` |
| Lambdas, slots | Storing a member function | `bound` capacity | `bound dynamic` only for containment paths known at run time | Assuming plain `bound` can hold any binding |

After promotion, the two independent reviews in
[review prompts](../review-prompt.md) apply to every changed section.

### Promotion, 2026-12-05

Authorized by the maintainer after the second dry run. Applied as the change
set above, with these differences:

- **Decision A (aligned during promotion):** absent from `dynamic outer cast`
  means "the containment path does not show it inside one". Finding C and the
  correction to finding A record it.
- **Added to the change set:** `project/raw/analysis-control-registry.md`,
  whose `exact-origin` row linked to a removed composition anchor.
- **Teaching-debt entry:** the dry run said the function-invocation entry
  would be resolved. Only its `outer tracked` term was removed, so the entry
  was updated, not resolved.
- **Composition's handoff heading** is now "Outer casting to a container",
  because outer casts are no longer limited to one level.
- **Pre-existing errors fixed** in sections this promotion changed:
  - the pointers diagnostic said `OpaqueReferenceObserver` recovery panics,
    which contradicts its own section (absent);
  - the contracts `fifth` example omitted the replacement intent; its `Scene`
    is now declared `final`;
  - the transfer-stances bullet said a raw borrower "holds only an address".

### Validation, 2026-12-05

Two independent reviews ran per [review prompts](../review-prompt.md):

- the comprehension review on GPT 6.2 Sol (high);
- the sentence-level review on Gemini 4 Neon (high).

The writer ran on Claude Opus. Every finding was decided as follows.

**Fixed: clear errors.**

- **Examples that contradicted the proof rules.** Several examples paired a
  proved cast with a checked cast on the same visible origin, or marked a
  locally proved reference as unknown: managed pointers, `asFinal`,
  `plainEngine`, `plainMotor`, and `Returning to the container`. The checked
  and unknown cases now take parameters.
- **`within`** now states that its right side names where the start of the
  path sits. The operator catalog calls it a binary phrase.
- **Claimed casts.** A claim may wrap plain `outer cast` (supplying the
  origin) or `dynamic outer cast` (skipping the check). Containment paths,
  the operator catalog, safety and analysis, and contracts now agree.
- **Stance table:** every container recovered through a borrower is `loan`
  (see the confirmation needed below).
- **Rows that said "stance" for `final` or `varying`** now say
  "`final` or `varying`".
- **`Package` examples** no longer reuse a source after transferring it; the
  run-time mismatch case is a separate function.
- **Interior owners:** the heading on pointers that are not dynamic is
  qualified, and only blockless dynamic owners are said to be unable to thin.
- **Optional spelling:** `& dynamic ?` is now `& dynamic?`, per canonical
  spacing.
- **Qualifiers:** the exception that an owning contract pointer always writes
  `dynamic` is restored.
- **Terms:** `as dispatched` moved to the contract paragraph.
- **Plain `outer cast` on a contract lens** names the original type; this is
  stated wherever the form is defined.
- **`dynamic via` with a pointer result** gives a vacant pointer, stated in
  composition, function invocation, and declarations.
- **Array elements:** crossing one is an error, with an example; starting at
  one is allowed.
- **Contracts:** the `wrong` example uses a fresh source; the `as static`
  exception inside `if compile shape is static` is shown.
- **Generics:** the example is marked as an illustrative spelling and states
  its assumption.
- **Discussion vocabulary removed:** "thin" in unions and lifetimes, "atomic
  structural leaf", and "builds nothing".

**Fixed: judgment calls adopted.**

- Overview table rows name their subject instead of using "it".
- The term "selected language contract" is glossed at its first use in
  containment paths and contracts.
- The reasons for errors are given where the errors appear: a plain
  parameter cannot become dynamic; a claim stays required for portability.
- Cost rows avoid unfinished comparisons, and are introduced as a cost model.
- `unique shareable` is added to the managed outer-cast rules.
- The zero-size case gives a vacant result, not absent.
- "A real cost to teach" and similar editorial phrasing were removed.

**Raised for confirmation, now resolved (aligned 2026-12-05).**

- **V1. Stances through borrowers.** The earlier table's "a borrower recovers
  `loan`" was a misalignment: the maintainer's intent was the same rule for
  owners and borrowers. The containment path records the stance that applies
  at each level where it is formed. Every container recovers that recorded
  stance or `loan`, through an owner or a borrower, and the ordinary borrower
  rules govern what a borrower does with it. A pinned (`loan`) target makes
  every container `loan`. Captures through `copy` and `loan` paths are
  different containment paths. This supersedes the borrower row of finding G.
- **V2. Test-then-cast.** A run-time `if x is recoverable as T` makes a plain
  `outer cast` non-optional inside its branch only when the compiler can see
  that the test established exactly what the cast asks for: the same operand,
  unchanged in between, the same container type, and no wider declaration.
- **V3. `immutable` and access.**
  - The access on a dynamic reference is the most it grants at every level,
    so `readonly` never yields a `writable` container.
  - `writable` on an `immutable` target changes nothing but carries outward.
    That lets a mutable container holding an `immutable` member be recovered
    `writable`.
  - A member reached through an `immutable` container is `immutable`.
  - The path records `mutable` or `immutable` per place. A recovered
    container may be declared `immutable` only when the path recorded it so.
  - For a future separately laid-out mutable variant inside an immutable
    container, the forced `readonly` behaves like a chosen one and carries
    outward. This fails safe, and holding a reference above it is the
    workaround.
  - Forbidding such variants was considered and set aside, because it removes
    a way to model data and has no workaround. Captured in
    [mutability-indexed type families](../raw/mutability-indexed-type-families.md).
  - **`immutable`, not `readonly`, for contained values.** `immutable` carries
    through every member path to the complete depth. Reasons:
    - qualifiers define it as a guarantee about the values, not about one
      path;
    - code that requires an `immutable` value can accept the member;
    - a `writable` path can still reach mutable containers further out.

    A member explicitly declared `mutable` is the exception. It keeps its
    declaration, but its path through the `immutable` container is `readonly`,
    as qualifiers already state, and that `readonly` carries outward. A future
    separate mutable variant follows the same rule.

**Rejected, with reasons.**

- **Zero-size places and pointer equality:** "equal when they point at the
  same place" already makes two different zero-size places unequal, and
  general pointer identity belongs to the pointers owner.
- **The `sole` example in contracts:** its comment states that the result is
  vacant while other owners remain, which is the point being taught.
- **Renaming "What a recovered container may do":** the heading names the
  reader's question, and other owners link to its anchor.
- **Rewrites that would add unaligned behavior:** for example, a three-way
  result, or what happens when a dynamic pointer is erased into an opaque
  observer. Capture C3 already covers that relationship.

### Re-review, 2026-12-05

After the V1 to V3 edits, the same two reviews ran again on the whole
containment-paths page and every passage revised after the first round.

**Fixed.**

- **Invalid examples.**
  - `view. .= makeEngine()` used `.` on a reference that is neither optional
    nor a pointer. The line was removed.
  - A managed-pointer example used `inner` on a replaceable `Car` without the
    intent; the `Car` is now declared `final`.
  - Several local examples paired a cast with an origin the selected contract
    could prove. The opening, results-stay-dynamic, and going-inward examples
    now take parameters.
- **Contracts subject drift.** "The query is allowed only with `if compile`"
  read as if it applied to `is recoverable as`; it now names
  `is static`/`is dynamic`. The same paragraph now states that
  `as dispatched` concerns contract dispatch only.
- **Proof rules.** "Members of the same type" is now "two members that can
  both reach the cast". The text no longer claims the checked form tells two
  same-type members apart, and the proof table distinguishes a proved-false
  location from a qualifier mismatch.
- **Diagnostics completed:** `as static` crossing an indirection, `as dynamic`
  on a plain parameter, thinning a dynamic `unique` or owning raw pointer, and
  any `unsafe cast` on a dynamic owner.
- **Smaller corrections.**
  - "the caller writes `as static`/`as dynamic` at every call" is scoped to
    static and dynamic parameters.
  - `final`/`varying` positions are explained before use.
  - A renewal example now shows that a dynamic reference lends every
    container.
  - "Stays optional" became "becomes optional".
  - `unique shareable` was added to the operator catalog's managed-pointer
    sentence.
  - Structural matching now requires the same kind and role.
  - The specification-like passages in safety and analysis and in function
    invocation were rewritten in plain voice.
  - Casting now has an example and a reason for the owner rule.
  - The remaining "builds nothing" was replaced.

**Derived from existing rules; please confirm.**

- **RR1. A run-time test establishes the container type, not the member
  path.** Inside `if engine is recoverable as TwoEngineCar ...`,
  `engine outer cast TwoEngineCar` stays an error under the type shorthand
  rule; use `dynamic outer cast` there.
- **RR2. A `safe<exact-origin>` claim around `dynamic outer cast`** vouches
  that the recorded path passes through a container of the named type. The
  cast still uses the recorded path to find the container.
- **RR3. Handing a dynamic interior `unique` to another thread** follows the
  contract-owner precedent: the compiler cannot see the whole allocation's
  type, so the program is responsible. Captured with the existing contract
  owner note in
  [pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md).
- **RR4. A dynamic `unique` or owning raw pointer may thin** when the compiler
  can see it targets its allocation root, because it then needs no path to
  free.

**Maintainer review, 2026-12-05.**

- **An empty containment path is no longer a plain error.** `as dynamic` on an
  operand about whose place nothing is known, not even its immediate
  container, is an error unless wrapped in `intent<unknown-containment-path>`,
  which forms the empty path on purpose. Reasons:
  - since decision A, an empty path never misleads (every cast is absent), so
    the remaining concern is only surprise;
  - the path records whatever the selected contract's rules prove, including
    a single visible caller, and `within` guarantees a minimum rather than
    capping it.

  A visibly standalone value is known to have no container and needs no
  acknowledgement. The category is added to the intent registry.
- **Contracts wording:**
  - "take the same words" now names the dispatch axis;
  - generic `as dispatched` now says it passes on the dispatch the value has
    in each instantiation. A generic parameter declared `& static` or
    `& dynamic` is passed on with that word.

  The operator catalog row matches.

**Resolutions (maintainer, 2026-12-05).**

- **RR1 and RR2** are confirmed as written.
- **RR3** is kept as written: the program is responsible, as for contract
  owners. It is recorded as a design pressure that thread design may
  reverse, for these owners and for contract owners alike. The raw note in
  pointer and arena mechanics lists two options: forbid the transfer until
  the owner is cast to its root, or record thread permission in the
  containment path.
- **RR4.** A dynamic `unique` or owning raw pointer can drop `dynamic` where
  it is known to point at its allocation root:
  - a proof;
  - an `is allocation root` test the compiler can follow;
  - or a new `safe<allocation-root>` claim. A false claim is undefined
    behavior.

  Writing `dynamic` where it is not needed is never an error, though a lint
  may point it out. `allocation-root` is added to the safety category table
  and the analysis-control registry.

**Judgment calls not adopted.**

- Further pronoun-level rewording in table cells.
- Renaming the receiver example's types.
- Adding a binding example to the receivers section; lambdas already shows
  one.
- Rewriting the older `pointers-and-arenas.md` sentence "A borrowing
  raw-pointer parameter ... must write" (code as actor). It is outside the
  change and is logged below.

**Logged as teaching debt.** These findings concern older passages this
promotion did not change. They are entered in the
[teaching-debt log](../teaching-debt-log.md) under "Older passages found by
the work-item 045 reviews":

- contracts "Static and dynamic dispatch", where the cost wording says every
  role use is indirect and calls it "`Ledger`'s dispatcher";
- "Moving between `unique` and an owning raw pointer always works";
- the `install` example moving the pointer before testing the pin;
- composition's "orthogonal results";
- the `inner` table's use of "root" for the source pointer;
- opaque "truth" wording.
