# Zax composition

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers building types from stored components and choosing which component surfaces the container presents |
| Applies To | Named containment; independent `own`, `preferred`, and `expose`; semantic-indirection boundaries; published data paths; singular and family composition routing and filtering; abstract roles on types, taking them on with `fulfill`, and fulfillment; outer casting and exact-origin proof; costs, diagnostics, formatting, and source stability; not a formal grammar or specification |
| Implementation State | Not established by this repository |
| Owns | The complete programmer-facing composition model; data publication and collisions; expected-type projection; generated behavior exposure and unchanged results; `via`, `tracked via`, `via family`, and `existing`; exact and outer-family fences; composition-specific mapping eligibility; `abstract`, `abstract optional`, `abstract relaxed`, `abstract optional relaxed`, and `fulfill` on types; fulfill members and hook points; partials and published names; the short and long fulfillment forms; roles whose type has roles; routed value fulfillment; the shared mechanical filter used by identity exposure; `outer`, `outer tracked`, `outer cast` and `tracked outer cast` (including role-preserving outer casts of managed pointers and their operand-shaped failure), composition-specific exact-origin proof, and the `safe<exact-origin>` claim |
| Does Not Own | Contracts, their dispatch, and passing them to functions ([contracts](contracts.md)); ordinary declarations and member lookup ([declarations and bindings](declarations-and-bindings.md)); callable selection and compatible visible prototypes ([function invocation](function-invocation.md)); shared operator discovery and selection ([operators](operators.md)); [structural shape and compatibility](structural-shapes-and-compatibility.md); qualification meaning ([qualifiers](qualifiers.md)); general transfer semantics ([transfer stances](transfer-stances.md)); complete semantic-wrapper behavior ([optional values](optional-values.md), [variants](variants.md), and [unions](unions.md)); reference origin and lifetime ([lifetimes and references](lifetimes-and-references.md)); ordinary lifecycle behavior ([construction and destruction](construction-and-destruction.md)); identity admission and projection ([identity types](identity-types.md)); pointer ownership ([pointers and arenas](pointers-and-arenas.md)); or the reusable claim and unsafe model ([safety and analysis](safety-and-analysis.md)) |
| Source / Provenance | Legacy composition intent, reconciled with current declaration, invocation, operator, transfer, lifetime, construction, identity, and safety design |
| Supersedes | Legacy composition design formerly published at the repository root |

## Mental model

Ordinary named containment is the foundation of Zax composition:

```zax
Engine :: type {
  rpm : Integer

  start final : ()() = {
  }
}

Car :: type {
  engine : Engine
  wheels : Integer
}

prepare final : ()(car : Car mutable writable loan &) = {
  car.engine.rpm = 2000
  car.engine.start()
  car.wheels = 4
}
```

`Car` contains an `Engine`. The stored member has its own name, place, value,
and lifecycle. Nothing implies that a `Car` *is an* `Engine`.

The `own` word can make selected data paths more convenient:

```zax
Car :: type {
  engine own : Engine
  wheels : Integer
}

prepare final : ()(car : Car mutable writable loan &) = {
  car.engine.rpm = 2000 // physical path
  car.rpm = 2000        // published path to the same place
}
```

`car.rpm` does not name another declaration or another integer. It is a
published access path to `car.engine.rpm`. Both paths have the same storage,
identity, lifetime, qualifications, and access cost.

Composition offers three independent choices:

1. Should stored data names be available by a shorter path? Use `own`.
2. Should an outer value supply this member when that member type is already
   expected? Use `preferred`.
3. Should mechanically safe member behavior appear on the outer type? Use
   `expose`.

Each word can stand alone:

```zax
Assembly :: type {
  publicData own : PublicData
  engine preferred : Engine
  controls expose : Controls
}
```

`Assembly` publishes names from `publicData`, may project to `engine` in an
`Engine`-typed context, and exposes eligible `controls` behavior. None of those
choices silently enables either of the others. In particular, `engine` remains
available as a physically named member rather than publishing its data, and
`controls` behavior can be called through `Assembly` without publishing
`controls` data.

Any subset may be combined:

| Form | Selected conveniences |
| --- | --- |
| `member own : Type` | Stored instance-member names |
| `member preferred : Type` | Expected-type projection |
| `member expose : Type` | Mechanically eligible instance behavior |
| `member own preferred expose : Type` | All three |

When words are combined, they appear in the order `own preferred expose`.
Where this group sits among other declaration words is defined by
[canonical ordering](qualifiers.md#canonical-ordering).

A fourth choice is separate from all three. A member's type can list
declarations, called roles, for a containing type to supply. When you declare
the member with `fulfill`, the compiler requires the container to supply those
roles; see
[abstract roles and explicit fulfillment](#abstract-roles-and-explicit-fulfillment).

Examples below reuse short type names such as `Engine` and `Car` independently.
Each block supplies the declarations relevant to that example rather than
extending every earlier block.

These conveniences remain composition:

- the full path through the member, such as `car.engine.rpm`, always remains,
  subject to the member's visibility;
- published data creates no storage;
- generated behavior is statically selected forwarding, not virtual dispatch;
- expected-type projection is one-way and context-bounded;
- no form creates a class hierarchy, vtable, or hidden outer reference; and
- ambiguity is diagnosed rather than resolved by source order.

## Publishing stored data with `own`

### What is published

Bare `own` publishes the contained type's stored instance-member names:

```zax
Address :: type {
  city : String
  postalCode : String
}

Customer :: type {
  address own : Address
}

printDestination final : ()(customer : Customer readonly loan &) = {
  print(customer.city)
  print(customer.address.postalCode)
}
```

It does not publish:

- instance functions;
- operators;
- nested types;
- aliases;
- constants; or
- `once` declarations.

Behavior crosses a composition boundary only when the boundary explicitly uses
`expose` or the container declares a forwarding operation.

`own` is not a local-variable or flow-scope projection facility. The separate
`shadowable` word remains a one-level lexical-name permission and has no effect
on publication, precedence, or collisions. See
[declarations and bindings](declarations-and-bindings.md#shadowing).

### Direct names and collisions

A stored member declared directly in the container owns its short name:

```zax
Payload :: type {
  id : PayloadId
  bytes : Buffer
}

Envelope :: type {
  payload own : Payload
  id : EnvelopeId
}

inspect final : ()(envelope : Envelope readonly loan &) = {
  use(envelope.id)         // Envelope.id
  use(envelope.payload.id) // Payload.id
  use(envelope.bytes)      // Payload.bytes
}
```

The direct `Envelope.id` prevents publication of the short `payload.id` path.
It does not hide or alter the physical member.

Two owned paths publishing the same name make that short name ambiguous:

```zax
Reading :: type {
  value : Float
  timestamp : Integer
}

Sensor :: type {
  primary own : Reading
  backup own : Reading
}

inspect final : ()(sensor : Sensor readonly loan &) = {
  use(sensor.primary.value)
  use(sensor.backup.value)
  use(sensor.value) // error: two owned paths publish `value`
}
```

There is no first-declaration or shortest-path winner.

### Selecting and renaming data with `via`

A data `via` declaration creates a no-storage route to one exact stored path:

```zax
Sensor :: type {
  primary own : Reading
  backup own : Reading

  value via primary.value
  age via backup.timestamp
}

inspect final : ()(sensor : Sensor readonly loan &) = {
  use(sensor.value)             // primary.value
  use(sensor.age)               // backup.timestamp
  use(sensor.primary.timestamp) // physical path still available
}
```

The route may preserve the target name or give it a new name. It retains the
target place's type truth, qualification, lifetime, transfer stance, and access.
It cannot widen authority or create storage.

A direct `via` route owns its declared outer name just like a direct stored
member. It therefore selects that name over any automatically published short
path. Two direct routes, or a route and another direct declaration, cannot claim
the same outer name; that is a declaration error.

### Visibility of published names

`own` never publishes a `private` member of the contained type. Outside the
container, every other published name is as visible as the inner member is in
its own type: `rpm` is public in `Engine`, so `car.rpm` is public on `Car`.
Declaring `engine` as `own private` hides the path `car.engine.rpm` from
outside `Car`, but not the published `car.rpm`:

```zax
Engine :: type {
  rpm : Integer
  calibration private : Integer
}

Car :: type {
  engine own private : Engine
}

checkCar final : ()(car : Car readonly loan &) = {
  use(car.rpm)               // published, with rpm's own visibility
  use(car.engine.rpm)        // error: the path through engine is private
  use(car.calibration)       // error: a private member of Engine is never published
}
```

With `own private`, a type's author can present `Engine`'s members directly on
`Car` while hiding that `Car` stores an `Engine`. To hide both the published
names and the path, declare the member `private` without `own`.

`own`, `expose`, and `via` grant no friendship and no private access. A `via`
target must already be accessible from the declaration's context.

### Nested composition

Data publication follows owned data paths transitively:

```zax
Coordinates :: type {
  x : Float
  y : Float
}

Position :: type {
  coordinates own : Coordinates
}

Sprite :: type {
  position own : Position
}

moveToOrigin final : ()(sprite : Sprite mutable writable loan &) = {
  sprite.x = 0
  sprite.position.y = 0
  sprite.position.coordinates.x = 0
}
```

Every physical path survives. Collisions at any depth remain ambiguous.
Behavior is different: it crosses only boundaries that independently say
`expose`.

### Publication stops at semantic indirection

Recursive publication follows resident by-value containment. It does not
silently enter a pointer, reference, optional, variant, or another wrapper whose
payload has separate presence, selection, alias, or lifetime meaning.

```zax
Coordinates :: type {
  x : Float
  y : Float
}

Position :: type {
  coordinates : Coordinates * last = @
}

Sprite :: type {
  position own : Position
}

draw final : ()(sprite : Sprite readonly loan &) = {
  use(sprite.coordinates) // published path to the stored pointer
  use(sprite.x)           // error: publication does not enter the pointee

  if !sprite.position.coordinates
    return

  use(sprite.position.coordinates.x) // presence and dereference stay explicit
}
```

`Sprite.position` is resident, so `own` publishes its stored `coordinates`
member. That member's value is a pointer. The allocated `Coordinates` is not
resident inside either `Position` or `Sprite`, even when `@` allocated it during
initialization. Consequently, `own` does not manufacture `sprite.x`, and
ordinary outer casting cannot travel from the pointee back to the object that
stores its pointer.

The same principle applies to the other modifiers. `preferred` selects the
declared member value when that exact value type is expected. `expose` considers
behavior of the declared pointer, optional, variant, or wrapper value; it does
not synthesize delegation to a present or selected payload. A future indirect
delegation feature would need to expose its presence, aliasing, lifetime, and
runtime costs explicitly rather than weakening this boundary.

The complete managed-alternative boundary is taught by
[Zax variants](variants.md#composition-stops-at-the-variant-wrapper). An
unmanaged union is likewise one complete stored union value; composition does
not publish or select one of its offset-zero lenses. See
[Zax unions](unions.md#composition-and-foreign-layout-boundaries).

### Construction remains whole-member construction

Published fields are not flattened into the container's construction shape:

```zax
AnimalData :: type {
  animal : String = "bear"
}

Container :: type {
  data own : AnimalData
}

container : Container = [{
  .animal = "mouse"
  // error: `animal` is a published path, not a direct Container member
}]
```

The container can supply constructor arguments or a complete value for its
direct `data` member:

```zax
container : Container = [{
  .data = makeMouseData()
}]
```

The `.data` entry suppresses default initialization for that direct member.
`makeMouseData()` is evaluated in packet order, and its result constructs
`data` once when member-order construction reaches that place. This is not
default construction followed by assignment. Selected member initialization
finishes before the enclosing constructor body begins.

It cannot initialize `data.animal` as though `animal` were declared directly in
`Container`. The `AnimalData` value must be established by its own selected
constructor. A constructor body that also calls `_.data.+++()` conflicts with
the packet entry because both request construction of the same place:

```zax
Container :: type {
  data own : AnimalData

  +++ final : ()(data : AnimalData) = [{
    .data = data
  }] {
    _.data.+++() // error: `.data = data` already constructs this member
  }
}
```

Construction packets, constructors, replacement, and destruction continue to
target the physical stored shape described by
[construction and destruction](construction-and-destruction.md).

### Structural mapping may use place-preserving paths

Publication and routing do not change stored shape, but explicit structural
mapping may use their accessible data paths.

An `own`-published path or place-preserving data `via` route may be:

- a source for decomposition, reshape, transformation, or a compatibility
  anchor;
- a destination for explicit reshape or existing-value transformation; or
- a new-value transformation designator when construction can establish the
  complete underlying physical member and every enclosing lifetime.

Every alternate path canonicalizes to its resident physical place before
one-to-one consumption is tracked. Two names for one place do not create two
source values. Ordinary direct-name precedence, route precedence, ambiguity,
privacy, and complete-path visibility continue to apply.

Named recomposition and ordinary construction packets remain narrower: they
target physical construction shape and do not flatten through an `own` or
data-`via` path. `preferred`, callable `via`, `expose`, abstract metadata, and
generated behavior are not resident data paths.

Name-aware compatibility still compares physical declaration names. A renamed
route can aid transformation but cannot manufacture equal shape. Complete
behavior is defined by
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#composition-paths-can-map-without-becoming-shape).

## Expected-type projection with `preferred`

`preferred` lets an outer value supply one member when a destination type is
already known:

```zax
Car :: type {
  engine preferred : Engine
  wheels : Integer
}

tune final : ()(target : Engine readonly loan &) = {
}

service final : ()() = {
  car : Car

  tune(car)        // projects car.engine
  tune(car.engine) // explicit path remains available
}
```

Preferred projection participates in:

- call-input binding;
- explicitly typed initialization; and
- other typed binding where the destination is already established.

It does not perform open-ended member, receiver, or operator discovery. The
direction is outer to member only. An exact type match beats projection.

A reference projection preserves the physical member path, lifetime, and
qualifications. A by-value projection constructs only the selected member value
under the applicable stance rather than pretending the outer value and member
are identical.

`own` and `preferred` can therefore select different aspects of the same
physical relationship:

```zax
PublishedCar :: type {
  engine own : Engine
}

ProjectedCar :: type {
  engine preferred : Engine
}

compare final : ()(
  published : PublishedCar readonly loan &,
  projected : ProjectedCar readonly loan &
) = {
  use(published.rpm) // data publication
  tune(published)    // error: `own` creates no Engine projection

  use(projected.rpm) // error: `preferred` publishes no data
  tune(projected)    // projects projected.engine
}
```

### More than one preferred member

Several preferred members with different target types are legal:

```zax
Rig :: type {
  engine preferred : Engine
  radio preferred : Radio
}

configure final : ()(target : Engine readonly loan &) = {
}

configure final : ()(target : Radio readonly loan &) = {
}

configureRig final : ()(rig : Rig readonly loan &) = {
  configure(rig)        // error: both projected overloads are viable
  configure(rig.engine) // explicit path resolves the choice
}
```

Qualification-distinct routes to the same base type may also coexist. Ordinary
viability and partial-order comparison can select one when its complete
capabilities uniquely fit. Cross-axis or nondominated overlap remains a
use-site ambiguity; projection introduces no scoring system.

```zax
BufferViews :: type {
  snapshot preferred : Buffer immutable
  working preferred : Buffer mutable
}

archive final : ()(input : Buffer immutable loan &) = {
}

edit final : ()(input : Buffer mutable writable loan &) = {
}

useViews final : ()(views : BufferViews mutable writable loan &) = {
  archive(views) // selects snapshot
  edit(views)    // selects working
}
```

The routes are distinguishable because the expected complete types require
different capabilities. If two routes remain equally viable after ordinary
qualification comparison, the use is ambiguous.

Two direct preferred routes with the same normalized type and same complete
defaulted shape are indistinguishable. They are rejected when the containing
type completes rather than waiting for a use:

```zax
TwinBuffer :: type {
  first preferred : Buffer
  second preferred : Buffer
  // error: indistinguishable direct preferred projections
}
```

Transparent aliases do not make the routes distinct.

### Nested and operator projection

Every boundary in a nested projected route must independently use `preferred`.
Converging nested routes remain ambiguous; path length and declaration order do
not rank them.

```zax
Car :: type {
  engine preferred : Engine
}

FleetEntry :: type {
  car preferred : Car
}

tuneEntry final : ()(entry : FleetEntry readonly loan &) = {
  tune(entry) // FleetEntry -> Car -> Engine
}
```

Removing `preferred` from either `FleetEntry.car` or `Car.engine` makes that
projected call unavailable. An `own` on either boundary may shorten a data path,
but it does not repair the missing expected-type route.

Operator discovery completes before preferred projection participates. Once a
discovered candidate provides an expected operand type, the operand may project
through a preferred member. `preferred` never:

- discovers an operator through the outer receiver;
- widens a candidate tree;
- swaps operands;
- rescans source; or
- beats a direct operand match.

A generic parameter is worked out from the argument's own type, never through a
preferred member; see
[working out from arguments](generics.md#working-out-from-arguments).
Structural matching likewise does not acquire targets from preferred routes;
any future integration must begin with an independently established expected
type or shape.

## Exposing behavior

`expose` asks the compiler to generate thin forwarding for mechanically eligible
instance functions and operators:

```zax
Engine :: type {
  start final : ()() = {
  }

  isRunning final : (result : Boolean)() readonly = {
  }
}

Car :: type {
  engine expose : Engine
}

drive final : ()(car : Car mutable writable loan &) = {
  car.start()
  if car.isRunning()
    travel(car)
}
```

The visible calls belong to `Car`'s surface. Their implementations forward to
`car.engine`. A compiler may optimize a trivial wrapper away, but the language
does not promise one backend representation or zero pointer adjustment.
`car.rpm` remains unavailable because `expose` does not publish data.

### Mechanical eligibility

Automatic exposure is intentionally narrower than arbitrary handwritten
wrapping:

| Contained operation | Automatic exposure |
| --- | --- |
| Resultless instance function or operator | Eligible when inputs map unambiguously |
| Result in an orthogonal domain, such as `Boolean` | Eligible; result passes through unchanged |
| Contained value, reference, or pointer result | Eligible when the exact contained result type passes through unchanged |
| Receiver reference result explicitly declared `self` | Eligible; receiver origin is proved |
| Mapping a copied contained result to a complete outer value | Ineligible; the outer's remaining state cannot be invented |
| Constructor, replacement constructor, destructor, generated copy, or generated assignment | Ineligible; lifecycle targets the physical stored shape |
| Mapping requiring a checked or claimed outer cast | Omitted |
| Ambiguous input, result, qualification, or provenance mapping | Omitted |

Exposure cannot strengthen or launder:

- visibility;
- access capability;
- place or referent qualifications;
- transfer stance;
- result provenance; or
- lifetime.

Automatic exposure also keeps by-copy input types unchanged. An `Engine`
parameter does not silently become a `Car` parameter merely because the
operation is exposed. Representation-trivial identity exposure is the one case
that may additionally substitute by-value inputs, and by-value results of the
contained type, with the outer identity type; see
[identity exposure](#identity-exposure).

Unchanged contained results are useful and do not require an outer cast:

```zax
Engine :: type {
  snapshot final : (result : Engine)() copy = {
    return _ as copy
  }

  selected final : (result : Engine loan &)() = {
    return locateSelectedEngine()
  }

  selectedPointer final : (result : Engine loan *)() = {
    return locateSelectedEnginePointer()
  }

  tune final : (result self # : Engine &)() = {
    calibrate(_)
    return _
  }
}

Car :: type {
  engine expose : Engine
  wheels : Integer
}

inspectResults final : ()(car : Car mutable writable loan &) = {
  snapshot : Engine = car.snapshot()
  selected : Engine & = car.selected()
  selectedPointer : Engine * = car.selectedPointer()
  sameCar : Car & = car.tune()
}
```

The first three wrappers return exactly the contained operation's declared
result type. The `Engine` copy does not become a `Car`; no value exists for
`wheels`. The ordinary `Engine &` and `Engine *` also stay ordinary contained
results even if they happen to refer to a resident engine.

`tune` is different. Its verified reference `self` contract proves that the
result is exactly the receiver used for that invocation. The wrapper may
therefore return the original `Car` receiver. This narrow proof-backed
substitution does not authorize checked or claimed outer casting for other
results.

Passing through safe unchanged results removes the need for broad
`expose everything` or `expose copy` modes. It does not authorize wrappers that
invent missing outer state, add copies, or assert provenance.

Callable viability, overload comparison, and visible-prototype adaptation are
defined by [function invocation](function-invocation.md). Operator discovery
and selection are defined by [operators](operators.md).

### The `self` result contract

`self` on a reference result means that every `return` hands back exactly the
receiver `_`:

```zax
Engine :: type {
  tune final : (
    result self : Engine &
  )(profile : Profile readonly loan &) = {
    apply(_, profile)
    return _
  }
}
```

The compiler verifies the contract. It is never inferred into a public
declaration, and it never applies to a copied result. Because `tune` provably
returns its own receiver, an exposed wrapper on `Car` can return the `Car` it
was called on, exactly as the caller wrote it, without a runtime outer cast.
How a `self` result carries the caller's stance and qualifiers is explained in
[function invocation](function-invocation.md#receiver-origin-self-results).

Reference origin and escape remain governed by
[lifetimes and references](lifetimes-and-references.md#returned-references).
When a true provenance fact cannot be proved, only a localized
`safe<exact-origin>` claim can accept that responsibility.

### Direct declarations, ambiguity, and `once`

A direct outer declaration with an exact generated shape wins over exposure.
It is ordinary container behavior, not an override relationship. This includes
a direct declaration written `= forbidden`: its exact shape remains unavailable
rather than falling through to an exposed implementation. Use `= existing`,
`via`, or a body when the direct declaration should supply behavior.

Equal generated mappings and ordinary overload sets never use declaration or
generation order as a tiebreaker. An unresolved best set is an ambiguity error.

A `once` function is never exposed automatically. Its receiverless type-call
mode lends the type's pinned Nothing instance while its instance-call mode uses
the actual receiver source, so one automatic wrapper cannot preserve both
meanings. A programmer may deliberately provide a mode-specific `via`, select a
unique existing mapping, or write a
wrapper body.

Complete receiverless and Nothing-instance behavior is defined by
[Zax Nothing instances](nothing-instances.md#receiverless-and-instance-calls).

Lifecycle operations are also excluded. `expose`, `via`, and `= existing`
cannot turn a member constructor, replacement constructor, destructor,
generated `copy`, or generated assignment family into container lifecycle.
Container lifecycle targets the physical stored shape. A container lifecycle
body may invoke member lifecycle explicitly when its ordinary lifecycle
authority permits.

## Explicit behavior routing and filtering

### `via` selects one target

A function or operator `via` declaration names the exact route it adapts:

```zax
Car :: type {
  engine : Engine

  start final : ()() = via engine.start
  ignite final : ()() = via Car.engine.start
}
```

The relative path is ordinary inside the type. A full type-qualified path is
also available. There is no `_.engine.start` selector form.

Unlike a plain compatible visible prototype, `via` may generate a thin adapter
that performs fixed-offset receiver adjustment and mechanically permitted input
projection. It cannot invent policy, construction, conversion, capability, or
provenance. A written wrapper body is required when those decisions are needed.

The data form `name via member.path` is a no-storage declaration. The callable
form keeps a complete visible prototype and uses `= via member.operation` as
its definition.

An operator target repeats the operator's structured name:

```zax
PoweredCar :: type {
  engine : Engine

  operator binary '+' final : (
    result : Power
  )(
    rhs : Fuel
  ) readonly =
    via engine.operator binary '+'
}
```

The visible prototype selects one operation in that family. Zax does not add a
punctuation-only selector or a separate overload identifier.

Singular `via` must obtain one source operation and one complete mapping. If
permitted adaptation leaves several source overloads viable, the declaration is
ambiguous. An exact private helper can make the intended source prototype
explicit:

```zax
StartRequest :: type {
  fuel preferred : Fuel
  code preferred : IgnitionCode
}

Engine :: type {
  start final : ()(fuel : Fuel readonly loan &) = {
  }

  start final : ()(code : IgnitionCode readonly loan &) = {
  }
}

AmbiguousCar :: type {
  engine : Engine

  start final : ()(request : StartRequest readonly loan &) =
    via engine.start // error: either preferred route could fit an overload
}

Car :: type {
  engine : Engine

  startExact private final : ()(fuel : Fuel readonly loan &) =
    via engine.start

  start final : ()(request : StartRequest readonly loan &) =
    via startExact
}
```

The helper's exact `Fuel` prototype selects one `engine.start`. The public
declaration then targets that helper and projects `request` only through
`StartRequest.fuel`. This is legal for the same reason a public written body may
call an accessible private helper: the public declaration is a new API surface,
not publication of the helper. The rule does not let `own`, automatic `expose`,
or data `via` publish private data or behavior.

### `= existing` selects a unique mapping

`= existing` may locate one unique mechanically compatible existing operation
and one unique complete mapping through the permitted member surfaces. Unlike
`via`, it does not name the intended target; failure to find one unique mapping
is an error.

```zax
Engine :: type {
  stop final : ()() = {
  }
}

Car :: type {
  engine expose : Engine

  stop final : ()() = existing
}
```

No match or several matches is an error. Source order and overload ranking do
not guess which relationship the declaration meant.

### Adopting a callable family

The singular forms above select one operation. Their `family` counterparts
deliberately adopt a complete source callable family:

```zax
Engine :: type {
  reset final : ()() = {
  }

  reset final : ()(profile : Profile readonly loan &) = {
  }
}

Controls :: type {
  engine expose : Engine

  reset final : ()() = existing family
}

RenamedControls :: type {
  engine : Engine

  restart final : ()() = via family engine.reset
}
```

`= existing family` must discover one unique source family from the exact
written anchor. `= via family` names that family and may give it another outer
name. Operator families use the same structured target:

```zax
PoweredCar :: type {
  engine : Engine

  operator binary '+' final : (
    result : Power
  )(
    rhs : Fuel
  ) readonly =
    via family engine.operator binary '+'
}
```

The written prototype is an exact anchor, not a wildcard. After it identifies a
family, each source member must independently obtain one mechanical outer
mapping. A conversion or other one-off adaptation that made the anchor viable
does not become a family-wide rule.

Family adoption is intentionally evolution-sensitive. If a later source
overload cannot map uniquely, the outer family becomes an error; that overload
is not silently omitted. Selecting only one singular operation avoids taking on
that source-family compatibility commitment.

### Fencing generated behavior

An exact fence permanently blocks one generated signature:

```zax
Car :: type {
  engine expose : Engine

  start final : ()() = forbidden
}
```

Generation and compatibility fallback cannot restore that signature.

`= forbidden family` blocks the complete outer callable family:

```zax
Engine :: type {
  reset final : ()() = {
  }

  reset final : ()(profile : Profile readonly loan &) = {
  }
}

Car :: type {
  engine expose : Engine

  reset final : ()() = forbidden family
}
```

The complete written prototype is an exact anchor for the outer name or
structured operator form. `family` broadens the prohibition to every generated,
exposed, adopted, or later direct signature in that outer family, regardless of
which contained source could have supplied it. A later direct `reset`
declaration therefore conflicts with the fence rather than bypassing it.

This is an outer-surface name fence, not an originating-family filter. A
same-spelled callable does not escape because it came from another member, and
no unrelated differently named family is affected. The fence introduces no
wildcard prototype, callable, or runtime state.

## Forwarding values, stances, and results

Automatic exposure does not rewrite contained by-copy inputs. Explicit `via` or
`= existing` declarations may instead present an outer by-value parameter and
project one member declared `preferred` to the selected contained input:

```zax
Fuel :: type {
  refill final : ()(source : Fuel mutable writable move &) = {
  }
}

Tank :: type {
  fuel preferred : Fuel
  shell : Shell

  refill final : ()(source : Tank) = via fuel.refill
  // source is built as a complete Tank. The wrapper passes source.fuel on
  // with last, then destroys what is left of source.
}
```

The wrapper's `source` is an ordinary by-value parameter, so it is built the
same way as any other. The stance the caller writes chooses which `Tank`
constructor builds `source`. A `via` stance on `source` decides which calls
can choose this wrapper: if `source` were declared `via move`, a call would
have to write `as move` or `as last`.

Once `source` exists, the wrapper passes `source.fuel` to `fuel.refill`. It can
find `source.fuel` automatically only because `fuel` is marked `preferred`;
`own` alone does not let the wrapper pick a member for you. A hand-written body
can name `source.fuel` directly and does not need `preferred`.

The generated wrapper writes a stance when it passes the member on, just as a
hand-written body would. Which stance it writes depends on how the outer
parameter is declared:

| Outer parameter | Stance the wrapper writes for the member |
| --- | --- |
| By value, with any stance except `deep` | `last` |
| By value, declared `deep` | `deep` |
| By reference | the stance the outer reference parameter declares, for example `move` for `source : Tank mutable writable move &` |

A by-value `source` belongs to the wrapper and is destroyed when the wrapper
returns, so taking its member with `last` cannot affect the caller. A
reference `source` refers to the caller's own `Tank`, so the wrapper passes the
member on with exactly the stance the caller had to write to call it.

For `Tank` above, the generated body behaves like
`_.fuel.refill(source.fuel as last)`.

The stance the wrapper writes still follows ordinary
[fallback](transfer-stances.md#fallback): if `Fuel` has no `last` or `move`,
`refill` receives a copy. When the wrapper returns, it destroys what is left
of `source`, including the finished `fuel`. So a call with no stance copies
the whole `Tank` to build `source`, and if the member's operation takes its
input by value, `fuel` may be copied again; composition does not make
forwarding free. If the type's destructor cannot cope with a finished member,
the wrapper cannot be generated, and the type must write its body by hand.

For results:

- orthogonal results pass through unchanged;
- a declared `self` result may map to the outer receiver;
- a contained value, reference, or pointer may pass through with its exact
  declared result type;
- a copied contained result cannot become a complete outer value;
- an explicit `via` may retain the contained result type when its visible
  prototype declares that type;
- `tracked via` may explicitly produce an optional outer result through checked
  outer casting;
- ordinary `via` may produce a non-optional outer result when the selected
  contract proves its origin; and
- an unproved non-optional outer remapping writes ordinary `via` inside a
  localized `safe<exact-origin>{...}` claim.

The last form is a provenance claim, not an intent acknowledgement.

For example, suppose `Engine.selectedPeer()` returns an `Engine loan &` whose
container relationship is not its invocation receiver:

```zax
Engine :: type outer tracked {
  selectedPeer final : (result : Engine loan &)() = {
    return locatePeer(_)
  }
}

Car :: type {
  engine own : Engine

  checkedPeerOwner final : (result : Car loan & ?)() =
    tracked via engine.selectedPeer

  safe<exact-origin>{
    claimedPeerOwner final : (result : Car loan &)() =
      via engine.selectedPeer
  }
}
```

The `tracked via` declaration visibly selects checked immediate outer casting
and therefore keeps an optional result. The non-optional declaration inside
`safe<exact-origin>{...}` instead vouches that the returned engine really
resides at `Car.engine`; a false claim has undefined consequences. When the
selected language contract proves that result origin, ordinary unmarked `via`
supplies the non-optional form without tracking or a claim, and the claim
becomes redundant. Deliberately retaining `tracked via` under that proof
requires `intent<redundant-outer-tracking>`.

## Abstract roles and explicit fulfillment

A type can list declarations for a containing type to supply. Each item in
that list is an **abstract role**. A containing type supplies the roles only
when you declare the member with `fulfill`, which makes that member a
**fulfill member**; you then write a declaration in the container that
fulfills each required role:

```zax
WindowParts :: type {
  frame : Rect
  onClose abstract : ()()
  title abstract : String
}

Dialog :: type {
  window fulfill : WindowParts           // Dialog must now supply onClose and title

  onClose final fulfill window : ()() = { // short form: this declaration has the role's name
  }

  heading fulfill window.title : String  // long form: heading fulfills window.title
}
```

`window fulfill : WindowParts` stores a `WindowParts` in `Dialog`, like any
member, and requires `Dialog` to fulfill `WindowParts`'s roles.

Roles on a type are a compile-time checklist. Several containers can share
one type such as `WindowParts`, and every container that declares a fulfill
member of `WindowParts` must fulfill the same required roles, with matching
types. The
checklist costs nothing at run time.

### A type never uses its own roles

`WindowParts`'s own functions never call `onClose` or read `title`. The roles
only describe what a fulfilling container must supply. So you can still use
`WindowParts` on its own, or store it in a member declared without `fulfill`:

```zax
Preview :: type {
  window : WindowParts                     // not a fulfill member: Preview supplies no roles

  onClose final fulfill window : ()() = {  // error: window is not a fulfill member
  }
}

showPreview final : ()() = {
  parts : WindowParts                      // a local is never a fulfill member
}
```

Only a member can be a fulfill member: a member of a type, of a contract, or
one that a partial adds. A local, a parameter, or a result cannot be one,
because no containing declaration exists to fulfill the roles.

When a type's own functions need to call the roles the type declares, declare
it with `contract` instead of `type`. On a contract fulfill member you also
write `static` or `dynamic`, as in `naming static fulfill : Labelled`. With
`static`, the compiler builds a copy of the contract's functions for each
container type; with `dynamic`, it builds one shared copy that finds the
container's fulfillments through a table. Two kinds of contract fulfill member
use an outer contract's dispatch instead and write neither word: a contract
member inside another contract, and a member that fulfills a contract's role
whose type is itself a contract. See [Zax contracts](contracts.md).

`fulfill` is independent of `own`, `preferred`, and `expose`. In
`window own fulfill : WindowParts`, `own` publishes `frame` and `fulfill`
makes `Dialog` supply the roles. Either word works without the other.

### What a role creates

A role on a type exists only for compile-time checking. When a container
declares a fulfill member of the type, the type's roles create:

- no storage;
- no implementation;
- no function the type can call;
- no vtable or ABI entry;
- no hidden reference to the container; and
- no way for the type's functions to call the container.

Two other features do let code call roles. A
[hook point](#hook-points-for-partials) lets a type call roles that the type's
partials fulfill. A [contract](contracts.md) lets the contract's functions call
the contract's roles, through static or dynamic dispatch.

Inside a role on a type, `outer` stands for the type of the container that
fulfills the role. The compiler replaces `outer` with that container's type;
`outer` adds no generic parameter and stores no reference:

```zax
WindowParts :: type {
  handle abstract : (result self : outer &)()      // outer means the fulfilling container's type
}

Dialog :: type {
  window fulfill : WindowParts

  handle final fulfill window : (result self : Dialog &)() = {   // outer became Dialog
    return _
  }
}
```

A contract's roles cannot use `outer`, because one compiled copy of a
contract's functions may serve containers of different types.

### Writing a fulfillment

Each fulfilling declaration writes `fulfill` followed by what it fulfills. The
examples use `Dialog`'s fulfill member `window` from above, whose type
`WindowParts` has the roles `onClose` and `title`:

- **Short form:** `onClose final fulfill window` names only the member. It
  fulfills the role that has the declaration's own name, `window.onClose`.
- **Long form:** `heading fulfill window.title` names the role's full path.
- **A list** fulfills several roles with matching types in one declaration:

```zax
StartParts :: type {
  start abstract : ()()
}

Service :: type {
  primary fulfill : StartParts
  backup fulfill : StartParts

  start final fulfill primary, backup : ()() = {   // fulfills primary.start and backup.start
  }
}
```

A role is identified by its path through the fulfill member, so
`primary.start` and `backup.start` are separate roles even though both come
from `StartParts`. To fulfill both with one declaration, list both paths;
otherwise write a separate declaration for each. Two roles whose types differ
cannot share one declaration. A path that does not name a role of a fulfill
member is an error:

```zax
Service :: type {
  primary fulfill : StartParts

  stop final fulfill primary : ()() = {   // error: StartParts has no role named stop
  }
}
```

A declaration that has the same name as a role fulfills that role only when
you write `fulfill` on it. Suppose `Dialog` also has an ordinary
`status : String` member, and a library later adds a `status` role to
`WindowParts`. The `status` member does not quietly become the role's
fulfillment; the compiler reports `window.status` as unfulfilled until you add
`fulfill window` to `status` or write another fulfillment.

The path after `fulfill` ends either at a fulfill member, as `window` does,
which selects the short form, or at a role, as `window.title` does, which
selects the long form. A type cannot give a member and a role the same name,
so the compiler can always tell which form you wrote by looking up the last
name in the path.

`fulfill` comes after every other declaration word. If `:` follows `fulfill`
directly, the member is a fulfill member. If paths follow `fulfill`, the
declaration fulfills those roles, and then ends with `:` and a type, or with
`via` and a target for a
[routed value fulfillment](#compatibility-and-routed-value-fulfillment):

```zax
Dialog :: type {
  window private fulfill : WindowParts             // a fulfill member

  onClose private final fulfill window : ()() = {  // fulfills window.onClose
  }

  heading fulfill window.title : String            // fulfills window.title
}
```

Because `fulfill` comes after the other words, a name right after `fulfill`,
even one spelled like `final`, is always the start of a path, never a
qualifier. The complete order of declaration words is defined by
[canonical ordering](qualifiers.md#canonical-ordering).

A fulfill member may be private, as `window` is above. The container can still
see and fulfill the roles of `window`'s type, and you choose the visibility of
each fulfilling declaration separately:

```zax
ServiceParts :: type {
  start abstract : ()()
}

Service :: type {
  parts private fulfill : ServiceParts

  start final fulfill parts : ()() = {    // public, although parts is private
  }
}
```

A role is a requirement, not a stored declaration, so you cannot write
`final` or `varying` before its colon. A role cannot be `private` either,
because every container that fulfills it must be able to see it. Before the
colon, a role carries only `abstract`, plus `optional` and `relaxed` (both
described below), and `fulfill` when a contract uses the role to [pass an inner contract's role to its container](contracts.md#contracts-inside-contracts).
Qualifiers written after the colon are part of the requirement, and a
fulfillment must match them (see
[type-side truth versus declaration-side permission](qualifiers.md#type-side-truth-versus-declaration-side-permission)):

```zax
Parts :: type {
  title abstract final : String      // error: final before the colon is not allowed on a role
  hidden private abstract : String   // error: a role cannot be private
  label abstract : String final      // fine: the fulfillment must be a final String
}
```

### Optional roles verify without requiring

An optional role may be left unfulfilled. If a container does fulfill it, the
compiler checks that fulfillment like any other:

```zax
TelemetryParts :: type {
  report abstract optional : ()(event : Event readonly loan &)
}

SilentService :: type {
  telemetry private fulfill : TelemetryParts
  // No report fulfillment is required.
}

ObservedService :: type {
  telemetry private fulfill : TelemetryParts

  report final fulfill telemetry : ()(event : Event readonly loan &) = {
  }
}
```

On a type, `optional` changes only how many fulfillments are allowed: none or
one for `abstract optional`, or any number for `abstract optional relaxed`. It adds no default body, storage, or way for the type to ask
whether the role was fulfilled. A fulfillment that is written is checked like
any other: its path, whether it is a value or a function, its type and
qualifiers, and any `self` result requirement. A contract can
test its optional roles; see
[optional and relaxed roles](contracts.md#optional-and-relaxed-roles).

### `final` fulfillment of a callable role

A callable role on a type accepts either a fixed `final` function or a
replaceable `varying` function slot. `start final fulfill parts` in `Service`
above is a fixed function; a `varying` fulfillment instead creates a
replaceable function slot in each instance. A role on a type cannot require
one or the other. A [contract](contracts.md#fulfilling-a-contract) is
different: its callable roles must be fulfilled by `final` functions, because
the contract's own functions call them.

Words written after a role's parameter list qualify the receiver `_`, as they
do on any function, so they do not say whether the fulfillment is fixed. A role
that writes `final` there requires a fulfillment whose receiver is a final
place:

```zax
StartParts :: type {
  start abstract : ()() readonly final        // the receiver must be readonly and final
}

MyStarter :: type {
  parts fulfill : StartParts

  begin final fulfill parts.start : ()() readonly final = {   // fine: a fixed function with that receiver
  }
}
```

For a value role, `final` after the type is about the place itself:
`label abstract : String final` must be fulfilled by a `final` `String`.

### Leaving defaulted qualifier axes open

Omitting a qualifier normally selects its default; see
[defaults and resolution](qualifiers.md#defaults-and-resolution). An ordinary
role uses those defaults, so it requires one exact set of qualifiers.
`abstract relaxed` instead leaves the omitted qualifiers open, so a container
can supply one or more fulfillments that differ only in those qualifiers:

```zax
ObserverParts :: type {
  observeExact abstract : ()()
  observe abstract relaxed : ()()
}

Observer :: type {
  parts private fulfill : ObserverParts

  observeExact final fulfill parts : ()() = {                             // uses the default receiver qualifiers
  }

  observeReadonly final fulfill parts.observe : ()() readonly = {          // one version of observe
  }

  observeWritable final fulfill parts.observe : ()() mutable writable = {  // another version of observe
  }
}
```

`parts.observeExact` has one fulfillment, with the default receiver
qualifiers. `parts.observe` has two, one `readonly` and one
`mutable writable`. Each declaration names `parts.observe` and stands on its
own; the two do not merge into one function.

Relaxation covers only omitted qualifiers in one place. For a function role,
that place is the receiver, the qualifiers written after the parameter list.
For a value role, such as `label abstract relaxed : String`, it is the
qualifiers on the value itself, not on anything a pointer or reference inside
it refers to. A qualifier written on the role is still required. Relaxation
never changes parameter or result types, and never loosens:

- the base type;
- the number or names of parameters;
- pointer or reference levels;
- transfer stance; or
- a `self` result requirement.

Two fulfillments of a relaxed role that end up with the same qualifiers, once
aliases are expanded and defaults are filled in, are an error; for example,
`()()` and `()() mutable writable` are the same. A role without `relaxed`
accepts at most one fulfillment, even when two fulfillments would differ in
qualifiers.

Optionality and relaxation are independent:

| Role form | Allowed number of fulfillments |
| --- | --- |
| `abstract` | Exactly one |
| `abstract relaxed` | One or more, each with different qualifiers |
| `abstract optional` | Zero or one |
| `abstract optional relaxed` | Zero or more, each with different qualifiers |

Write these words in the order `abstract optional relaxed`; the compiler
rejects any other order. `optional` does not make the role's value optional,
and does not relax any qualifier.

### Roles whose type has roles

A value role's type can have roles of its own. When a container fulfills the
value role with its own member, the container must also fulfill the required
roles of the value's type. (Routing the value role with `via` to a member that
already fulfills those roles is covered in
[compatibility and routed value fulfillment](#compatibility-and-routed-value-fulfillment).)

```zax
FrameParts :: type {
  bounds : Rect
  onResize abstract : ()()
}

WindowParts :: type {
  frame abstract : FrameParts
  onClose abstract : ()()
}

Dialog :: type {
  window fulfill : WindowParts

  frame fulfill window : FrameParts               // fulfills window.frame, and frame is a fulfill member of FrameParts
  onResize final fulfill frame : ()() = {         // fulfills frame.onResize
  }
  onClose final fulfill window : ()() = {
  }
}
```

`frame` is a member of `Dialog`, so the path to `FrameParts`'s role goes
through `frame`: write `frame` (the short form, as above) or `frame.onResize`,
not `window.frame.onResize`.

When a value role's type is a contract rather than a type, the member that
fulfills that role also needs a dispatch. When the role belongs to a type, as
`frame` belongs to `WindowParts`, write `static` or `dynamic` on the fulfilling
member, as in `frame static fulfill window : FrameContract`. When the role
belongs to a contract, the fulfilling member uses the dispatch chosen for that
contract and writes neither word; see
[a contract role whose type is a contract](contracts.md#a-contract-role-whose-type-is-a-contract).

A container cannot fulfill such a value role while ignoring the value type's
roles. So when a role's author only needs data, the role should ask for a type
that has no roles. In this example, `GalleryParts` asks for a `Thumbnail` but
only needs its pixels, so every container must fulfill `onClick` anyway:

```zax
Thumbnail :: type {
  pixels : Image
  onClick abstract : ()()
}

GalleryParts :: type {
  cover abstract : Thumbnail        // asking for an Image instead would avoid onClick
}

Gallery :: type {
  gallery fulfill : GalleryParts

  cover fulfill gallery : Thumbnail
  onClick final fulfill cover : ()() = {   // required, even though Gallery never needs it
  }
}
```

### Compatibility and routed value fulfillment

A fulfilling declaration must match the role's type or function signature,
under the ordinary rules for compatible prototypes in
[function invocation](function-invocation.md). Aliases are expanded before
matching. The compiler never makes a mismatch fit by:

- calling a constructor or a conversion;
- projecting through a `preferred` member;
- widening access or mutability, such as turning `readonly` into `writable`;
- performing an outer cast (see [outer casting](#outer-casting-to-an-immediate-container)); or
- creating a temporary value.

A value role can also be fulfilled without adding storage, by routing it with
[`via`](#selecting-and-renaming-data-with-via) to a member stored inside
another member of the container:

```zax
PipelineParts :: type {
  buffer abstract : Buffer
  flush abstract : ()()
}

BufferedPipeline :: type {
  buffer : Buffer

  flush final : ()() = {
  }
}

Pipeline :: type {
  parts fulfill : PipelineParts
  implementation : BufferedPipeline

  buffer fulfill parts via implementation.buffer                 // uses implementation.buffer; no new storage
  flush final fulfill parts : ()() = via implementation.flush    // forwards to implementation.flush
}
```

A routed value fulfillment must:

- be declared directly in the container;
- name the role with `fulfill`;
- lead at compile time to one accessible stored member, without passing
  through a pointer, reference, optional, or variant;
- keep the target's exact type, qualifiers, and lifetime, without widening
  access or reaching a `private` member of another type;
- need no construction, copy, conversion, `preferred` projection, outer cast,
  or temporary value; and
- not route back to itself through other routes.

The target may be nested, as in `implementation.inner.buffer`. A short name
that `own` publishes never fulfills a role by itself: even if `Pipeline`
declared `implementation own : BufferedPipeline`, you would still write
`buffer fulfill parts via implementation.buffer`.

The next example keeps `PipelineParts` and `BufferedPipeline` from above, and
gives `Buffer` a role of its own. Who fulfills that role depends on how
`BufferedPipeline` declares `buffer`:

```zax
Buffer :: type {
  bytes : Byte[256]
  onFull abstract : ()()
}

Pipeline :: type {
  parts fulfill : PipelineParts
  implementation : BufferedPipeline      // BufferedPipeline declares buffer : Buffer, not a fulfill member

  buffer fulfill parts via implementation.buffer
  onFull final fulfill buffer : ()() = {  // so Pipeline fulfills onFull, through the route name buffer
  }
  flush final fulfill parts : ()() = via implementation.flush
}
```

- When the stored member is not a fulfill member, as `BufferedPipeline`'s
  `buffer` is not, the routing container fulfills `Buffer`'s roles through the
  route's name. How deeply the stored member is nested does not matter,
  because `Buffer`'s own functions never call its roles.
- When the stored member is already a fulfill member, for example if
  `BufferedPipeline` declared `buffer fulfill : Buffer` and fulfilled `onFull`
  itself, the routing container uses those fulfillments. Fulfilling
  `buffer.onFull` again in `Pipeline` is an error, because one stored value
  never has two fulfillments of the same role.

A contract member is always a fulfill member, so routing to a stored contract
member uses the fulfillments of the container that stores it. When the route
fulfills a contract's role, the stored member's dispatch must also match; see
[a contract role whose type is a contract](contracts.md#a-contract-role-whose-type-is-a-contract).

### Hook points for partials

A [partial](partials.md) adds declarations to an existing type from outside
the type's definition. A type's own body sees a partial only when the body
explicitly grants it, so the type cannot call functions that other modules'
partials, or ungranted ones, add. When a type needs partials to take
part in one of its operations, such as assignment, it declares a **hook
point**: a member declared with `partial` whose type has roles. Any number of
partials can fulfill those roles, and the type's own functions call them
through the hook point:

```zax
MyCatalog :: forward type                  // lets MyCatalogHooks name MyCatalog before its definition

MyCatalogHooks :: type {
  assign abstract : ()(rhs : MyCatalog readonly loan &) writable
}

MyCatalog :: type seal open storage {      // seal open storage lets partials add stored members
  hooks partial : MyCatalogHooks

  operator binary '=' final : (
    result self # : MyCatalog &            // # lets a caller ignore the result
  )(
    rhs : MyCatalog readonly copy &
  ) writable = {
    _.hooks.assign(rhs)                    // runs every partial's fulfillment of assign
    return _
  }
}

MyTagging :: partial MyCatalog {
  tag : String = "none"

  assign final fulfill hooks : ()(rhs : MyCatalog readonly loan &) writable = {   // short form
    _.tag = rhs.tag
  }
}
```

With a fulfill member in a type, the container fulfills the roles and nothing
calls them. With a hook point, partials fulfill the roles and the type calls
them. The type does not know how many partials fulfill a role; if none does,
the compiler removes the call:

| Roles of | Fulfilled by | Number of fulfillments | Called by |
| --- | --- | --- | --- |
| A fulfill member whose type is a type | The container | As the role form allows, for example exactly one for plain `abstract` | Nobody: the roles are a checklist for the container |
| A hook point | Any partial that fulfills at least one of the hook point's roles | Zero or more partials; each partial that fulfills any of the roles must fulfill every required role, and each optional role at most once | The type's functions; each call runs every fulfillment |

A contract fulfill member is different from both: the container fulfills the
roles, and the contract's own functions call them; see
[Zax contracts](contracts.md).

A partial fulfills a hook point's roles with the same short and long forms as
any other fulfillment, as `assign final fulfill hooks` does above. Because the
path identifies the role, a type may declare several hook points of the same
type, and partials fulfill each one separately.

A hook point's type must be declared with `type`, not `contract`. A contract's
functions call its roles expecting one container to answer each call, but
zero or many partials may fulfill each role of a hook point. A hook call
returns nothing, so calling a role that has a result through a hook point is
an error: several answers cannot be combined. For the same reason, a hook
point's type cannot have value roles. It may still declare ordinary stored
members, which are stored once in the type, not once per partial. Call order,
passing private state through parameters, and the `intent<...>`
acknowledgement needed when a type never calls a hook role are defined by
[Zax partials](partials.md#hooks).

## Partials and published names

A partial's declarations stay outside the type's own composition rules. Inside
the type, a directly declared member wins over a name published through `own`,
and a [`= forbidden family` fence](#fencing-generated-behavior) blocks the
type's generated, exposed, adopted, and direct declarations of a name. Neither
rule applies to declarations that a partial adds:

- A partial's declarations are visible only in scopes that grant the partial
  with `expose partial`. If a type publishes `label` through an `own` member
  and a granted partial also declares `label`, using `label` outside both the
  type and the partial is an ambiguity error.
- A `= forbidden family` fence does not stop a partial from adding a function
  with that name. To stop partials from adding functions at all, the type's
  author writes `seal close callable` on the type; see
  [what a type allows others to add](partials.md#what-a-type-allows-others-to-add).

```zax
LabelData :: type {
  label : String
}

Item :: type seal open storage {   // seal open storage lets partials add stored members
  data own : LabelData           // publishes label on Item
}

ExtraLabel :: partial Item {
  label : String
}

show final : ()(item : Item readonly loan &) = {
  Module.ExtraLabel :: expose partial   // grants ExtraLabel in this block
  use(item.label)                // error: ambiguous between Item's published label and ExtraLabel's label
}
```

Lookup inside the type, inside the partial, and outside both is defined by
[names inside and outside](partials.md#names-inside-the-type-inside-the-partial-and-outside).

## Identity exposure

Identity-specific application of the shared mechanical filter is owned by
[identity types](identity-types.md#exposed-and-opaque-behavior). The essential
composition distinction is that a representation-trivial, offset-zero identity
consists of exactly its underlying value. Unlike an ordinary container, it may
therefore substitute the identity type for mechanically compatible by-copy
inputs and copied underlying-self results:

```text
Integer + Integer -> Integer
```

can appear as:

```text
MyInteger + MyInteger -> MyInteger
```

When an identity carries additional resident data, by-copy substitution cannot
manufacture that state and this exception is unavailable. An eligible operation
may still remain exposed with its unchanged underlying result type; it simply
cannot claim to have produced the complete identity. The identity owner defines
the remaining eligible subset, invariant responsibility, and source-evolution
consequences.

Identity admission, projection, and underlying-operation behavior are defined
by [identity types](identity-types.md).

## Outer casting to an immediate container

Ordinary forwarding already knows its receiver relationship and needs no cast.
Other code may hold only a reference or pointer to a stored member. An
**outer cast** starts from that member access and casts outward to its immediate
container.

### Exact stored-member targets

All outer-cast forms name an exact resident stored-member path:

```zax
Engine :: type outer tracked {
  rpm : Integer
}

Car :: type {
  engine own : Engine
  spare : Engine
}

inspectContainer final : ()(input : Engine loan &) = {
  safe<exact-origin>{
    claimed : Car & = input outer cast Car.engine
  }

  checked : Car & ? = input tracked outer cast Car.engine
  if ?checked
    use(checked.)

  invalid := input outer cast Car
  // error: target must be an exact resident stored-member path
}
```

The path resolves duplicate same-typed members and supplies the relationship
being claimed or tested. A target is never:

- a bare type;
- a function, including `final` or `once`;
- an alias;
- a published short path;
- a data `via` route; or
- a generated behavior surface.

The operand is never a contract reference or pointer. A contract reference or
pointer points at a contract member, but it is tied to the whole value that
contains that member, unlike a reference to an ordinary member place. When it is `dynamic`, its original value comes back
with a different operation,
[`dynamic outer cast`](contracts.md#getting-the-concrete-type-back), which
names a type instead of a member path.

The operations are protected language forms, not overloadable operators.
Their exact recognition and precedence are recorded by the
[operator catalog](operator-catalog.md#outer-cast-forms).

### Proved, tracked, and claimed outer casting

Plain `outer cast` is the proof-required safe form. It returns a non-optional
container reference only when the selected language contract proves that every
origin reaching the operand is the exact named member path. It requires neither
tracking metadata nor a runtime relationship check. If that contract does not
establish the proof at this site, the declaration is rejected rather than
silently changing result type or runtime mechanism.

Inside `safe<exact-origin>{...}`, the same plain cast uses the named member
offset because the programmer vouches for the provenance. A false claim has
undefined behavior. When a later contract proves the origin, the programmer
deletes the enclosure and the cast underneath is already correct.

`tracked outer cast` is the checked runtime form. It validates one immediate
relationship at runtime and reports failure in the shape of its operand:

```zax
checked : Car & ? = engineReference tracked outer cast Car.engine       // reference in, optional out
checkedOwner : Car * strong = engineOwner tracked outer cast Car.engine  // pointer in, vacant on failure
```

- A reference operand produces an optional reference, because a reference
  cannot be vacant.
- A pointer operand produces a pointer of the same role that is vacant on
  failure, like a failed ownership claim or weak acquisition.

The check needs a way to know where the member lives. Ordinarily the member type
supplies it by being declared `outer tracked`. A managed pointer whose outward
step reaches its allocation root needs no such declaration: its control block
already knows the root and its type, so the check compares the target with the
root's member offset.

The operation remains a tracked, checked operation even when static analysis
happens to know that the result is present.

### Managed pointers keep their role

An outer cast on a `strong` or `weak` pointer produces a pointer of the same
role that shares the operand's control block:

```zax
car : Car * strong = makeCar()
engine : Engine * strong = inner car.engine

sameCar : Car * strong = engine outer cast Car.engine   // one more strong owner of the same Car
```

This is how an [interior pointer](pointers-and-arenas.md#interior-pointers)
returns to its container without losing ownership. The proved, tracked, and
claimed forms keep their usual meaning. A false `safe<exact-origin>` claim
cannot corrupt ownership accounting, because the result shares the operand's
real control block; only its target place would be wrong.

Temporaries and references whose origin has expired are ineligible for all
forms. No outer cast revives an ended resident instance.

### Whether the recovered container may be replaced

A member's own type-side `final` or `varying` says nothing about its
container's place: a member may be replaceable on its own inside a container
that can never be replaced. So an outer cast never copies `final` or
`varying` from the member to the container. When a proof, `outer tracked`
metadata, or a control block records whether the container's place is
`final` or `varying`, the recovered container gets that actual stance. When
the selected language contract proves where the member came from, plain
`outer cast` needs no claim, and the result gets the container's actual
stance. When the compiler cannot prove the origin, a `safe<exact-origin>`
claim lets the programmer vouch for it; where the compiler can prove it, the
claim is redundant and the compiler reports it. The programmer vouches only
for where the member came from, not for how the container's place is
declared, so the result uses the safe default in the table below. The example
shows that case:

```zax
Car :: type {
  engine varying : Engine varying        // the engine can be replaced on its own
}

parked final : Car final = makeCar()     // this Car's place can never be replaced

inspect final : ()(engine : Engine writable loan &) = {
  safe<exact-origin>{
    car final : Car writable varying loan & = engine outer cast Car.engine
    // the cast gives type-side varying and declaration-side final;
    // declaring car with declaration-side varying would be an error
    car .= makeCar()    // error: car is declaration-side final, so it cannot replace the Car
    use(car.engine)     // fine: car can still be used like any writable Car reference
  }
}

inspect(parked.engine)  // the Car behind car would be parked, whose place is final
```

| How the origin is settled | The recovered container's `final` or `varying` |
| --- | --- |
| Proof | The actual stance, known from the container's declaration |
| `tracked outer cast` using `outer tracked` | The actual stance, recorded in the `outer tracked` metadata |
| `tracked outer cast` on a managed pointer whose outward step reaches its allocation root | The actual stance, recorded in the control block with the root and its type |
| A `safe<exact-origin>` claim | Whatever the container's actual declaration, the result is type-side `varying` and declaration-side `final`. It must allow for another path replacing the container, and it cannot replace the container itself. |

The last row follows the ordinary
[qualifier rules](qualifiers.md#type-side-truth-versus-declaration-side-permission):
a place that might be `varying` may not be presented as `final`, and code
cannot replace a place through a path that does not know whether the place
is `varying`.

These operations apply the reusable claim and proof model in
[safety and analysis](safety-and-analysis.md). Their reference origins and
lifetimes remain governed by
[lifetimes and references](lifetimes-and-references.md#published-paths-and-outer-casts).

An outer cast crosses one immediate boundary at a time. Reaching a
grand-container requires another cast from the newly obtained immediate
container.
Possible nested-path sugar is future work and must not imply arbitrary ancestor
discovery.

### Static exact-origin proof

Runtime tracking is unnecessary when the selected language contract mandates a
proof that every origin reaching this cast site is the exact named member path:

```zax
Engine :: type {
  rpm : Integer
}

Car :: type {
  engine : Engine
}

inspectKnownCar final : ()(car : Car readonly loan &) = {
  engine : Engine readonly & = car.engine
  sameCar : Car readonly & = engine outer cast Car.engine
  use(sameCar)
}
```

At this site, `engine` can only have come from `car.engine`. Under a selected
contract that requires this analysis, the safe unmarked cast produces a
non-optional result without `Engine outer tracked` or a runtime relationship
check.

Proof is about origins that can reach the cast site, not every value of the
member type in the universe. An importer constructing an unrelated standalone
`Engine` does not matter if that value cannot flow into `inspectKnownCar`.
Conversely, same-typed sibling members, arbitrary `Engine &` parameters,
callbacks, raw pointers, opaque ingress, or an exported API that accepts
standalone engines may prevent the exact-path proof because a different origin
can reach the cast.

This initial site-specific analysis is a conceptual proof model rather than a
finished formal algorithm. Source validity follows the selected contract:

| Situation | `outer cast` | `tracked outer cast` | `outer cast` inside `safe<exact-origin>` |
| --- | --- | --- | --- |
| Selected-contract exact-origin proof succeeds | Produces the non-optional container reference | Requires `intent<redundant-outer-tracking>` to retain the optional tracked operation | Redundant claim is an error |
| Selected contract does not mandate or establish that proof | Error | Performs the checked operation | Produces the non-optional result under the programmer's claim |
| Source selects a stronger extension contract whose proof succeeds | Produces the non-optional result under that selected contract | Requires the same intent acknowledgement | Redundant claim is an error under that contract |
| The exact relationship is proved false | Error | Produces absence or vacancy under its checked semantics | Error; a claim cannot contradict a known fact |

A compiler may use extra private analysis to optimize or advise. Without a
selected contract that makes the proof part of source semantics, it cannot make
plain `outer cast` portable or reject a claim another conforming compiler still
requires; it may report that it can verify the claim, as
[safety and analysis](safety-and-analysis.md#asking-a-compiler-to-verify-a-claim)
describes. For the same reason, private proof cannot require an intent
acknowledgement around `tracked outer cast`.

### Deliberately retaining redundant tracking

When selected-contract proof makes the plain operation available, `tracked`
strongly resembles a mistaken request for runtime work and an optional result.
The ordinary repair is to use the proved non-optional operation:

```zax
TrackedEngine :: type outer tracked {
}

TrackedCar :: type {
  engine : TrackedEngine
}

inspectKnownTrackedCar final : ()(car : TrackedCar loan &) = {
  engine : TrackedEngine & = car.engine
  knownCar : TrackedCar & = engine outer cast TrackedCar.engine
  use(knownCar)
}
```

A programmer may instead deliberately preserve the tracked optional contract:

```zax
inspectPossiblyKnownCar final : ()(car : TrackedCar loan &) = {
  engine : TrackedEngine & = car.engine

  possibleCar : TrackedCar & ? =
    intent<redundant-outer-tracking>{
      engine tracked outer cast TrackedCar.engine
    }
}
```

Without that acknowledgement, the redundant tracked expression is an intent
error. The acknowledgement preserves the optional result and accepts the
`outer tracked` representation and lifecycle costs. Like every intent
acknowledgement, it does not force a physical metadata read; ordinary as-if
optimization remains available.

If the selected contract does not establish exact origin, tracking is not
redundant: write `tracked outer cast` directly, and the acknowledgement is
inapplicable. A compiler's stronger private proof may optimize or advise, but
cannot make otherwise portable tracked source require intent.

The same three-way distinction applies to outer result provenance in `via`:

- when the selected contract proves the outer result origin, ordinary unmarked
  `via` produces the non-optional outer result;
- `tracked via` explicitly selects tracked checking and an optional outer result;
- without contract-required proof, the programmer writes ordinary `via`
  inside `safe<exact-origin>{...}` for an unchecked non-optional outer result,
  even if this compiler privately proves the origin;
- an explicitly selected extension may make its stronger proof canonical; and
- a `via` provenance claim that is proved false is always an error.

When selected-contract proof makes ordinary `via` available, deliberately
retaining the optional tracked route uses the same category around the complete
declaration:

```zax
intent<redundant-outer-tracking>{
  possibleOwner final : (result : Car loan & ?)() =
    tracked via engine.selectedPeer
}
```

`tracked via` applies only to a route whose result mapping performs this checked
immediate outer cast. It is not a general alternate routing mode. `= existing`
and automatic `expose` do not silently discover or generate tracked outer-result
work; a programmer who wants it must name the route explicitly.

### `outer tracked` costs and lifecycle

`outer tracked` explicitly permits compiler-owned hidden representation and
lifecycle bookkeeping:

```zax
Engine :: type outer tracked {
}
```

The metadata describes the current resident instance's placement, including
whether the container's place is `final` or `varying`, which construction
already knows. It is not ordinary user state copied unchanged from a source
value. A standalone `Engine` and an engine resident at `Car.engine` have
different placement relationships.

For structural reasoning, `outer tracked` contributes one hidden component at
the tracked value's relative root. The component is indivisible: flattening
never enters its implementation. Aligned components with the same placement-metadata
contract may participate in safe compatibility even when the outer nominal
identities differ. A missing, misaligned, or semantically different component
prevents safe shape/layout compatibility.

An anchor may begin after an outer tracking component when the destination is
untracked. If an anchored region contains a nested tracking component, the
destination must expect a compatible component at that same relative position.
A same-storage compatible reference shares the resident tracking state; a
by-value destination establishes corrected state for its new placement. See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#outer-tracked-participates-in-structure).

Ordinary construction, copy, move, and replacement establish the destination's
current metadata. Moving a complete container preserves its internal immediate
relationships in the destination. Removing a member from a container does not
retain the source relationship. Replacement ends the old resident relationship
and establishes the successor's relationship; references to the old resident
remain invalid.

A `tracked outer cast` or `tracked via` route has checked optional semantics and
may perform runtime work. A contract-proved cast or route does not require
tracking when written in its ordinary plain form. An intent-acknowledged tracked
operation retains the optional contract and permission for tracking costs. The
design does not promise a single stored pointer, a particular metadata block, or
any other backend representation. Ordinary as-if optimization may remove a
redundant metadata read only when doing so cannot change the optional result or
other observable behavior. Raw byte relocation cannot be assumed to preserve a
valid tracked relationship.

## Costs

Composition syntax makes relationships shorter or generates statically selected
adapters; it does not make their consequences free.

Programmers must be able to discover:

- the unchanged cost of following a published data path;
- pointer adjustment performed by a generated wrapper;
- by-value member extraction performed by preferred projection;
- outer and member copies performed by explicit wrappers;
- especially expensive `deep` member mapping;
- tracked runtime work and hidden state permitted by `outer tracked`;
- additional callable surface generated by `expose`; and
- source compatibility deliberately coupled through family adoption; and
- source compatibility risk introduced by published names and preferred routes.

A compiler may inline or eliminate a wrapper when ordinary optimization permits.
That possibility does not change the language-level transfer, lifetime,
qualification, or failure behavior.

## Diagnostics

Required composition diagnostics include:

- `own` on a local or flow-scope declaration;
- ambiguous published data names;
- attempted publication or automatic forwarding through a pointer, reference,
  optional, variant, or comparable semantic wrapper;
- an inaccessible or non-place-preserving data `via`;
- cyclic data routes;
- indistinguishable direct preferred routes;
- ambiguous projected binding;
- attempting operator or member discovery through `preferred`;
- unavailable or ambiguous generated behavior;
- attempted exposure or routing of a member lifecycle operation as container
  lifecycle;
- exposing a mapping that requires capability or provenance invention;
- `self` on a copied result or a returning path that does not return `_`;
- singular `via` with no unique source operation and complete mapping;
- `= existing` without one unique complete mapping;
- family adoption without one unique source family or with a source member that
  has no unique mechanical outer mapping;
- a direct declaration conflicting with an outer `= forbidden family` fence;
- an exact or family fence without one exact anchor;
- a `fulfill` path that does not name a role of a fulfill member, including a
  role of a member declared without `fulfill`, or that names a role whose type
  does not match the declaration or that is already fulfilled;
- a short-form `fulfill` whose member has no role with the declaration's name;
- a required role of a fulfill member, or of a fulfilled value role's type,
  that the container leaves unfulfilled;
- a role of a routed stored member that is already a fulfill member,
  fulfilled again by the routing container;
- `static` or `dynamic` on a fulfill member whose type is not a contract;
- a role with `final`, `varying`, or `private` before the colon;
- a hook point whose type is a contract;
- several fulfillments of an exact role, including an optional exact role, or
  duplicate normalized fulfillments of a relaxed role;
- a hook-point call to a role that has a result;
- declaration-side or private words on abstract metadata;
- reach-through construction of a member declared `own`;
- an outer-wrapper mapping whose remaining container cannot be destroyed in a
  valid terminal-member state;
- an outer cast whose target is not an exact resident stored-member path;
- a plain `outer cast` for which the selected contract does not establish
  exact-origin proof;
- `tracked outer cast` or `tracked via` without the required `outer tracked`
  capability (a managed pointer whose outward step reaches its allocation root
  needs none, because its control block supplies the check), or with a result
  shape that does not match its operand (an
  optional reference for a reference operand, a same-role pointer for a pointer
  operand);
- selected-contract proof making `tracked outer cast` or `tracked via`
  redundant without `intent<redundant-outer-tracking>`;
- a redundant `safe<exact-origin>` claim when selected-contract proof
  requires the plain form;
- a plain `outer cast` or non-optional `via` with neither contract proof nor
  a `safe<exact-origin>` claim;
- a provenance claim proved false;
- a contract reference or pointer as an outer-cast operand;
- replacing a container through an outer-cast result when only a
  `safe<exact-origin>` claim established its origin; and
- an outer cast from a temporary or expired origin.

Exact diagnostic identifiers and presentation remain future diagnostics work.

## Formatting

Canonical formatting:

- orders the local modifier group as `own preferred expose`;
- preserves explicit physical paths rather than replacing them with published
  short paths;
- preserves every role path in a `fulfill` list, and the choice between the
  short and long forms;
- writes `fulfill` as the last word before the declaration colon (the
  compiler rejects any other position);
- presents callable `via` targets as ordinary member paths and operator targets
  with their structured operator names;
- writes checked outer-result routing as `tracked via`;
- keeps `existing family`, `via family`, and `forbidden family` together as
  declaration states; and
- writes the type capability as `outer tracked` and the operation forms as
  `outer cast` and `tracked outer cast`;
- writes optional relaxed roles as `abstract optional relaxed`.

The position of these words among all other declaration words is defined by
[canonical ordering](qualifiers.md#canonical-ordering). The compiler rejects
words out of order; a formatter may fix them.

## Source stability

The following changes are source- or behavior-visible:

- adding a stored member to the type of an `own` member may create a
  published-name collision;
- adding a direct outer member may take over a published short name;
- adding or changing contained behavior may change an exposed surface;
- adding a preferred route may introduce a new use-site ambiguity;
- changing qualification may alter preferred-route viability;
- adding a required role to a type breaks every container with a fulfill
  member of that type until the container fulfills the role; members declared
  without `fulfill` are unaffected;
- changing a role may invalidate an existing fulfillment;
- adding a qualification-specialized fulfillment may conflict with an existing
  relaxed-role fulfillment;
- adding an overload to an exposed family may create new candidates;
- adding an overload to an adopted family changes the promised outer surface
  and may make the family declaration invalid if no unique mapping exists;
- adding an outer family fence conflicts with every declaration in that visible
  family, regardless of source provenance;
- changing a physical path may break `via`, `fulfill`, and outer-cast targets;
- adding identity data may make some exposure mappings ineligible;
- adding or removing `outer tracked` changes representation and lifecycle cost;
  and
- selecting a contract that newly requires exact-origin proof may require a
  tracked operation to become plain or gain
  `intent<redundant-outer-tracking>`.

None of these changes is resolved by declaration or source order.

## Boundaries and maturity

This document describes current conceptual design, not a formal grammar,
specification, ABI, compiler lowering, reflection contract, or implementation
guarantee.

General structural equivalence, layout compatibility, postures, anchors, and
transformation are defined by
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md).
Types whose own code calls their roles, explicitly chosen static or dynamic
dispatch, and passing one implementation for many types are defined by
[Zax contracts](contracts.md).

It does not establish:

- class inheritance or virtual dispatch;
- structural subtyping or a required structural shape;
- generic deduction through preferred projection;
- external authority to change an owner's exposure fences;
- generalized parameter-origin result contracts beyond receiver `self`;
- local or flow-scope `own`;
- generalized delegation through semantic indirection;
- automatic nested outer casting;
- a final mandatory set of static outer-origin proof algorithms;
- reflection identities for published, generated, or fulfilled surfaces; or
- one representation for generated wrappers or `outer tracked`.

Future work may add those facilities only without turning publication into
storage, making projection drive discovery, weakening explicit fulfillment,
inventing provenance, or resolving ambiguity by source order.
