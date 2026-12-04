# Zax Nothing instances

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers using pointers, function values, or type-owned `once` behavior |
| Applies To | Programmer-facing Nothing instances, pointer vacancy, unavailable function values, receiverless type calls, compiler-provided/trapping/custom Nothing policies, and related access failures; not a formal specification |
| Implementation State | Not established by this repository |
| Owns | The cohesive Nothing-instance mental model; absence of a universal `Nothing` type; compiler-prepared, trapping, and custom Nothing policies; prepared member behavior; receiverless presence; policy directives; shared-backing freedom; access boundaries; costs and diagnostics |
| Does Not Own | Pointer ownership and allocation ([pointers and arenas](pointers-and-arenas.md)); optional boxed lifetimes ([optional values](optional-values.md)); general invocation and callable selection ([function invocation](function-invocation.md)); ordinary construction and destruction ([construction and destruction](construction-and-destruction.md)); complete reference lifetime ([lifetimes and references](lifetimes-and-references.md)); exact operator forms ([operator catalog](operator-catalog.md)); or global/`once` initialization order |
| Source / Provenance | Legacy Nothing design reconciled with current pointer, optional, function, lifecycle, lifetime, safety, and module design |

## Four states that should not be confused

Start with four declarations and calls:

```zax
MyValue :: type {
  inspect final once : ()() = {
  }
}

pointer : MyValue *
optional : MyValue?
callback : ()()

MyValue.inspect()
```

They do not all contain one universal value:

- `pointer` is a live pointer whose value is **vacant**. It semantically targets
  `MyValue`'s Nothing instance, and `?pointer` is false.
- `optional` is a live absent wrapper. It contains no boxed `MyValue` lifetime.
- `callback` is a live but unavailable function value. `?callback` is false,
  and an unguarded call diagnoses or panics.
- `MyValue.inspect()` is a **receiverless type call** to a `once bound`
  function. Its `_` identifies `MyValue`'s Nothing instance.

Zax has no universal `Nothing` type and no source-level `null` value admitted
into unrelated types. `Nothing` names the per-type instance concept described
here, not a type a programmer declares or passes.

The same `?` and `!` forms can ask different domains their presence question.
Shared spelling does not merge identity, storage, lifetime, or behavior.

## A Nothing instance belongs to one concrete type

A type's Nothing instance supplies a stable semantic target when source has no
ordinary instance:

```zax
MyCounter :: type {
  count : Integer

  read final once : (result : Integer)() = {
    return _.count
  }
}

value := MyCounter.read() // 0 from the compiler-prepared Integer member
```

The compiler did not invoke an ordinary `MyCounter` constructor. It prepared
the Nothing representation needed by the reachable program as type-owned global
state. Exact global ordering remains deferred. The enclosing
Nothing instance is therefore not an ordinary completely constructed
`MyCounter`, and its preparation does not promise that:

- an ordinary zero-input constructor exists or ran;
- cross-member invariants of an ordinary `MyCounter` hold;
- the ordinary destructor will run; or
- programmer source can obtain the complete instance directly.

This distinction permits several compatible compiler-provided Nothing
instances to share backing storage. The language promises type-directed
behavior, not one address or one simultaneous set of ordinary resident
lifetimes.

An implementation may use shared or dedicated sentinels, tags, protected
storage, synthesized values, or another representation. Readable default
behavior cannot assume address zero will trap. Explicit trapping policy and
write protection may instead depend on target capabilities as described below.

### Backing exists only when reachable behavior needs it

Declaring a type does not by itself require addressable Nothing backing.
Neither does forming a concrete generic specialization that is never otherwise
used.

Backing becomes relevant only when reachable behavior can use that concrete
type's Nothing state—for example, a vacant pointer may be dereferenced or a
receiverless body may access `_`. Even then, the compiler may eliminate,
combine, or synthesize the backing when static analysis proves the observable
behavior is preserved.

An implementation may use weak or aggressive elimination. The language
requires the documented result when access occurs; it does not require an
unused global object merely because the type can theoretically have one.

## What compiler preparation provides

Compiler-provided Nothing recursively prepares common member forms:

```zax
MyCount :: identity admit expose type U32

MyState :: type {
  count : Integer
  identityCount : MyCount
  next : MyState loan *
  choice : MyValue?
  callback : ()()
}
```

For `MyState`'s compiler-provided Nothing instance:

- `count` reads as the integer default `0`;
- `identityCount` reads as `MyCount` containing its underlying `U32` default;
- `next` is a vacant `MyState *`;
- `choice` is an absent optional;
- `?callback` is false; and
- calling `callback` panics through its signature-compatible unavailable
  implementation.

Preparation is type-directed rather than byte-zeroing. A pointer's vacant
representation need not be zero, and a function's unavailable representation
may identify generated panic behavior.

`MyCount` is a representation-trivial identity: its complete stored
representation is the underlying `U32`. Nothing preparation can therefore use
the ordinary `U32` default without invoking identity admission syntax. An
identity with additional stored members follows the same recursive rules as
`MyState`.

A member form without a valid prepared representation uses its Nothing-access
panic or hardware trap when the operation and target can provide one. Arrays
currently have no general readable prepared Nothing form because their elements
require ordinary lifetimes:

```zax
MyArrayOwner :: type {
  values : Integer[5]

  first final once : (result : Integer)() = {
    return _.values[0] // invalid Nothing access; trap/panic when supported
  }
}
```

Future array work may define narrower preparation without making zeroed backing
into live elements; a dynamically sized array, for example, might be prepared
as empty. On targets unable to intercept the access, the missing trap has the
undefined boundary described below.

In summary, a compiler-prepared Nothing instance has:

| Member form | Prepared value |
| --- | --- |
| Integer, fixed-point, floating-point, or other scalar with a default | Its default value |
| Representation-trivial identity | Its underlying type's default |
| Defined type with its own members | Its members prepared by these same rules |
| Pointer | Vacant |
| Optional | Absent |
| Function value | Unavailable; calling it panics |
| Array | None; access traps or panics where supported |

A member form with no prepared value is accessed like a trapping Nothing
instance.

### Trivial types still have Nothing instances

Nothing behavior is not limited to aggregates:

```zax
readMe final : (result : U8)(pointer : U8 copy *) = {
  return pointer.                  // copy *: the U8 it points to may be copied
}

writeMe final : ()(pointer : U8 loan *, value : U8) = {
  pointer. = value
}

myU8 : U8 *

value := readMe(myU8)
// Built-in Nothing read: trap and panic when supported; otherwise undefined.

writeMe(myU8, 5)
// Nothing write: trap and panic when supported; otherwise invalid/undefined.
```

The vacant `U8 *` semantically targets `U8`'s Nothing instance. Reading its
direct built-in Nothing target uses the built-in trapping policy. Writing
compiler-provided Nothing backing is invalid even when the pointee type is
trivial.

This does not change prepared members inside a defined type's readable Nothing
instance. For example, `MyState.count` above still reads as `0`: that is a
prepared member of `MyState`'s Nothing backing, not a direct dereference of an
`Integer *` Nothing target.

## Select the type's Nothing policy

Omission uses the effective compiler-provided default. A type can state its
policy explicitly with the `once` constructor family.

### Compiler-prepared default

```zax
MyReadableType :: type {
  value : Integer

  +++ final once : ()() = default
}
```

`= default` explicitly requests the compiler-prepared behavior just described.

### Trapping Nothing

```zax
MyTrappingType :: type {
  value : Integer

  +++ final once : ()() = trap

  hasReceiver final once : (result : Boolean)() = {
    return ?_
  }

  read final once : (result : Integer)() = {
    // receiverless access traps/panics when supported; otherwise undefined
    return _.value
  }
}
```

`= trap` preserves a Nothing state:

```zax
present := MyTrappingType.hasReceiver() // false
```

It requests trapping backing rather than intentionally readable backing.
Member-independent receiverless code and `?_` remain usable.

The actual trap depends on target hardware. On a target with suitable read
protection, dereference, reference formation, or member access traps and enters
the applicable panic. Zax does not insert an “is this Nothing?” branch before
every potential read or write merely to emulate missing hardware support.

On a target without the required trap capability, an access that relies on that
trap has undefined behavior. The compiler may still use ordinary prepared
backing, generated panic functions, or debugger assistance, but none guarantees
that execution stops at the invalid access. Tooling must expose the selected
target's trap capability rather than presenting `= trap` as a portable software
check.

### Custom Nothing

```zax
MyMetrics :: type {
  receiverlessCalls : Integer

  +++ final once : ()() = {
    _.receiverlessCalls = 0
  }

  recordReceiverlessCall final once : ()() = {
    if !_
      ++_.receiverlessCalls
  }
}

MyMetrics.recordReceiverlessCall()
```

Combining the constructor form `+++` with `once` is how a type defines a custom
Nothing instance. `+++` prepares the type-owned state; `once` identifies this as
the receiverless constructor whose `_` is the Nothing instance rather than an
ordinary instance constructor.

The body requests dedicated type-owned storage and prepares one custom Nothing
instance. It:

- takes no constructor arguments;
- is not directly callable;
- does not create an ordinary zero-input constructor;
- may initialize writable state; and
- must complete before a receiverless route can publish the instance.

A custom Nothing instance does not require first-use or on-demand construction.
It will commonly be prepared during ordinary global startup. An implementation may
delay, reorder, or eliminate preparation only when doing so preserves the
eventual global/`once` lifecycle contract and proves no observable access can
occur first.

A custom Nothing instance is not intrinsically thread-safe. Concurrent mutation
needs the same explicit synchronization and affinity reasoning as other shared
state.

There is no direct `MyMetrics._`-like expression. The intended valid access is
through receiverless type calls. If unchecked pointer misuse reaches the same
backing, custom behavior may contain that failure, but it is not a public
Null-Object-style pointer API.

Exact global dependency order, startup publication, any permitted lazy
concurrent first use, failure/retry, module-instance identity,
generic-specialization identity, and teardown remain future global and `once`
lifecycle work.

## Set a scoped default

A module or namespace opening can choose the omission default for types declared
there:

```zax
[<nothing-instance-default=trap>]
namespace Services {
  First :: type {
    // Inherits trap.
  }

  [<nothing-instance-default=default>]
  namespace Testing {
    Fake :: type {
      // Inherits compiler-prepared default.
    }
  }

  Second :: type {
    // Inherits trap again.
  }
}
```

Resolution uses:

1. an explicit `+++ final once` declaration on the type;
2. the nearest directive attached to a namespace opening;
3. the module default; and
4. the language default for defined types, compiler-prepared readable Nothing.

The namespace directive belongs to one physical opening, not to the namespace
identity. A later reopening inherits its own lexical environment:

```zax
[<nothing-instance-default=trap>]
namespace Services {
  TrappingType :: type {
  }
}

[<nothing-instance-default=default>]
namespace Services {
  ReadableType :: type {
  }
}
```

Both declarations contribute to `Services`, but each type receives the default
visible in its opening. Nested openings inherit and restore lexically.
Conflicting values attached to one opening are errors; compatible repetition
is redundant. A module has one module-level default, so conflicting module
defaults are errors.

This scope-bound attachment avoids a stateful “from here onward” setting whose
meaning could change when files are reordered.

### Built-in types always use trapping Nothing

Language-provided built-in types share one canonical identity and one Nothing
policy across modules. Their own Nothing instances always request trapping
reads:

```zax
first : U8 *
second : U8 *

same := first == second // true, including when values cross module boundaries
```

The scoped `nothing-instance-default` directive does not alter this policy.
Modules cannot disagree about whether `U8`'s Nothing instance is readable or
trapping, and two vacant pointers to the same built-in type compare equal
regardless of which module produced them.

On suitable hardware, reading through a vacant built-in pointer traps and enters
panic. When the selected CPU cannot provide the trap, the access is undefined;
Zax does not add a software vacancy check before every built-in access. Writes
likewise use hardware protection whenever available.

## Receiverless and instance calls

One `once bound` declaration supports two routes:

```zax
MyCounter :: type {
  count : Integer

  inspect final once : ()() = {
    if ?_
      print("ordinary instance")
    else
      print("Nothing instance")
  }
}

counter : MyCounter

counter.inspect()  // counter supplies the receiver
MyCounter.inspect() // receiverless type call
```

For the receiverless call:

- the type identity performs lookup;
- no receiver source expression is evaluated;
- `_` identifies the type's Nothing instance; and
- `?_` is false.

For the instance call, the receiver expression evaluates once, `_` identifies
that instance, and `?_` is true.

`?_` is a protected receiver-presence operation inside a `once` function:

```zax
ordinary final : ()() = {
  if ?_ { // error: receiver presence is certain in a non-once bound function
  }
}
```

Postfix access binds first, so `?_.` instead dereferences `_` and applies the
ordinary selected `?T` operation to the resulting value.

`_` stands for the receiver, and `_.` names the same value explicitly. Passing
`_` to a reference parameter lends the receiver, the way any receiver is lent
in a version with no receiver stance. A `self` result is always a reference,
so `return _` there returns the receiver itself.

A raw pointer can't safely be made from `_`. The function can't see where its
receiver came from, so the receiver might be the value a `unique` pointer owns,
which allows no raw borrowers. Making a raw pointer from `_` therefore needs
`unsafe`, exactly as making one from a reference parameter does:

```zax
MyMappedValue :: type {
  label : String

  show private final : ()(input : MyMappedValue readonly loan &) unbound = {
  }

  keepAddress private final : ()(input : MyMappedValue loan *) unbound = {
  }

  demonstrateMapping final once : ()() = {
    // no receiver stance: _ is lent, so calls on the type can reach this version
    MyMappedValue.show(_)          // fine: lends the receiver, on the type or on an instance
    MyMappedValue.keepAddress(_)   // error outside unsafe: a raw pointer can't be made from _

    if ?_
      print(_.label)               // a member read: guarded, because on a call on the type
                                   // _ is the Nothing instance
  }
}

MyMappedValue.demonstrateMapping()   // ?_ is false: only show runs
value : MyMappedValue
value.demonstrateMapping()           // ?_ is true: show runs, then the label is printed
```

The `?_` guard is meaningful only in a version with no receiver stance. A call
on the type lends the pinned Nothing instance, so it can reach only such a
version; a version with a receiver stance is called only on real instances,
where `?_` is always true. Lending the receiver to a reference parameter adds
no presence proof either, so the example guards the member read because it
intends an ordinary instance.

An `unbound` function is different. It has no receiver slot at all, so `_` is
unavailable rather than present or absent.

### Receiver stance is statically known

A call on the type itself has no instance, so the compiler uses the type's
Nothing instance as the receiver. The Nothing instance is a shared stand-in
that is nobody's value, so it is pinned: nothing is ever built from it. A call
on the type writes no stance and lends the Nothing instance, so it uses the
version with no receiver stance. A version that declares any receiver stance,
`copy` included, can't be called on the type:

```zax
MyResource :: type {
  inspect final once : ()() = {
  }

  consume final once : ()() last = {
  }
}

resource : MyResource

MyResource.inspect()
(resource as last).consume()
MyResource.consume() // error: the Nothing instance is pinned, and consume needs last
```

The choice is made when the program is compiled. `MyResource.consume()` has no
variable to write a stance on, so it cannot reach a version that requires
`last`; the call on an instance uses the stance written on it, here
`as last`. `inspect` has no receiver stance, so it lends its receiver and any
call can use it, including a call on the type. See
[receivers](transfer-stances.md#receivers).

Aliases, forwarding, and bound callable values preserve whether they represent
receiverless lookup or an installed instance receiver. They cannot erase that
distinction and guess at invocation time.

## Function values have presence

A function value declared without another initializer starts unavailable:

```zax
callback : ()()

if ?callback
  callback()
```

Recognized function presence returns exactly `Boolean`. A known fixed `final`
function is statically present, so its `?` result is `true` and its `!` result
is `false`. A varying function slot may require a runtime presence observation.

Calling a value proved unavailable is an error. Otherwise an unavailable call
panics through signature-compatible behavior. It does not execute a no-op,
invent results, rely on an invalid instruction address, throw an exception, or
unwind.

A `bound weak` callable with no ordinary or exceptional results is a separate
conditional-call contract. Any `except` result is a result and makes weak
storage unavailable. Invocation performs no body work when a valid resultless
weak slot is unavailable or when temporary strong promotion fails. Caller-side
argument/default evaluation and setup still occur. An assigned weak relationship
remains present after ownership closes, while an unavailable slot is absent;
neither condition makes invocation panic under this callable mode. Complete weak
callable behavior belongs to
[Zax lambdas and callable composition](lambdas-and-callable-composition.md#weak-invocation-is-conditionally-empty).

Reset releases any callable representation and captures, then restores the
unavailable state:

```zax
callback varying : ()() = makeCapturingCallback()

reset callback

if !callback
  reportNoCallback()
```

Typed default assignment is the explicit long form:

```zax
callback = (: ()())
```

`vacate` does not apply to function values because discarding owned capture
state without disposition would leak it. A final or readonly function slot
cannot be reset through an ineligible path.

Future function-type work may define an explicit no-op or default-result policy.
It is not the ordinary unavailable state.

## Pointer presence and vacancy

Vacancy describes the pointer's stored state. The pointer variable is
initialized and can be tested, assigned, reset, or vacated, but it does not
identify an ordinary target:

```zax
first : MyValue *
second : MyValue *

same := first == second // true: same exact pointer type, both vacant
```

`?pointer` asks whether the immediate pointer relationship is non-vacant. It
does not ask whether the represented address bits are nonzero or whether a weak
target remains live.

For a raw pointer, success proves only that the pointer is not vacant:

```zax
raw : MyValue *

if ?raw
  inspectAddress(raw)
```

It does not by itself prove that the address has valid lifetime, provenance,
alignment, ownership, or access permission.

For an owning pointer, presence reports ownership:

```zax
owner : MyValue * unique

if ?owner
  use(owner.)
```

A vacant `unique` or `strong` pointer owns nothing. It does not reference-count,
retain, release, or destroy the Nothing instance.

A weak pointer remains present while it stores a weak relationship, including
after strong ownership closes. `liveness probe observer` performs the separate
momentary observation of whether ownership is open; it acquires nothing and may
become stale immediately. Actual weak-to-strong construction both checks and,
on success, pins the allocation.

Some operations report failure by returning a vacant pointer instead of
panicking. `@!` does this when storage cannot be obtained:

```zax
owner : MyValue * unique = @!

if !owner
  reportAllocationFailure()
```

A weak-to-strong acquisition likewise leaves the new strong pointer vacant when
ownership has already closed:

```zax
observer : MyValue * weak
acquired : MyValue * strong = observer

if !acquired
  reportOwnershipClosed()
```

In each case the destination pointer keeps its declared role. A successful
`unique` result owns uniquely; a failed one is a vacant `unique` pointer that
owns nothing.

`OpaqueOwner`, `OpaqueObserver`, and `OpaqueReferenceObserver` preserve the same
layering while erasing target identity. Their complete behavior belongs to
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#type-erased-ownership-and-observation).

Vacancy is not optional absence. `MyValue * unique ?` can be an absent optional,
a present vacant owner, or a present owner.

When a language-recognized pointer conversion receives a vacant source, it
produces the destination pointer type's own vacant state. The source and
destination need not use the same sentinel bits.

`unsafe cast` follows the same vacancy rule even though it checks nothing else:

```zax
barPointer : Bar *
fooPointer : Foo * = barPointer unsafe cast Foo *
// ?fooPointer is false: still vacant
```

A non-vacant address is reinterpreted unchanged. Code that needs a vacant
pointer's exact raw representation converts through a pointer-representation
integer, which does not preserve vacancy. See
[Zax conversions and casts](casting.md#vacant-pointers-stay-vacant).

Pointer arithmetic that requires an ordinary target may perform its own
category-specific check and panic. Disabling that check promises the pointer is
valid; arithmetic from Nothing then has undefined consequences.

## Reset and vacate are different

`reset` applies the relationship for which the pointer or its declaration has
authority, then leaves vacancy:

```zax
owner : MyValue * unique = @
reset owner
```

It may release unique or shared ownership, a weak observation, or the
allocation an owning raw pointer (`* move` or `* last`) holds. It is an error on
a borrowing raw pointer, which holds nothing to free.

`vacate` only discards one raw address:

```zax
value : MyValue
borrowed : MyValue * = value

vacate borrowed
```

It installs vacancy without disposing the target. On a borrowing raw pointer
it is always safe, because no responsibility is lost. On an owning raw pointer
it gives up the responsibility for freeing without freeing, so it must be
written `unsafe vacate`:

```zax
rawOwner : MyValue * last = @
unsafe vacate rawOwner   // the allocation is abandoned, or reclaimed later with unsafe cast as last
```

Self-managing pointer roles always reject vacate:

```zax
anotherOwner : MyValue * unique = @
unsafe vacate anotherOwner // error: ownership must be released or transferred
```

The same applies to strong, weak, interior, and other managed pointers. Unsafe
source may assert an opaque but potentially valid raw relationship; it cannot
legalize a guaranteed leak or corrupt ownership accounting.

## Pointer dereference is unchecked

Postfix pointer dereference generates no runtime vacancy test. Through an
untracked `* unsafe` pointer, the compiler does not check vacancy at all:

```zax
pointer : MyValue * unsafe = choosePointer()
view : MyValue & = pointer.     // no check: if pointer is vacant, view reaches Nothing backing
```

The reference binds to the selected target place. If `pointer` is vacant at
runtime, the reference reaches `MyValue`'s Nothing backing. A reference has no
separate vacancy state and never rebinds.

Through a tracked pointer, the compiler requires proof or a
`safe<pointer-presence>` claim before an access that might reach Nothing
backing; see
[possible vacancy needs a presence claim](#possible-vacancy-needs-a-presence-claim).
Whether owning and managed pointers follow that tracked rule is future
pointer-tracking work.

When vacancy is statically certain, the compiler reports the misuse for any
pointer:

```zax
vacant : MyValue *
view : MyValue & = vacant. // error: vacant is proved vacant
```

A compiler that proves an access invalid with certainty reports it, even
beyond what the language contract requires.

After an unchecked runtime vacancy:

- reading a prepared member returns its prepared value;
- accessing an unprepared member panics;
- a trapping policy panics at dereference, reference formation, or member
  access;
- accidental access to a custom Nothing instance may execute its custom
  containment behavior; and
- writing compiler-provided shared backing is invalid.

This is the narrow exception to the ordinary teaching that a reference cannot
target Nothing. The reference representation itself is not nullable, and the
reference still has one fixed backing place; unchecked pointer dereference may
bind that place to special Nothing backing.

### Making a pointer from `p.` is not a dereference

Writing `p.` to make another pointer copies `p`'s address as it is. It touches
no memory, so a trapping Nothing policy cannot fire, and a vacant `p` gives a
vacant pointer rather than a pointer to the Nothing instance:

```zax
owner : MyType * last = @
view : MyType * = owner.      // points at the same value owner points at

reset owner                   // owner is now vacant
borrowed : MyType * = owner.  // vacant too: no access, no trap
use(owner.x)                  // error: owner is proved vacant here
```

Without this rule, `borrowed` would point at the Nothing stand-in and look like
a real, non-vacant pointer. In ordinary code, test `?owner` first; the rule
only makes the unchecked form behave sensibly. Borrowing through `p.` is
taught in
[pointers and arenas](pointers-and-arenas.md#borrowing-through-p).

### A vacant contract pointer uses its original type's Nothing instance

A contract has no Nothing instance of its own, because a contract member never
exists outside a value of some type. A contract pointer is always formed from
a value or a typed pointer of a concrete type, and it keeps the dispatcher of
one of that type's fulfill members even when it is vacant. The vacant
contract pointer's stored state is vacant, like any vacant pointer; an
access through it is handled as an access through a vacant pointer of that
concrete type, so its semantic target is the contract member of that type's
Nothing instance:

```zax
// Circle fulfills Drawable through its member drawing
shapeOwner : Drawable loan * dynamic unique = (: Circle * unique).drawing as dynamic as last
// vacant, holding the dispatcher of Circle's drawing member; forming it touched no memory
shapeOwner.draw()    // error: shapeOwner is proved vacant here
```

Where an access is unchecked, as through a `* unsafe` contract pointer, it
reaches `Circle`'s Nothing instance under `Circle`'s Nothing policy, exactly as
an unchecked access through a vacant `Circle` pointer would.

Forming a contract pointer from a member path, as in `.drawing` above, is not a
dereference either, for the same reason as `p.`. Complete behavior belongs to
[Zax contracts](contracts.md#every-contract-pointer-has-a-dispatcher).

## Hardware-assisted traps are not portable guarantees

When target hardware can protect compiler-provided Nothing backing from writes,
the compiler uses that protection for every policy. An attempted write then
traps and enters panic. There is no separate `write trap` policy: write
protection is always desirable when the target can provide it cheaply.

Unavailable function members similarly use generated panic implementations and
may use hardware trap mechanisms where the target supports them.

Lower-end or unusual processors may provide no suitable read or write trap.
Zax does not compensate by inserting a vacancy branch before every potential
load, store, reference formation, or trivial pointer access. A debugger may
notice changed sentinel data or another symptom after the operation, but that
is not equivalent to trapping at the faulting instruction.

On such a target, behavior that depends on a missing hardware trap is undefined.
Readable members may still return their prepared defaults, and generated panic
functions still panic when the call representation can route to them, but the
compiler cannot promise universal interception.

## Invalid writes are not checked on every store

Writing compiler-provided Nothing backing is a contract violation:

```zax
pointer : MyCounter * unsafe = chooseCounter()
pointer.count = 1                // no check: a vacant pointer would write Nothing backing
```

When analysis proves `pointer` vacant, the compiler reports an error. Through
a tracked pointer, a write that might reach Nothing backing needs proof or a
`safe<pointer-presence>` claim. Either way, Zax does not require a generated
vacancy check on every store; such checks would impose unacceptable cost on
ordinary writes.

Suitable target memory protection catches the write and enters panic. Without
that hardware support, debug instrumentation may discover some violations, but
a missed write can corrupt shared Nothing backing or have undefined
consequences. The programmer remains responsible for establishing ordinary
target validity.

The trapping policy chooses hardware trapping that enters panic. It cannot
promise a panic for a read or write on a target without that hardware trap.
What Zax can still check on such a target is a function call: calling a
function that is not `once` with a Nothing receiver panics at entry, like a
hidden assertion that `_` is valid. A `once` function is excluded because it
is designed to run with the Nothing instance as its receiver. The check has
its own independently selectable panic category, not yet named, so it can be
disabled like other checks.

A custom Nothing constructor may write its dedicated storage, and intended
receiverless type calls may later mutate it through compatible declared
qualifications. Accidental vacant-pointer access remains misuse even when the
custom implementation contains the failure.

### Possible vacancy needs a presence claim

An access the compiler proves reaches Nothing backing is an error. For a
tracked pointer, any other access that might reach it needs proof that the
pointer is not vacant, such as a preceding `?counter` test, or a
`safe<pointer-presence>` claim:

```zax
writeCount final : ()(counter : MyCounter writable loan &) = {
  counter.count = 1                       // a reference: it cannot be vacant
}

counter : MyCounter * = findCounter(id)   // vacant when id is unknown
writeCount(counter.)                      // error: counter might be vacant here

if ?counter {
  writeCount(counter.)                    // fine: the test proves presence
}

safe<pointer-presence>{
  writeCount(counter.)                    // you vouch counter is not vacant here
}
```

The error and the claim belong at the operation that dereferences the pointer,
here `counter.`, not inside `writeCount`, which receives a reference. The rule
applies whatever the type's Nothing policy, including reads of prepared
members that would otherwise return a default value. It depends only on what
is visible in source, never on the target.

A claim or a recognized `?counter` test establishes that `counter` is not
vacant for later uses on the same path, until something could change the
pointer: a reset, a reassignment, or a
call that can write it. When every call path into a function passes a
non-vacant pointer, the function's own accesses need no claim; once the
function is compiled into a fixed exported interface, its callers can no
longer be followed, and a possibly vacant access inside it is an error.

This is a safety concern, not intent acknowledgement. A claim does not disable
an actual hardware trap and cannot make a proved vacant access valid.

## Optional absence remains independent

Optional absence requires no Nothing instance:

```zax
empty : MyValue?
presentVacant : MyValue * ? = (: MyValue *)
```

`empty` has no boxed lifetime. `presentVacant` has a live boxed pointer whose
value is vacant. The same distinction applies to an optional function value:
outer absence, a present unavailable function, and a present callable are
different states.

Nested optionals likewise retain each wrapper layer. Representation may use
niches when every semantic state remains available, but physical reuse does not
merge the states.

## Costs and diagnostics

Programmers and tools need to expose:

- the effective compiler-default, trapping, or custom policy;
- whether that policy was explicit, inherited from a namespace opening,
  supplied by the module, or defaulted by the language;
- the fixed trapping policy and canonical identity of built-in types;
- whether a member path has a prepared value, generated panic behavior, or a
  target-dependent trap;
- receiverless versus instance-qualified call mode;
- the pinned Nothing receiver, which a call on the type lends;
- static proof, unchecked access, required panic, or optional debug detection;
- custom global initialization and synchronization;
- capture disposition during function reset;
- pointer release through `reset` versus address discard through `vacate`;
- safe vacancy remapping versus raw representation-preserving cast; and
- target support for read/write traps and the undefined boundary when the
  required hardware capability is absent;
- debugger-only detection that is not a trap guarantee; and
- target costs for tags, protected storage, or dedicated backing.

Representative diagnostics include:

- use of legacy `Nothing` as a type;
- type-qualified call to a non-`once` bound function;
- `?_` in a non-`once` function;
- a call on the type to a function whose every version declares a receiver
  stance, which the pinned Nothing instance can't satisfy;
- proved vacant pointer dereference or write;
- unprepared or trapping Nothing access;
- conflicting Nothing-policy directives on one namespace opening or module;
- selected target cannot provide a requested trap capability;
- incomplete custom Nothing preparation;
- `vacate` on a managed pointer, or on an owning raw pointer without `unsafe`;
- `reset` on a borrowing raw pointer;
- `unsafe vacate` that would guarantee a leak;
- reset through an ineligible function slot; and
- raw cast whose represented Nothing is not valid for the destination.

Exact diagnostic identifiers, panic-category controls, ABI, and reflection APIs
remain future work.

## Boundaries and maturity

This document is current conceptual design, not a formal grammar, ABI,
implementation mapping, or conformance specification.

Later work may refine representation and analysis while preserving:

- no universal `Nothing` type or null value;
- one semantic Nothing policy per concrete type;
- one canonical trapping Nothing policy for each built-in type across modules;
- compiler-prepared, hardware-capability trapping, and custom policy choices;
- namespace-opening and module defaults that explicit type declarations
  override;
- receiverless `once` calls lending a pinned Nothing instance;
- pointer vacancy remaining distinct from optional absence and ownership;
- unavailable function presence and lifecycle-aware reset;
- unchecked pointer dereference with diagnostics for proved misuse;
- no mandatory software check on every compiler-Nothing read or write;
- raw-only `vacate` and rejection of guaranteed leaks;
- custom Nothing remaining type-call-oriented rather than a direct pointer API;
- representation freedom without CPU-null dependence; and
- visible costs, failures, and unsafe responsibility.
