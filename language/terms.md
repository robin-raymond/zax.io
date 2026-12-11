# Zax language-design terms

| Field | Value |
| --- | --- |
| Status | Current conceptual terminology |
| Audience | Human developers reading, writing, discussing, or documenting Zax |
| Applies To | Cross-cutting human-language terms used by current conceptual design |
| Implementation State | Not applicable |
| Owns | Concise meanings and usage boundaries for cross-cutting descriptive terms |
| Does Not Own | Keyword catalogs or the complete behavior owned by the concept documents linked here |

## Purpose

This document defines the human-language terms used to discuss Zax consistently.
It is not a list of reserved words or operators. A term may describe a concept
without being available as source syntax.

Behavior remains with its concept owner. This page gives readers enough meaning
to follow documentation and links to the relevant owner when the distinction
affects programming behavior.

## Active execution environment

The **active execution environment** is the environment whose execution
semantics currently govern an operation. It may be the generated target or the
compiler host during applicable build-time execution. An unqualified
environment-relative scalar name, including its concrete endianness, selects
against this environment. See [Zax endianness](endianness.md) and
[Zax integers](integers.md#native-representation-and-software-emulation).

The scalar-family root is the canonical current-environment namespace:

```zax
Scalars.Integers.I32
Scalars.Fixed.I16F8
Scalars.Floating.Binary32
```

## All-bit-pattern-valid

A type is **all-bit-pattern-valid** when every possible pattern in its complete
storage envelope represents an ordinary valid value. Padding and non-value bits
are ignored by that type and may have any contents.

Plain union lenses must be both union-admissible and all-bit-pattern-valid. See
[Zax unions](unions.md#every-bit-pattern-is-valid-in-a-plain-union).

## Access path

An **access path** is one particular route through which code observes or acts
on a value. A name, reference, pointer dereference, member projection, parameter,
or capture may provide an access path.

Different paths to the same value may have different capabilities. See
[Zax qualifiers](qualifiers.md).

## Allocation disposition

An **allocation disposition** is the allocation-time choice that determines when
the resident instance is destroyed and when its backing block becomes reusable.

It is independent from pointer ownership. See
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#allocation-disposition).

## Allocation policy

An **allocation policy** combines an allocation disposition with independent
choices such as collection eligibility, object and control-block arenas, and
control-block placement. Failure behavior is selected by the exact allocation
form, `@` or `@!`, rather than by policy values.

See [Zax pointers, allocation, and arenas](pointers-and-arenas.md#allocation-forms).

## Allocation record

An **allocation record** stores or reaches the allocation root, object arena,
destructor, size, alignment, disposition, and any additional metadata needed for
correct release.

Every dynamic allocation has recoverable allocation-record information. An
allocation record is distinct from the ownership control block used for
shareable and shared ownership. See
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#allocation-roots-and-records).

## Allocation root

An **allocation root** is the top-level life path and typed instance place
created directly by one dynamic allocation operation. Its allocation record
governs the complete allocated storage and final disposition. An interior member
or array element is not an independent allocation root merely because a pointer
can target it.

See
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#allocation-roots-and-records).

## Array expression

An **array expression** is `[ ... ]` source that constructs one owning intrinsic
array. Every ordinary entry—including an array or slice—contributes one element.
Contextual array-entry `from` contributes a sequence.

Nested array source uses `[ [` while contiguous `[[` opens lambda capture. See
[Zax arrays and slices](arrays-and-slices.md#array-expressions).

## Fixed array and resizable array

A **fixed array** owns an exact type-level number of element places and cannot
insert, remove, or resize. Ordinary element access does not relocate them;
complete array replacement or an explicit future storage transition may end
them.

A **resizable array** owns a current logical length within a type-level admitted
length range and may add, end, renew, or relocate element places through its
declared operations.

Both are intrinsic owning array roles. See
[Zax arrays and slices](arrays-and-slices.md#fixed-arrays-resizable-arrays-and-slices).

## Logical length, capacity, and suggested capacity

An array's **logical length** counts live elements. Its **capacity** counts
usable element slots in the current backing while respecting the array's
declared maximum. Its optional
**suggested capacity** records programmer guidance without guaranteeing
reservation.

Provider backing may physically exceed usable array capacity. Capacity is never
an uninitialized-element count. See
[Zax arrays and slices](arrays-and-slices.md#length-capacity-and-suggestion-are-different).

## Array storage provider and profile

An array **storage provider** owns raw bytes, physical slot/chunk mapping, gross
alignment, and storage stability. One provider may serve several arrays; each
array owns one unique handle for its backing region and independently manages
its element lifetimes.

The **resolved storage profile** records whether an owning array uses inline
or provider-backed storage and, for a provider-backed array, the provider
type/instance and capabilities that affect its representation and operations.
Storage does not change logical array identity.

An array with **inline storage** keeps its elements inside the array value
itself, so it cannot hand its storage to another array. A
**provider-backed** array holds a handle to a block a storage provider
manages, and can hand that whole block over. See
[Zax arrays and slices](arrays-and-slices.md#storage-strategies).

## Storage-erased array reference

A **storage-erased array reference** borrows an array without requiring its
inline or provider-backed storage profile. It carries the common operations
needed to locate elements through that source storage, so one concrete function
can accept compatible arrays backed in different ways.

The erased reference guarantees ordinary array access, not one contiguous
layout or provider-specific APIs. See
[Zax arrays and slices](arrays-and-slices.md#passing-an-array-by-reference).

## Slice and splice

A **slice** is a non-owning descriptor over selected array element places. It
owns no element and cannot widen beyond its current view. A slice has no
stance of its own: the stance written before `[]` is what it was given for
each element, as in `MyMessage readonly loan[]`.

A **splice** is bracket source containing inclusive `..` or half-open `..<`
range components. It may produce a slice or another custom declared result.
Direct splice assignment is one mixfix mutation rather than assignment through
a hidden slice proxy, and `take values[range]` is likewise one operation that
removes the range and hands it on. See
[Zax arrays and slices](arrays-and-slices.md#slicing).

## Binding

A **binding** associates a source-level name with a declaration. The binding
becomes visible at the declaration boundary even while its initialization is
still being resolved.

A binding is not the same as the value it names or the storage place holding
that value. See [Zax declarations and bindings](declarations-and-bindings.md).

## Call completion

**Call completion** is the synchronous boundary after the selected callable has
bound all parameters, executed its body, completed one declared outcome, and
mapped that outcome into the surrounding context.

An argument or result temporary required by the call remains live through the
part of this boundary that uses it. Async suspension requires a broader future
completion model. See [Zax function invocation](function-invocation.md).

## Completion outcome

A callable **completion outcome** is either its complete ordinary success shape
or one named exceptional result. One invocation selects exactly one.

Success publishes every ordinary result. An exceptional outcome publishes only
its declared `except` payload. See
[Zax exceptional result flow](except.md#callable-completion-outcomes).

## Callable

A **callable** is a function value, declared function, constructor, operator, or
other language-defined entity that has a prototype and may be selected and
invoked.

The callable category determines discovery and any category-specific behavior.
Ordinary argument binding, results, and fixed-arity selection are defined by
[Zax function invocation](function-invocation.md).

## Bound and unbound callable

A **bound callable** has a receiver available to its implementation through `_`.
An **unbound callable** has no receiver.

A fixed bound member receives the instance used for its call. Receiver-capable
varying storage may instead install an unbound implementation, a borrowed
receiver, or an applicable unique/strong/weak receiver relationship. The
installed receiver type belongs to its minted implementation and may be erased
from the visible result/input prototype.

See
[Zax declarations and bindings](declarations-and-bindings.md#bound-and-unbound-function-storage)
and
[Zax lambdas and callable composition](lambdas-and-callable-composition.md#callable-prototypes-and-storage).

## Lambda and capture receiver

A **lambda** is a callable expression combining a delayed body with an explicit
capture list.

A capturing lambda constructs an anonymous **capture receiver** containing its
captured declarations. Ordinary capture copies; explicit reference capture
borrows one fixed place. See
[Zax lambdas and callable composition](lambdas-and-callable-composition.md).

## Callable binding kind

A callable's **binding kind** is the mode currently installed in
receiver-capable storage: unavailable, unbound, borrowed bound, unique, strong,
strong threaded, weak, or weak threaded. It is distinct from the static maximum
capacity of the slot.

## Compatibility anchor

A **compatibility anchor** is a source-relative resident-storage path that
selects where one contiguous compatible region begins. The expected destination
supplies the region's required extent and resulting type.

It is distinct from a mixfix receiver anchor and a numeric type anchor. See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#select-one-contiguous-region-with-anchor).

## Compatibility posture

A **compatibility posture** is declaration metadata stating which safe
binary-compatible structural relationship a source may offer when another
concrete type is already expected. Omission resolves to
`compatible strict`.

Compatibility posture is not type identity and is distinct from transfer
stance. See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#compatibility-posture).

## Coercive view

A **coercive view** gives one stored region another reviewed typed lens without
translating its bytes. It is available only when the destination interpretation
provides useful structure beyond arbitrary raw-byte access.

Changing numeric value is not inherently unsafe. Safe coercion proves
destination validity and, for writable access, preservation of source validity.
`unsafe as coercive` instead accepts an unproved validity precondition or a
restoration obligation after a write. Both forms are local reference views,
preserve available qualification authority, and remain distinct from unchecked
[`unsafe cast`](casting.md#unchecked-reinterpretation-with-unsafe-cast). See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#coercive-reference-views).

## Compiler-directive enclosure

A **compiler-directive enclosure** uses contiguous `[<` and `>]` delimiters to
attach recognized compiler metadata:

```zax
if condition [<likely>] {
  handleExpectedCase()
}
```

The enclosure is not an array expression, lambda capture, or grouping.
Contiguous `[[ ... ]]` belongs to lambda capture. See
[Zax source structure](source-structure.md#compiler-directive-enclosure). What a
directive is, where it attaches, and which directives exist are described by
[Zax compiler directives](compiler-directives.md).

## Commitment boundary

A **commitment boundary** selects one concrete scalar type for uncommitted
numeric source. Integer realization then checks sign intent and range; real
realization applies the selected fixed-point or floating format.

Commitment may come from an inferred default, an explicitly typed declaration,
a selected callable/operator input, a protected integer operand anchor, or a
conditional convergence result, or generic literal specialization. See
[Zax integer literals and realization](integer-literals.md) and
[literal source and operators](literal-source-and-operators.md#every-invocation-has-one-concrete-result).

## Completion mode and contextual completion

A declaration's **completion mode** says whether a supported source context may
provide one missing typed value.

- `contextual` permits one bounded construction in a context defined to support
  it.
- `explicit` requires source to provide the concrete receiver or input before
  the compiler may select a constructor or operator candidate that needs it; it
  is the omission default.

**Contextual completion** is the act of applying that permission. It does not
authorize general implicit conversion, construction chains, or fallback after
an ordinary ambiguity or selected failure. See
[Zax operators](operators.md#contextual-completion).

## Control block

A **control block** stores or reaches the state required for shared pointer
ownership, weak observation, ownership closure, and the allocation's disposition
and arena relationships.

It may be coallocated with the instance or stored in a separate control-block
arena. It is distinct from the allocation record available to raw and blockless
`unique` allocations. See
[Zax pointers and arenas](pointers-and-arenas.md#object-and-control-block-arenas).

## Concurrent function

A **concurrent function** is declared `concurrent` and may be called on a gated
value without a grant, because its body uses only atomic values, other
concurrent functions, and members it grants itself. See
[Zax threading](threading.md#functions-callable-without-a-grant-concurrent).

## Control information

**Control information** is what Zax keeps about a place rather than in it: a
pointer's allocation record, control block, or containment path, or a gated
place's governing mutex. A programmer reads it with `->` calls such as
`owner->strongCount()` and `observer->alive()`, while `.` reaches the value. See
[Zax operator catalog](operator-catalog.md#control-information--) and
[asking about a pointer with `->`](pointers-and-arenas.md#asking-about-a-pointer-with--).

## Compiler host

The **compiler host** is the environment running the compiler and applicable
build-time code. It is distinct from the generated target even when both happen
to use the same CPU model or representation. GNU-style toolchains call this
machine the *build* machine and use *host* for where the program runs; Zax's
`host`, as in `host size of` and `CompilerHost.`, always means the machine
running the compiler. See
[Zax integers](integers.md#native-representation-and-software-emulation) and
[which definitions apply while compiling](compile-time-code.md#which-definitions-apply-while-compiling).

## Compile point

A **compile point** is a `compile` expression or `compile{...}` block. It runs
once, when the compiler compiles the place where it is written, whether or not
the running program ever reaches that place. Only compile points in discarded
compile-time branches or inside a `wellformed{...}` check never run:

```zax
myTableSize := compile cubed(4)   // runs while compiling; the program holds 64
```

See [Zax compile-time code](compile-time-code.md#when-compile-points-run).

## Compile-time value

A **compile-time value** is a value known while compiling: a literal, an
expression built only from compile-time values, a compile point's result, the
result of a `compile` or constant-argument `folding` call, a compile-time query
such as `target size of`, a `$` value parameter or `[<constant>]` input, or a `final`
binding initialized from one. `is constant` answers by this rule, never by what
the optimizer did. See
[Zax compile-time code](compile-time-code.md#compile-time-values).

## Compile-time input

A **compile-time input** is an input whose argument must be known while
compiling: a type argument, a `$` parameter, a `[<constant>]` input, or the
number of arguments a [variadic parameter](#variadic-parameter) receives. A
function with compile-time inputs is processed once for each distinct
combination of compile-time arguments it receives.
See [Zax generics](generics.md#when-code-is-processed-once-per-input).

## Circumfix operator

A **circumfix operator** is one complete operation with a language-recognized
opening component, closing component, and enclosed operand:

```zax
|value|
```

The opening and closing symbols are not independent pre/post unary operations.
Recognized forms and built-in availability are defined by the
[operator catalog](operator-catalog.md#circumfix-forms).

## Constraint

A **constraint** states which compile-time arguments a generic accepts. It is
either a short form, a `Boolean` function or a contract name written in place
of `type`, or a `requires` clause. A `false` constraint makes a candidate not
viable; it never describes what a generic body may use. See
[Zax generics](generics.md#constraints).

## Abstract role and fulfill member

An **abstract role** is a declaration that a type or contract lists for a
containing type to supply, such as `onClose abstract : ()()`. A member declared
with `fulfill`, as in `window fulfill : WindowParts`, is a **fulfill member**:
the containing type must then **fulfill** each of the member type's roles with
a declaration that names the role, such as
`onClose final fulfill window : ()() = { }`. When a member is declared without
`fulfill`, the container does not supply its type's roles. A role on a type
creates no storage, implementation, or dispatch. See
[Zax composition](composition.md#abstract-roles-and-explicit-fulfillment).

## Contract

A **contract** is a type-like declaration, `Name :: contract { ... }`, whose
own functions may call or read its abstract roles. Because only a containing
type can supply those roles, a contract value never exists outside a
container. As a type, a contract appears only as the type of a fulfill member,
as the type of an abstract role, or as the target of a reference or pointer,
borrowing or owning, to a fulfill member (a [contract lens](#contract-lens));
a contract name can also be a generic constraint.
A type **satisfies** a contract when it has exactly one fulfill member of that
contract, directly or nested inside another of its contract fulfill members,
that is visible everywhere the type is visible. "Contract" in this sense is distinct from ordinary phrases such as a
callable's visible contract or the selected language contract for safety. See
[Zax contracts](contracts.md).

## Static and dynamic dispatch

**Dispatch** is how code written for a contract calls or reads a particular
container's fulfillments of the contract's roles. With **static dispatch**, the
compiler builds a separate copy of that code for each concrete type and
fulfill member, and the copy uses the fulfillments directly. With **dynamic dispatch**, one copy of the
code is shared, and it finds the fulfillments through a **dispatcher**, a table
of the container type's fulfillments for one fulfill member; a dynamic
reference or pointer holds the dispatcher, so it takes more space than an
ordinary reference or pointer.
The programmer writes the choice: `static` or `dynamic` on a contract fulfill
member (except one that uses an outer contract's dispatch), `as static` or
`as dynamic` when passing a value as a contract, and `static` or `dynamic`
after `&` or `*` on a contract reference or pointer (except a borrowing
parameter that lets the caller choose; an owning contract pointer always
writes `dynamic`). Zax has no implicit dynamic dispatch. Dispatch is unrelated to a [binding](#binding) or
a [callable binding kind](#callable-binding-kind). See
[Zax contracts](contracts.md#static-and-dynamic-dispatch).

Inside a function whose contract parameter lets the caller choose, or a
generic's body, `as dispatched` passes a value on with whichever dispatch the
caller chose, and never forces dynamic dispatch. See
[passing a parameter on](contracts.md#passing-a-parameter-on).

The same words are the dispatch on a reference or pointer to an ordinary type:
with `& static` or `* static`, the compiler builds a separate copy of the
function for each [containment path](#containment-path) passed, and
`& dynamic` or `* dynamic` carries the containment path at run time. See
[Zax containment paths](containment-paths.md#dispatch-on-references-and-pointers).

## Containment path

A **containment path** is the chain of containers from the outermost one
recorded down to a member, such as `Garage.car.engine`. A reference or pointer
to an ordinary type whose dispatch is `dynamic` carries one, formed from the
member path written before `as dynamic` (and any origin the selected language
contract proves), so code can later reach those containers with
`dynamic outer cast`:

```zax
view : Engine readonly loan & dynamic = myGarage.car.engine as dynamic   // carries Garage.car.engine
garage : Garage readonly loan & ? = view dynamic outer cast Garage
```

A containment path records only what was known where it was formed. `within`
makes the compiler check that the recorded path reaches a stated container.
See
[Zax containment paths](containment-paths.md).

## Contract lens

A **contract lens** is a reference or pointer to a contract fulfill member.
It points at that member, and code using it can access only the contract's
members and roles. The value that contains the member is the lens's
**original value**: the lens's qualifiers describe the original value, an
owning lens owns it, and [`dynamic outer cast`](#outer-cast) gets it back from
a dynamic lens:

```zax
shape : Drawable readonly loan & dynamic = myCircle as dynamic   // a contract lens; its original value is myCircle
circle : Circle readonly loan & ? = shape dynamic outer cast Circle
```

A contract lens is different from a [union lens](#union-admissible-type-and-union-lens),
and unrelated to the getter and setter objects that some functional languages
call lenses. See [Zax contracts](contracts.md#passing-a-contract-to-a-function).

## Construction packet

A **construction packet** is the `[{ ... }]` construct that supplies positional
constructor arguments, named constructor arguments, and direct stored-member
initializers.

Packet order controls input evaluation and binding. It does not reorder member
construction. See
[Zax construction, replacement, and destruction](construction-and-destruction.md#construction-packets).

`[{}]` is the canonical zero-entry construction packet. A packet supplies
construction inputs at a destination; it is not independently a value or an
anonymous structure.

## Contained reconstruction

**Contained reconstruction** keeps one semantic wrapper lifetime while ending
and constructing fresh contained state. Protected `.=` re-delivers direct or
packet construction inputs to an optional payload or variant payload/selection:

```zax
optional .= value
variant.text .= value
variant .= [{ .text = value }]
```

It is distinct from complete-value `.=` replacement and ordinary assignment
through an already live payload. See
[construction, replacement, and destruction](construction-and-destruction.md#wrapper-owned-contained-reconstruction-with-dot-equals).

## Contextual keyword

A **contextual keyword** is a spelling that has keyword status only where that
keyword's construct is grammatically permitted. Outside those positions, the same
spelling is not a keyword and may name an ordinary entity.

The term describes recognition position, not a reserved-word list. See
[Zax source structure](source-structure.md#contextual-keyword-recognition).

## Keyword-role conflict

A **keyword-role conflict** occurs when a word is grammatically eligible as a
non-operator keyword while the programmer intends it as an identifier or
operator-phrase component.

This is a lexical-role question rather than unsafe behavior or operator
overload ambiguity. Words inside a declared or fenced operator phrase carry
phrase roles instead of keyword roles; see
[Zax operator phrases](operator-phrases.md#keyword-words-in-phrase-roles).

## Keyword-neutral source

**Keyword-neutral source** is one independently complete expression or effective
statement inside `bare{...}` whose non-operator keyword roles are strictly
suppressed. The enclosure creates no scope or final expression-tree boundary.
See [Zax source structure](source-structure.md#keyword-neutral-bare-source).

## Current instance

The **current instance** is the instance whose type-defined function body is
executing.

Use this term when discussing the body independent of invocation or overload
selection. At a call or operator-selection boundary, use **receiver operand**.
Do not use "receiver object"; Zax is not object-oriented.

The current instance is not the same term as the **resident instance** occupying
an arbitrary instance place.

## Deliberate intent or layout error

A **deliberate intent or layout error** is the umbrella category for a bounded,
deliberately selected source pattern whose presentation conflicts with parsed
structure or whose natural form is gated because it strongly resembles a likely
mistake.

It is distinct from ordinary syntax rejection and semantic error. Source-layout
cases are owned by [Zax source structure](source-structure.md); flow-shape cases
by [Zax core flow control](core-flow-control.md).

An **acknowledgement-required intent error** has one defined but suspicious
interpretation and may be confirmed by an applicable
`intent<category>{...}` enclosure. A **non-acknowledgeable intent error**
recognizes a malformed or forbidden near miss that must be rewritten; an intent
enclosure cannot make it valid. See
[Zax intent acknowledgements](intent-acknowledgements.md#non-acknowledgeable-intent-errors).

## Declared stance

A **declared stance** is a transfer stance written in a declaration. It always
says what may be built from that value. Where it is written decides whose value
that is and who may write which stances on it: an [owner](#owner-and-borrower)
of a `copy` value may write any stance, while a borrower may write only the
stance it was given.

```zax
report : Report move
// archive takes a Report by value
archive(report)           // error: report may not be copied
archive(report as move)   // fine
```

On a local, member, by-value parameter, or result, the stance governs later
transfers from that value; a result's stance means the same inside the function
and for the caller. What a call must write for a by-value parameter is a
separate stance written after it with `via`, as in `item : MyItem via move`. On
a reference parameter, the stance before `&` says what the function may do to
the caller's value; a call must write `as move`, `as last`, or `as deep` for a
`move &`, `last &`, or `deep &` parameter, while a call with no stance can use a
`loan &` or `copy &` one.

These must always write their stance: reference, borrowing raw-pointer, and
slice parameters; reference and slice results; members that are references,
borrowing raw pointers, or slices; type aliases of references; and optional
references. A local reference or slice bound to one visible value takes its
stance from that value. An array or optional whose own stance is left out
takes the stance of its elements or contained value. The compiler never applies a declared stance to a use on your behalf.
See
[Zax transfer stances](transfer-stances.md#declaring-stances).

## Confusable-form intent error

A **confusable-form intent error** rejects natural source for a coherent
recognized form because it overwhelmingly resembles a damaged neighboring form
and cannot be clarified through ordinary whitespace or grouping.

```zax
||value| // candidate asymmetric circumfix resembles a missing final |
```

Unlike an operator-attachment error, the intended form needs an explicit
[intent acknowledgement](intent-acknowledgements.md) rather than ordinary
punctuation repair.

## Layout-intent error

A **layout-intent error** occurs when indentation, brace placement, clause
attachment, or physical-line position contradicts the parsed source structure.

The remedy is to correct presentation or explicit structure. It does not require
a keyword-neutral or confusable-form escape.

## Directive range

A **directive range** is the stretch of source after an unattached state marker
such as `[<deprecate=always>]`. The state lasts until a later marker for the
same directive changes it, the closing brace of the opening it is in, or the end
of its file, and it never crosses an `import`. Only `deprecate`, panic controls,
and `export` have ranges. See
[Zax compiler directives](compiler-directives.md#directive-ranges).

## Direct storage

**Direct storage** means that a value occupies the storage place declared for
it, rather than being reached through a pointer or reference.

For a directly stored value, the declared binding and value share one immediate
replacement boundary. Indirection introduces additional boundaries.

## Encoded legacy string

An **encoded legacy string** is a string whose concrete identity carries one
native-profile or named code-page interpretation rather than ordinary
`String`, ASCII, or Unicode text semantics.

An MBCS string is length-tracked, permits embedded NUL, and has no required
sentinel. Baseline `Legacy.CharString` and optional `Legacy.WideString` are
likewise length-tracked and permit NUL.

A **terminated legacy string** is a distinct concrete specialization whose
policy defines terminator units, in-band acceptance/escaping, contiguity,
physical suffix, mutation, and admission. A NUL policy may reject embedded NUL
and provide `.c_str()` semantics. See
[Zax strings and characters](strings-and-characters.md#legacy-native-and-encoded-characters).

## Eager operator

An **eager operator** evaluates every runtime operand hole required by the
selected operation exactly once in visible source order before entering its
body.

This does not evaluate both arms of a conditional expression. Non-Boolean
overloads of symbolic logical operators are ordinary eager operations.

## Exact value

An **exact value** is the same mathematical or semantic value requested by an
operation, without rounding, truncation, wrapping, saturation, substitution, or
discarded information.

An exact-width integer instead describes a type whose logical width is fixed.
An exact conversion preserves the source value. An exact arithmetic result is
the mathematical result without another policy transformation.

## Exact uncommitted real

An **exact uncommitted real** is a finite mathematical rational value with no
concrete fixed-point or floating representation yet selected.

Its initial exact operations include grouping, sign, arithmetic with rational
results, equality, and ordering. Commitment realizes the final rational once in
the selected scalar type. Compiler capacity failure is distinct from hidden
rounding in a compiler-host float. See
[literal source and operators](literal-source-and-operators.md#ordinary-numeric-source).

## Execution policy

An **execution policy** is a function's declared answer to "when may I run?":
`auto` (the default: at runtime, with invisible pre-computation allowed),
`runtime`, `folding` (at compile time whenever every argument is a
compile-time value), or `compile` (always at compile time). It is written as
`[<execute=...>]` after `final` and is part of the visible prototype. See
[Zax compile-time code](compile-time-code.md#letting-a-function-decide-execution-policies).

## Exposure

An **exposure** is an alias of a module or namespace written without a name of
its own, such as `:: alias module Foundation`. It declares, in the scope where
it is written, one name for each declaration its target exports, as if an alias
had been written for each. For an imported module, that means its explicit
exports; for a namespace of your own module, every declaration in it. An
exported namespace becomes a namespace of your own holding aliases. Exposed
names collide like written ones, and an exposure is never exported. See
[Zax namespaces and modules](namespaces-and-modules.md#exposing-an-imports-names).
A [partial exposure](#partial-exposure), written `Path :: expose partial`,
makes a partial visible instead.

## First construction

**First construction** is `.=` applied to a place that is declared but still
empty: a result slot without an initializer, or a constructor member under
explicit construction control. It means what the same source would mean as a
declaration initializer and needs no replacement permission. A later `.=` on
the now-live place is reconstructive replacement. See
[Zax construction, replacement, and destruction](construction-and-destruction.md#construct-into-an-existing-place-with-dot-equals).

## Flow label

A **flow label** is a separately shaped name category that names eligible
entry, completion, or exit points of a flow construct. Most labels name one
complete flow statement. A tested runtime-selection case label additionally
names its test entry for `continue`, body entry for `goto`, and current-case
completion for `next`. A transfer-only case label has no test entry: it names
body entry for `goto` and current-case completion for `next` while active.

A flow label is not an ordinary identifier and does not share ordinary-identifier
lookup. See
[Zax core flow control](core-flow-control.md#flow-labels-and-transfer-targets)
and [Zax switch, case, and default](switch.md#labels-and-target-visibility).

## Forward anchor

A **forward anchor** is a promise, written before the name's declaration, that
one name will be declared exactly once later with a stated category. The later
completion has the same scope, name, and category. It is a direct declaration,
an import for `forward module`, an exact alias, or a declaration supplied by an
exposure. Source between the two can already name it, while checks that need
the completed declaration wait. Besides the category, a forward may carry only
`shadowable`. See
[Zax declarations and bindings](declarations-and-bindings.md#forward-anchors).

## Forwarded result sequence

A **forwarded result sequence** is a callable's bare result sequence used
directly as inputs, as in `consume(produce())` or `produce() |> consume()`.
Labeled results first bind the parameters with exactly their labels, and the
rest take positions under ordinary call rules. A single result in argument
position is one expression value, not a forwarded sequence. See
[Zax function invocation](function-invocation.md#how-forwarded-results-find-their-parameters).

## Gated place, grant, and governing mutex

A **gated place** may be held by several threads, so no thread reads or writes
it without a lock. A **grant** takes that lock and gives access for as long as
the granted path lives, as in `entries : & = grant cache`. Each gated place
has one **governing mutex**, fixed by its declaration: `gated(...)` on a member
or global, or the control block of a `threaded` pointer. See
[Zax threading](threading.md#sharing-a-value-gates-and-grants).

## Generic

A **generic** is a function, operator, or type written once that the compiler
processes again for each distinct set of compile-time inputs. It takes a type
as an ordinary argument or declares a `$` list:

```zax
identity$ final : (UseType : type)(result : UseType)(value : UseType) = {
  return value
}
```

Nothing generic exists at runtime. See [Zax generics](generics.md).

## Hook point

A **hook point** is a type member, declared with `partial`, whose type's
`abstract` roles may be fulfilled by any number of the type's partials. Its
type must be a type, not a contract. The type calls the roles, and
each call runs every fulfillment; if no partial fulfills a role, the compiler
removes the call. It is the only route by which a type's own code reaches its
partials. See
[Zax partials](partials.md#hooks).

## Host world

The **host world** is the copy of a program that runs on the build machine
while compiling. It has its own globals, its own `___`, and its own memory,
separate from the target program's. It affects the target program only through
the plain values its compile-time work produces. See
[Zax compile-time code](compile-time-code.md#two-programs-from-one-source).

## Indirection level

An **indirection level** is one pointer or reference layer between an access path
and a value or another pointer/reference value.

Each level may have its own place and access qualifications. See
[Zax qualifiers](qualifiers.md).

## Identity boundary

An **identity boundary** separates types that are not interchangeable even when
their representation is the same. Assignment, argument passing, return, and
operator matching cross it only through declared projection, admission, or a
direct bridge. See
[Zax identity types](identity-types.md#identity-boundary-and-underlying-type).

## Identity type

An **identity type** is a distinct outer type based on an existing underlying
type. Its declaration explicitly chooses admission and an exposed or opaque
underlying surface. See [Zax identity types](identity-types.md).

## Import definition

An **import definition** is the type named after `import`. Its members describe
what to import, and naming a type without the required members after `import`
is an error. The definition may be a named type or an anonymous
`:: type { ... }` written in place. It is not itself a module. See
[Zax namespaces and modules](namespaces-and-modules.md#import-definitions).

## Import injection

**Import injection** inserts declarations into one new generative module
instance before that module's own source resolves. Injected declarations use
target-module ownership and collision rules while retaining lexical access to
the injection site. See
[Zax namespaces and modules](namespaces-and-modules.md#inject-declarations-before-module-source).

## Incidental label

An **incidental label** is a parameter or result label marked
`[<label=incidental>]` because it carries no routing meaning, such as a
conventional `result`:

```zax
addUp final : (result [<label=incidental>] : Integer)(left : Integer, right : Integer) = {
  return left + right
}
```

It never matches a label implicitly when results are forwarded, so it never
moves a result or raises the single-result intent error. Explicit labels,
routing groups, and reshape labels still name it. See
[Zax function invocation](function-invocation.md#incidental-labels).

## Instantiation

An **instantiation** is the concrete function or type a generic produces for
one set of completed compile-time arguments, such as `MyPair$(Integer, String)`.
The same generic with the same completed arguments is the same instantiation
wherever it is written. See
[Zax generics](generics.md#when-two-instantiations-are-the-same).

## Integer realization

**Integer realization** checks an uncommitted integer's mathematical value and
sign intent against one selected concrete integer type, then creates that value
directly in the selected type.

It is not conversion from a hidden `Integer` and introduces no runtime range
check. See [Zax integer literals and realization](integer-literals.md).

## Interior pointer

An **interior pointer** is an ordinary `strong` or `weak` pointer whose target is
a direct member of a managed allocation rather than its root:

```zax
engine : Engine * strong = inner car.engine
```

It shares the allocation's control block and keeps the whole allocation alive.
It can never become blockless `unique`. See
[Zax pointers and arenas](pointers-and-arenas.md#interior-pointers).

## Intent acknowledgement

An **intent acknowledgement** confirms that the compiler's defined but
suspicious interpretation is deliberate:

```zax
intent<terminal-source-reuse>{
  resource.releaseRemainingHandle()
}
```

It grants no capability and cannot make invalid source valid. See
[Zax intent acknowledgements](intent-acknowledgements.md).

## Literal phrase and payload

A **literal phrase** is the one quoted lower-case word declared by an
`operator literal`. At a use, a quote delimiter attaches directly to that name
or qualified path.

The **literal payload** is the admitted UTF-8 source content between delimiters,
after any implicit adjacent or explicit `<|>` source merge and before the
selected literal operator interprets it. Zax performs no built-in escaping or
normalization.

See [Zax literal source and literal operators](literal-source-and-operators.md).

## Literal source merge and literal join

A **literal source merge** combines adjacent payload segments that resolve to
one literal declaration. `<|>` is its optional explicit spelling.

A **literal join** uses overloadable `<+>` to combine already parsed, concrete
constant results during compilation. Merge changes parser input; join invokes
each parser independently and then performs a value operation.

## Uncommitted generic result

An **uncommitted generic result** is a scalar literal declaration slot whose one
concrete result type is selected from payload, candidate-hole, sign-intent, and
suggestion facts before the literal body is processed and invoked.

It is generic specialization state, not an anonymous type or runtime value.
Unlike an ordinary [generic](generics.md) result, it may take its type from any
candidate hole. See
[every invocation has one concrete result](literal-source-and-operators.md#every-invocation-has-one-concrete-result).

## Lifecycle operation

A **lifecycle operation** establishes, transitions, or ends a value or member
lifetime.

Ordinary `+++`, contextual `+++ replacement`, `---`, and the compiler-owned
generated replacement skeleton participate in lifecycle operations. An
arbitrary operator is not a lifecycle operation merely because it uses `=`.
See [Zax construction, replacement, and destruction](construction-and-destruction.md).

## Life path

A **life path** bounds the existence of one or more instances. Every instance is
constructed, lives, and is destroyed within a life path and never outlives it.

Paths may be lexical, structural, conditional, or dynamically owned. See
[Zax lifetimes and references](lifetimes-and-references.md#start-with-a-life-path).

## Loan

A **loan** is the stance of a reference through which the value as a whole
can never be copied, moved, or taken: the owner keeps the value. The value's
members follow their own declared stances. Through a `readonly` loan a member
can only be copied; through a `writable` loan a member can also be changed,
moved, or taken, as its own stance allows. A reference parameter is a loan
when it is written `loan &`, and a receiver is a loan in a version with no
receiver stance. A local reference bound to one value takes its stance from
that value:

```zax
show final : ()(input : MyType readonly loan &) = {
  keep(input)   // error if keep takes MyType by value: input is on loan
}
```

Anything made from a loan that can reach the whole value is also a loan.
A call written `as loan` can use only functions that take a loan. A value
declared `loan` is [pinned](#pinned-value). `loan` is never a by-value
parameter's `via` stance and never appears in a
[transfer list](#transfer-list). See
[Zax transfer stances](transfer-stances.md#loan).

## Local

**`Local`** is the protected namespace that each source file has for names only
that file can use. It acts as a second root for the file: lookup searches it
together with the module root as one scope, so a `Local` name and a root name
collide. Only the names are limited to the file. The declarations exist for the
whole program: a value of a `Local` type can leave the file, and an alias
written outside `Local` can give a declaration a module-wide name.
`Local` is written only at a file's top level, is never exported, and does not
carry into included files. See
[Zax namespaces and modules](namespaces-and-modules.md#file-local-names-local).

## Minted implementation

A **minted implementation** is one callable body after it has been checked
against its own implementation prototype and its internal operations have been
selected. A compatible visible prototype may adapt call-boundary setup and
outward presentation but does not reprocess or remint that body.

A generic is different: its body is processed once per distinct set of
compile-time inputs, and each instantiation becomes a separate minted
implementation.

See
[Zax function invocation](function-invocation.md#minted-implementation-model).

## Module instance

A **module instance** is one generative import of resolved source under one
complete injection environment. It owns an isolated `Module` root, declarations,
and module state. Equal import inputs do not merge instances; exact injected
aliases may deliberately share particular declarations or dependencies. See
[Zax namespaces and modules](namespaces-and-modules.md#generative-imports-and-injection).

## Namespace

A **namespace** is a named declaration scope owned within one module instance.
It may be declared at module root or inside another namespace and may be reopened
by owner-authorized source. It is not a function-, block-, or type-local lifetime
container. See
[Zax namespaces and modules](namespaces-and-modules.md#namespaces-organize-one-module).

## Mixfix operator

A **mixfix operator** is one complete overloadable operation selected from an
expression-tree pattern containing several recognized operator components and
operand holes.

```zax
a[b] = c
```

A direct mixfix may consume the index and assignment nodes as one operation.
Complete behavior is defined by [Zax mixfix operators](mixfix-operators.md).

## Mixfix-consumption barrier

A **mixfix-consumption barrier** is a resolved source node that a user mixfix may
accept as a completed operand-hole value but may not consume as one of its key
components.

Exact Boolean short-circuit operations are barriers because consumption would
erase their conditional runtime evaluation. Compiler-owned lifecycle and flow
boundaries may be barriers or noncomponents for their own reasons. This differs
from signature protection.

## Moved-from state

A **moved-from state** is the state a value is left in after its `move`
operation runs. The value is still fully usable: every ordinary operation
still works, though the value may now be empty. It is still destroyed later
at the end of its scope. See
[Zax transfer stances](transfer-stances.md#move).

## Native endianness

**Native endianness** is the active byte order of the environment whose execution
semantics are currently in effect.

It is distinct from **compiler-host endianness**, the byte order of the
environment running the compiler, from **target endianness**, the byte order
selected for generated target behavior, and from the absolute orders **big
endian** and **little endian**. See [Zax endianness](endianness.md).

Every concrete intrinsic scalar specialization has absolute little or big
endianness. Native or "agnostic" describes a selector resolved before a concrete
type exists, not accepted source syntax or per-value runtime state.

## Native representation

A scalar type has a **native representation** when the applicable CPU provider
classifies its format as directly represented by the CPU. This does not promise
that every operation has a direct instruction or one uniform cost. See
[Zax integers](integers.md#native-representation-and-software-emulation) and
[binary floating-point support](floating-point-scalars.md#environment-support).

## Nothing instance and Nothing policy

A **Nothing instance** is the per-concrete-type semantic target used by vacant
pointers and receiverless type calls. It is not a universal `Nothing` type or a
source-level null value.

A type's **Nothing policy** selects compiler-prepared readable backing, trapping
access, or dedicated custom backing prepared by `+++ final once`.
Defined types default to readable backing. Built-in types use one canonical
trapping policy across modules.

A **prepared Nothing representation** is the compiler-established member
representation used for readable compiler backing. It does not imply ordinary
construction of the complete enclosing type.

A **custom Nothing instance** has dedicated type-owned storage and is intended
for receiverless type calls. A **trapping Nothing policy** retains presence
testing but requests target-supported trapping on dereference or member access.
When the target lacks the needed trap, Zax does not insert universal software
checks and an access relying on that trap has undefined behavior.

See [Zax Nothing instances](nothing-instances.md).

## Observable effect

An **observable effect** is anything a computation does that is visible outside
it: output, file or device access, reading the clock, or changing state that
outlives the call. Work with no observable effect may be pre-computed under the
`auto` execution policy without changing the program's meaning. See
[Zax compile-time code](compile-time-code.md#auto-stays-invisible).

## Owner and borrower

An **owner** holds its own value: a local variable or member, a by-value
parameter (the function owns it), or the value an owning pointer points to.
An array's owner also owns its elements. A **borrower** reaches a value
someone else owns: a reference, a raw pointer that holds only an address, a
slice, or the receiver `_`.

The owner of a value decides how much of it to give up: the owner of a `copy`
value may write any stance on it, and the owner of a `move` value may also
write `as last`. The exception is a borrowing raw pointer, whose owner may not
write `as move` or `as last` on the pointer itself, because it holds nothing to
hand over. A borrower may write only the stance it was given:

```zax
remember final : ()(input : MyMessage copy &) = {
  keep(input)                // fine: input was given copy
  keep(input as last)        // error: a borrower can't take more than it was given
}

message : MyMessage
keep(message as last)        // fine: message's owner may write as last
```

Lending is always allowed, for owners and borrowers alike. See
[owners and borrowers](transfer-stances.md#owners-and-borrowers).

## Opaque owner and observers

An **`OpaqueOwner`** retains one managed ownership or weak relationship,
including a pointer's interior target, while hiding typed access.

An **`OpaqueObserver`** is a possibly vacant, nonowning type-erased pointer. An
**`OpaqueReferenceObserver`** is a non-vacant type-erased reference bound to
one fixed place; recovering a typed reference from it can still fail, so
recovery gives an optional reference unless an `is recoverable as` test or a
`safe<opaque-type>` claim establishes that the recovery fits.

All preserve private exact type/origin/capability facts for safe recovery
without creating an arbitrary “any” value. See
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#type-erased-ownership-and-observation).

## Normal completion

**Normal completion** is relative to the construct being discussed. A body
normally completes when it reaches its end without an abrupt transfer or panic;
that completion runs any applicable post operation and satisfies required state.

`break`, `continue`, `next`, `goto`, and `return` are abrupt relative to
enclosing flow bodies. An explicit `return` may still be a normal function exit,
as opposed to panic or non-completion, and must satisfy the function's result
obligations. See
[Zax core flow control](core-flow-control.md),
[Zax function invocation](function-invocation.md), and
[Zax construction, replacement, and destruction](construction-and-destruction.md).

## Pack

A **pack** is the group of arguments a [variadic parameter](#variadic-parameter)
receives, held as separate bindings under one name. Its count is known while
compiling. A pack is not one value, array, or tuple, even when every item has
the same type. Writing `from items` contributes its items where values are
expected. A function may also return a result pack or hold one in a local pack
declaration.
See [Zax variadics](variadics.md).

## Panic

A **panic** blocks the operation that encountered its condition. A matching
helper may repair the condition and let that same operation resume and complete;
otherwise the process crashes gracefully.

Panic never skips the operation, returns a substitute, unwinds scopes or
completed members, rolls work back, or returns partial lifecycle state to
ordinary execution. See
[Zax safety and analysis](safety-and-analysis.md#panic-boundary).

## Owning raw pointer

An **owning raw pointer** is a raw pointer declared `move` or `last`, as in
`owner : MyValue * last = @`. It owns one allocation and frees it when the
pointer ends or is replaced, unless the pointer is vacant. Whether a raw pointer
owns is decided by its stance alone. A raw pointer declared `copy` or `loan`,
or with no stance, only borrows an address. Copying an owning raw pointer's
address with `owner.` makes a borrower and leaves ownership where it is;
`as last` hands ownership over and leaves the source vacant.

See
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#owning-raw-pointers).

## Operand hole

An **operand hole** is one expression position in a mixfix tree skeleton. Source
at that position resolves as a complete ordinary expression and supplies one
mixfix input.

See [Zax mixfix operators](mixfix-operators.md#trees-components-and-holes).

## Operator component

An **operator component** is one recognized pre-unary, post-unary, binary,
circumfix, call, index, or phrase form fixed inside a mixfix tree skeleton.

Consumed components do not execute independently when the mixfix is selected.
See [Zax mixfix operators](mixfix-operators.md).

## Operator form

An **operator form** is the general category for a language-recognized symbolic,
phrase, circumfix, call/index, or mixfix operation when the exact source category
does not matter.

## Operator phrase

An **operator phrase** is an operator form written as one or more exact words
rather than a punctuation-only symbol:

```zax
ready := left logical nand right
converted := source as DestinationType
```

A phrase is not a second dispatch mechanism; it uses the shared callable and
operator model. See [Zax operator phrases](operator-phrases.md),
[Zax operators](operators.md#operator-phrases), and the
[operator catalog](operator-catalog.md#operator-forms).

## Optional wrapper and boxed value

An **optional wrapper** is one live `T?` value whose state is absent or present.
When absent, it contains no live boxed value. When present, it owns exactly one
live **boxed value** of type `T`.

The wrapper and boxed value have separate lifetimes and qualifications. Postfix
optional access crosses the wrapper boundary and produces access under the boxed
qualifications after presence proof. See
[Zax optional values](optional-values.md).

## Phrase word

A **phrase word** is one canonical word in an operator phrase. It matches
`[a-z][a-z0-9]*`: an ASCII lower-case letter followed by ASCII lower-case letters
or digits.

The complete word and presentation rules are owned by
[Zax operator phrases](operator-phrases.md#exact-finite-forms).

## Phrase component

A **phrase component** is one contiguous exact word sequence participating as an
operator or as one component of a
[mixfix](mixfix-operators.md#phrase-components) skeleton.

A component carries exactly one fixity: pre-unary, post-unary, or binary.

## Phrase fence

A **phrase fence** is explicit local source requiring one exact phrase component:

```zax
foo 'bar'
```

It eliminates identifier, keyword, literal, and differently worded phrase
interpretations for the fenced words. It does not group, add a precedence
boundary, or select an implementation. See
[Zax operator phrases](operator-phrases.md#exact-phrase-fencing).

## Protected form

A **protected form** is an exact operator form that user code cannot declare for
any receiver, such as `as move`, `target size of`, `unsafe cast`, or `outer cast`.
Protecting a form holds it for the language even when some of its domain
behavior remains future work.

A protected form differs from a
[protected intrinsic signature](#protected-intrinsic-signature), which leaves the
same spelling open for programmer types. The protected forms are listed by the
[operator catalog](operator-catalog.md#protected-forms).

## Operator-attachment intent error

An **operator-attachment intent error** occurs when whitespace, adjacency, or
grouping presents another fixity or number of operator applications than the
programmer intends.

```zax
!!value   // cannot mean two independent ! applications
!(!value) // corrected through grouping
```

It is repaired through ordinary source presentation, unlike a confusable-form
intent error.

## Ordinary syntax rejection

**Ordinary syntax rejection** means source that matches no legal production. The
parser reports the legal token or construct expected at that point.

The language does not enumerate every unrelated thing a programmer could write,
and this is distinct from a semantic error or a deliberate intent or layout
error.

## Parameter slot

A **parameter slot** is one ordered input position declared by a callable
prototype.

Positional, named, omitted, or routed source input may bind the slot. The slot is
complete before the callable body begins. See
[Zax function invocation](function-invocation.md).

## Partial

A **partial** is a named, add-only contribution of declarations to an existing
concrete type. Its additions are visible only where a scope exposes the partial,
and the type's `seal` clause decides which kinds of addition are allowed. A
partial's name identifies the contribution; it is not a type. See
[Zax partials](partials.md).

## Partial exposure

A **partial exposure**, written `Path :: expose partial`, makes one partial's
additions visible from that point to the end of the enclosing block, including
nested blocks. Without an exposure, a partial's names are not visible, and its
candidates take no part in selection. See
[Zax partials](partials.md#making-a-partial-visible).

## Partially finished

An array or slice is **partially finished** when some of its elements were
given `last` while staying in place. It can no longer be copied, moved, or
passed as a whole, and only elements the compiler can prove unfinished may
still be used:

```zax
consumeAll(messages[2..<5] as last)
messages[0].send()        // fine: element 0 is proven unfinished
other := messages         // error: messages is partially finished
```

`take` avoids this by removing the elements instead. See
[finishing elements in place](arrays-and-slices.md#finishing-elements-in-place).

## Pinned value

A **pinned** value is one declared `loan`: nothing is ever built from it, so it
is never copied, moved, or finished, and it keeps the same address for as long
as it exists. It can still be used and lent, and its members follow their own
stances:

```zax
device : MyDevice loan = openDevice()
configure(device)          // fine if configure takes MyDevice loan &
keep(device)               // error: nothing may be built from device
```

A pinned value under an owning pointer stays pinned while the pointer moves.
The type's Nothing instance is pinned too, so a call on the type lends it.
Pinned array elements forbid any operation that could relocate them, such as
growing a resizable array into new storage. See
[pinned values](transfer-stances.md#pinned-values).

## Place

An **instance place**, usually shortened to **place**, is the stable typed
position within a life path through which a resident instance is reached.
Replacing a varying place changes which resident instance that place exposes
without ending the place itself.

Place replacement is distinct from changing the contents of the value already
stored there. See [Zax qualifiers](qualifiers.md) and
[Zax lifetimes and references](lifetimes-and-references.md#life-path-instance-place-and-resident-instance).

## Poisoned global

A global is **poisoned** when a `threaded` entry point can reach it through
the functions it calls. The term comes from the "fruit of the poison tree":
the global is affected by where it is reached from, not by its own
declaration. A poisoned global must be gated. See
[Zax threading](threading.md#the-fruit-of-the-poison-tree).

## Pointee

A **pointee** is the place or value targeted by a pointer.

The binding storing a pointer and its pointee are distinct qualification layers.
A vacant pointer semantically targets its pointee type's Nothing instance.
Unchecked pointer dereference may mechanically bind a reference to that special
backing; the reference itself has no vacancy state.

## Post operation

A **post operation** is the construct-specific flow-header section that runs on
normal completion, and on a `next` transfer, while header bindings remain alive.

`break`, `continue`, `goto`, and `return` skip it when they cross that phase. It
is ordinary work, not a destructor or guaranteed cleanup hook. See
[Zax core flow control](core-flow-control.md).

## Projection

A **projection** creates an access path to part of a value, such as member access
through a container.

A projection derives capabilities from the path used to reach the containing
value. Complete projection behavior belongs with the relevant language concept.

An **identity projection** is a separate qualified use: an explicit conversion
from an identity value to its immediate underlying type. It does not mean member
access and need not create an access path. Documentation uses the qualified term
when that distinction matters; see
[Zax identity types](identity-types.md#identity-projection).

A **preferred projection** lets a container stand in for one of its
stored members when the surrounding expression already expects that member's
type. The member is declared `preferred`; data publication through `own` is an
independent choice:

```zax
Car :: type {
  engine preferred : Engine
}

tune(car) // `tune` expects Engine, so `car.engine` may be selected
```

This projection travels from container to member. It helps bind an already
known destination; it does not search the member for functions or operators.
See [Zax composition](composition.md#expected-type-projection-with-preferred).

## Published member path

A **published member path** is a shortened access path that `own` makes
available for a contained stored instance member. It is not another declaration
or another storage location:

```zax
car.rpm        // published path
car.engine.rpm // physical path to the same Integer
```

A published path has the visibility of the inner member it names. Declaring
the `own` member `private` hides the physical path, not the published one.

Both paths reach the same place and therefore the same resident instance,
lifetime, and qualifications. See
[Zax composition](composition.md#publishing-stored-data-with-own).

## Outward declaration

An **outward declaration** is a declaration marked `outward` inside a branch,
which belongs to the scope around the nearest enclosing `if`, `switch`, or
`scope` instead of to the branch. Every path that reaches later code must
declare it exactly once:

```zax
if useLarge {
  limit outward final : Integer = 1000
} else {
  limit outward final : Integer = 10
}
```

See [Zax declarations and bindings](declarations-and-bindings.md#outward-declarations).

## Outer cast

An **outer cast** starts with a reference or pointer to a stored member and
gives a reference or pointer to a container that holds it:

```zax
car : Car readonly loan & = engine outer cast Car.engine
possibleCar : Car readonly loan & ? = engineView dynamic outer cast Car
```

Plain `outer cast` requires a proof required by the selected language contract
(the language's analysis rules, unrelated to a Zax `contract` declaration), or
a `safe<exact-origin>{...}` claim, and returns a non-optional reference, or a
same-role pointer for a pointer operand, without a run-time check. On an
ordinary member it names a member path, or a type that holds the member's type
in exactly one place; on a contract lens it names the original type.

**`dynamic outer cast`** checks at run time, using what the operand carries:
a [containment path](#containment-path), a dynamic
[contract lens](#contract-lens)'s dispatcher, or a managed pointer's control
block. It names a type. A reference operand produces an optional reference,
and a pointer operand produces a same-role pointer that is vacant on failure.
An outer cast of a `strong`, `weak`, or `unique shareable` pointer keeps its
ownership role and control block. See
[Zax containment paths](containment-paths.md#outer-casts).

The word `outer` has a separate contextual type use inside a type's abstract
role, where it denotes the type of the container that fulfills the role. A contract's
roles cannot use it. See [abstract roles and explicit fulfillment](composition.md#abstract-roles-and-explicit-fulfillment).

## Protected intrinsic signature

A **protected intrinsic signature** is an exact operator signature whose every
operand belongs to a closed intrinsic family. User declarations cannot replace
it or claim a currently unavailable all-intrinsic combination.

Protection preserves predictable primitive behavior and future language
evolution. A mixed signature containing a custom operand remains extensible.
Examples include exact `Boolean` logical phrases, scalar arithmetic and
conversion, `->` calls on pointers such as `->alive()`, and `inner` applied to a
pointer-rooted member path. See
[Zax operators](operators.md#protected-intrinsic-domains).

## Receiver anchor

A **receiver anchor** is the operand hole whose resolved type owns and supplies
type-defined discovery for a mixfix declaration.

Other holes affect viability but do not contribute type-defined mixfix
declarations. See [Zax mixfix operators](mixfix-operators.md#receiver-anchor).

## Receiver operand

The **receiver operand** is the implicit operand representing the instance on
which a type-defined function or operator acts.

Use the complete term where context permits. "Receiver" alone has other
meanings, and "receiver object" incorrectly suggests an object-oriented model.

All three qualifier axes may constrain a receiver operand. See
[Zax qualifiers](qualifiers.md#receiver-operands).

## Receiverless type call

A **receiverless type call** invokes a `once bound` declaration through its
containing type rather than through an instance expression:

```zax
MyType.inspect()
```

`_` identifies the type's Nothing instance, `?_` is false, and that receiver
is used as `copy`. An instance-qualified call to the same declaration uses
its actual receiver. See
[Zax Nothing instances](nothing-instances.md#receiverless-and-instance-calls).

## Receiver stance

A **receiver stance** appears on two sides of a call to a type's function or
operator. A function may declare one after its signature, as in
`publish final : ()() deep`, and a call may write one on its receiver, as in
`(document as deep).publish()`. The call's stance comes from the call, never
from the variable's declaration:

```zax
document : Document deep
document.publish()             // no stance written: uses the version with no
                               // receiver stance, which lends document
(document as deep).publish()   // the deep version
```

The receiver is a parameter bound implicitly. A function declared with no
receiver stance takes the receiver as a [loan](#loan) and accepts any call;
declaring `loan` explicitly declares the same function. A call with no stance
written counts as `copy` where the receiver allows a copy, and otherwise lends
it. Among the versions whose stance the written stance allows, the closest
wins, and a `last` version never serves a call written `as move`. A call on the
type lends the type's pinned Nothing instance, so it uses the version with no
receiver stance. A function's receiver stance is separate from its
parameter and result stances. See
[Zax transfer stances](transfer-stances.md#receivers).

## Redundant-structure intent error

A **redundant-structure intent error** occurs when source supplies two competing
mechanisms for one structural role, such as explicit `\` where an open delimiter
or recognized separator already continues the newline.

The remedy is to remove the redundant marker. This is distinct from harmless
explicit source that merely repeats information.

## Result-routing group

A **result-routing group** evaluates one producer, then maps or discards its
ordered results through explicit source-result and destination cursors.

The producer executes once. See
[Zax function invocation](function-invocation.md#result-routing-groups).

## Result shape

A **result shape** is one ordered sequence of zero or more result slots declared
by a callable prototype. The ordinary success outcome has its complete ordinary
result shape; each exceptional outcome has its one named payload shape.

Several results are not implicitly one tuple or structural value. See
[Zax function invocation](function-invocation.md#result-slots).

## Result slot

A **result slot** is one ordered output position declared by a callable
prototype.

An ordinary slot begins as an output obligation and must contain one complete
value whenever success is selected. A result initializer may opt into
construction before body entry; that constructed/unconstructed entry state
participates in compatible prototype behavior. An exceptional slot begins
unconstructed and is constructed only when its outcome is selected. See
[Zax function invocation](function-invocation.md#result-slots).

## Provisional result

A **provisional result** is a live result instance whose completion outcome has
not yet committed it to an outer destination. Its current provisional owner
must destroy it if another outcome is selected.

Successful mapping transfers that cleanup responsibility outward, including
when several calls elide into final destination storage. See
[Zax exceptional result flow](except.md#conditional-result-elision).

## Reshape

A **reshape** is a no-storage, directional declaration mapping source member
paths to destination member paths for `-<>-` transformation, callable results
to inputs, or exceptional outcome labels to other exceptional labels.

It has no runtime instance or anchor. Explicit entries use source-to-destination
order, and reversing a map requires another declaration. A use accepts one
inline mapping or one named/anonymous reshape declaration; reshape entries never
use commas. See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#reusable-mapping-with-reshape).

## Reconstructive replacement

**Reconstructive replacement** is the protected `.=` transition that ends one
complete mutable or immutable value lifetime and establishes a successor in the
same storage.

The compiler owns the complete lifecycle skeleton. It selects a replacement
constructor when a viable customization exists; otherwise it uses the generated
fallback of enclosing `---` followed by ordinary `+++`.

It requires a varying place through a declaration-side varying, writable access
path. A final place or readonly path cannot select it. On an empty result slot
or an empty explicitly controlled constructor member, `.=` instead performs
first construction, which needs none of those permissions. See
[Zax construction, replacement, and destruction](construction-and-destruction.md#reconstructive-replacement)
and [Zax qualifiers](qualifiers.md#reconstructive-replacement).

## Replacement constructor

A **replacement constructor** is an optional type-defined customization selected
within the compiler-owned reconstructive-replacement operation.

It is written with contextual `+++ replacement`. When selected, it runs instead
of the generated fallback's enclosing `---` followed by ordinary `+++` and may
recycle the previous representation and resources while establishing the
complete replacement instance. Like an ordinary constructor, it declares no
results; the `.=` expression produces access to the replaced place. Protected
`.=` supplies its direct or positional/named packet inputs. Complete behavior is defined by
[Zax construction, replacement, and destruction](construction-and-destruction.md#custom-replacement).
The qualification boundary is defined by
[Zax qualifiers](qualifiers.md#reconstructive-replacement).

## Referent

A **referent** is the place or value reached through a reference.

The binding storing a reference and its referent are distinct qualification
layers.

## Reference binding

A **reference binding** permanently associates one reference instance with one
instance place. The resident instance in a varying place may be renewed, but the
reference never retargets to another place.

See
[Zax lifetimes and references](lifetimes-and-references.md#references-never-rebind).

## `requires` clause

A **`requires` clause** is a compile-time `Boolean` expression over a generic's
compile-time inputs that decides whether a declaration accepts them:

```zax
MyRing$(capacity : Integer) requires capacity > 0 :: type { }
```

See [Zax generics](generics.md#requires-clauses).

## Resident instance

The **resident instance** is the completely constructed instance currently
available through an instance place.

A varying place may expose successive resident instances. Do not use this term
for `_` merely because a type-defined body is executing; that established role
is the **current instance**. See
[Zax lifetimes and references](lifetimes-and-references.md#life-path-instance-place-and-resident-instance).

## `self` result

A **`self` result** is a reference result declared `self`, such as
`result self : Engine &`, so that calls can be chained. Every `return` hands
back the receiver.

The result is the caller's variable exactly as the caller wrote it. Whatever
the caller may do with that variable, it may do with the result: the stance
written on the call, the variable's declared stance, any [loan](#loan) it was
reached through, and its qualifiers all still apply.

A `self` result is written with only its type, `&`, and optionally `#`; a
stance or qualifiers on it are errors. Like any result, it must be used unless
it is marked `#`. The generated `=` returns a `self` result, so
`first = second = third` behaves like `second = third` followed by
`first = second`; its `#` lets `a = b` stand alone as a statement. See
[Zax function invocation](function-invocation.md#receiver-origin-self-results).

## Safety claim

A **safety claim** is a `safe<category>{...}` enclosure in which the
programmer vouches for a fact the compiler could not prove, about state the
language tracks:

```zax
safe<distinct-element>{
  dispatch(inbox[2 * i + 1] as last)
}
```

A false claim has undefined consequences. Operations whose safety depends on
something the language does not track use `unsafe` instead. See
[Zax safety and analysis](safety-and-analysis.md#vouching-for-safety-safe).

## Sendable

A value is **sendable** when everything it reaches is safe to use on another
thread: state it fully contains, or state that is gated. A parameter declared
`sendable` accepts only such values, which is how code moves a value to another
thread. See [Zax threading](threading.md#sending-a-value-sendable).

## Semantic error

A **semantic error** is source that parses successfully but violates a type,
target, name-resolution, lifetime, or completion rule.

It is distinct from ordinary syntax rejection and from a deliberate intent or
layout error. The violated rule and its behavior remain with the applicable
concept owner.

## Scalar format

A **scalar format** is the complete type-level interpretation of one scalar's
logical bits and storage envelope. Applicable properties include width,
signedness, coefficient scale, exponent/fraction partition, value encoding,
endianness, valid patterns, non-value bits, and normalization.

Scalar format is distinct from public type identity, target support, operation
cost, and ABI compatibility. See
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md#scalar-compatibility),
[fixed-point scalars](fixed-point-scalars.md), and
[floating-point scalars](floating-point-scalars.md).

## Sealed type

A type is **sealed** to a category of addition when [partials](partials.md)
may not add that kind of declaration to it. A type's `seal` clause opens or
closes each category: `callable`, `nested`, `once`, `storage`, and `module`.
By default, storage is sealed and the other additions are open. Language-provided
types are sealed to storage and open to added functions. See
[what a type allows others to add](partials.md#what-a-type-allows-others-to-add).

## Short-circuit operator

A **short-circuit operator** has language-defined evaluation in which an earlier
operand result may determine that a later runtime operand is not evaluated.

The skipped operand still resolves and validates at compile time. Short-circuit
behavior is not general laziness: the language fixes which operand may be
skipped, and a user overload does not receive an arbitrary unevaluated
expression.

## Significant label

A **significant label** is a parameter label marked `[<label=significant>]`.
Every value supplied to that parameter must show the parameter's name, for
example through an explicit label, a variable or member with that name, a
decomposed member, or a result with that label:

```zax
publish final : ()(body : String, caption [<label=significant>] : String) = {
}

publish(myBody, caption: "Greeting")   // fine
publish(myBody, "Greeting")            // error: nothing names caption
```

A computed value, a conversion, or a result whose label is incidental shows no
name, so it needs an explicit label. The name is checked, never used to route.
An unmarked label is descriptive,
the default; see [incidental label](#incidental-label) for the third marking
and [Zax function invocation](function-invocation.md#significant-labels).

## Software emulation

**Software emulation** implements a scalar operation through several native
operations or automatically supplied helper behavior when the CPU does not
natively represent or directly operate on the requested width.

A **software fallback** is a type-selection result that uses software emulation
because no native candidate satisfies the request. See
[Zax integers](integers.md#native-representation-and-software-emulation) and
[floating-point environment support](floating-point-scalars.md#environment-support).

## Shareable unique pointer

A **shareable unique pointer** has exclusive ownership and a dormant control
block reserved for entry into local or threaded strong/weak ownership.

It is written `T * unique shareable`. See
[Zax pointers and arenas](pointers-and-arenas.md#shareable-unique-ownership).

## Specialization

A **specialization** is one of several declarations of a generic under one
name, distinguished by constraints. The declaration whose constraint terms are a
strict superset of another's wins. Intrinsic families also use the word for one
concrete member, such as a 57-bit integer specialization. See
[Zax generics](generics.md#specializations).

## Threaded

`threaded` marks something several threads use. On a pointer layer, as in
`MyCache * strong threaded(MyMutex)`, it makes the counts atomic and gates the
pointee. On a global, it keeps the global gated on every thread. On a
function, it marks a thread entry point. See [Zax threading](threading.md).

## Strong and weak pointers

A **strong pointer** participates in shared ownership and keeps its allocation
root alive. A **weak pointer** observes that ownership without keeping it open.

Weak-to-strong construction may fail and produce an empty strong pointer.
A `threaded` strong or weak pointer may be held by several threads: its counts
are atomic and its pointee is gated. See
[Zax pointers and arenas](pointers-and-arenas.md#threaded-shared-ownership).

## Suggested commitment

A **suggested commitment** is the concrete type a generic literal result selects
when no destination or candidate hole supplies another type. It is considered
before realization and range checking; it is not an already selected type and
does not itself establish sign intent.

## Unicode scalar and grapheme cluster

A **Unicode scalar** is a code point from `U+0000` through `U+10FFFF`, excluding
the surrogate range `U+D800..U+DFFF`. `Rune` represents one scalar.

A **grapheme cluster** is a presentation-oriented sequence that may contain
several scalars while being displayed as one perceived character. It is not one
`Rune`, and Zax strings do not implicitly normalize or validate grapheme
presentation. See [Zax strings and characters](strings-and-characters.md).

## Union-admissible type and union lens

A **union-admissible type** has passive storage that may be overwritten, copied
as part of complete union backing, and abandoned without bypassing required
lifecycle, ownership, reference-binding, or placement work.

A **union lens** is one named offset-zero typed interpretation of complete
untagged union backing. It is not an independently constructed resident member
and does not become active. See [Zax unions](unions.md).

## Symbolic operator

A **symbolic operator** is an operator whose recognized source form is written
primarily with punctuation, such as `+`, `&~`, or `<<%`.

The language owns the closed symbolic catalog and precedence. Declarations may
overload permitted forms but cannot invent arbitrary punctuation. See the
[operator catalog](operator-catalog.md).

## Type argument

A **type argument** is the concrete type identity supplied to a
[type parameter slot](#type-parameter-slot):

```zax
converted := source as DestinationType
```

A type argument has no runtime storage, lifetime, or evaluation. See
[Zax function invocation](function-invocation.md#type-parameter-slots).

## Type anchor

A **type anchor** is a parsed operand or type argument that supplies the one
concrete type a contextual operation may use to complete a missing numeric
receiver or peer.

```zax
myValue := 0 + (: MyInteger = 5)
myByte := 55 as U8
```

The first source uses the concrete peer's type; the second uses the written type
argument. An anchor does not authorize type search or construction by itself.
See
[Zax integer literals and realization](integer-literals.md#when-a-visible-type-may-complete-an-operand).

## Target environment

The **target environment** is the environment selected for generated program
behavior. It is distinct from the compiler host and may be named explicitly by
environment-relative type paths. See
[Zax integers](integers.md#native-representation-and-software-emulation).

## Terminal source state

A **terminal source state** is the state a variable is in after `as last`,
whichever operation actually ran. The variable is finished: it still exists
until the end of its scope, and its destructor still runs there. It may be
destroyed or replaced with `.=` without an acknowledgement; any other use
needs
`intent<terminal-source-reuse>`, and the type's documentation says which
operations make sense. See
[Zax transfer stances](transfer-stances.md#last).

## Transfer

A **transfer** is any use that builds or assigns a new value from a variable,
member, or other place: passing it to a by-value parameter, initializing a
variable, assigning, storing it in an array, capturing it in a lambda, or
returning it. Passing it to a [loan](#loan) reference, or calling a function
with a loan receiver on it, is not a transfer. A
[declared stance](#declared-stance) on a place limits which stances its
transfers may be written with. See
[Zax transfer stances](transfer-stances.md#declaring-stances).

## Transfer list

A **transfer list** is the `transfer` clause in a type or identity
definition. It lists every transfer the type allows, in the order
`copy move last deep`:

```zax
MyOwnedFile :: type transfer move {
  handle : Integer
}
```

Defining an operation for a stance missing from the list is an error, whether
in the type itself or in a partial. Listing a stance allows the operation but
does not create it. A stance that is listed but not yet written is
**reserved**: the compiler already treats it as existing when it decides
whether a use needs a stance, so code stays correct when the operation is
written later.
`loan` never appears in the list. See
[Zax construction, replacement, and destruction](construction-and-destruction.md#declaring-which-transfers-a-type-allows)
and
[Zax identity types](identity-types.md#transfer-lists-on-identities).

## Transfer stance

A **transfer stance** says what may be built from a value. The five stances, in
the standard order, are `loan`, `copy`, `move`, `last`, and `deep`:

| Stance | What may be built from the value |
| --- | --- |
| `loan` | nothing; the value can only be used where it is, or lent |
| `copy` | a copy, or an independent copy (`deep`) |
| `move` | only a new value that takes its contents |
| `last` | only a terminal transfer |
| `deep` | only an independent copy |

A stance is written in a declaration, as a [declared stance](#declared-stance),
or at a use with `as`. At a use with no stance written, a value that allows a
copy is copied and any other value is lent. A value without a name is treated
as written with the strongest stance its own stance allows, usually
`as last`. A by-value parameter's `via` stance is the least stance a call must
write. Writing a stance moves or copies nothing by itself; the function or
constructor that receives the value does the work, and decides what state the
original is left in.

See [Zax transfer stances](transfer-stances.md).

## Transparent alias

A **transparent alias** is another source name for the same canonical type
identity. A concrete alias may overlay requested qualifications, stance,
indirection, and compatibility posture without converting a value or creating
another identity. `alias type`, `alias union`, and `alias variant` preserve
their respective declaration categories. An alias creates no conversion or
overload domain. See
[Zax identity types](identity-types.md#transparent-aliases).

An **exact variable alias** similarly adds another declaration name for the same
variable slot or approved polymorphic variable family. It is not a runtime
reference or compatible callable wrapper. See
[Zax declarations and bindings](declarations-and-bindings.md#exact-aliases-and-property-overlays).

## Type parameter slot

A **type parameter slot** is a prototype input completed by one concrete type
identity rather than a runtime value:

```zax
DestinationType : type
```

It occupies its ordered slot for viability, preference, and diagnostics like any
other parameter, and is one of the
[two forms of generic](generics.md#two-forms-of-generic). See
[Zax declarations and bindings](declarations-and-bindings.md#type-parameter-slots-and-type-arguments).

## Type-qualified operator

A **type-qualified operator** is owned and discovered through a concrete type
identity used as a lookup anchor:

```zax
BackingType :: alias type EnumType underlying type
```

An `unbound` declaration has no runtime receiver and `_` is unavailable. A
`once bound` declaration deliberately supports both type-qualified
receiverless and instance-qualified routes.

Type qualification does not make an operation inherently compile-time. See
[Zax declarations and bindings](declarations-and-bindings.md#type-qualified-operators).

## Type use

A **type use** is an occurrence of a type in a declaration or expression
context, as distinct from the type's definition.

A type use may carry contextual qualification without changing the underlying
type definition.

## Underlying type, value, and place

An identity type's **underlying type** is the existing type on which its
representation begins. The **underlying value** is the value used to create the
identity or returned by identity projection. See
[Zax identity types](identity-types.md#identity-boundary-and-underlying-type).

The **underlying place** is the immediate storage place beneath an identity
boundary. Access to it is authority- and qualification-bound and does not by
itself promise a first-class reference or escaping alias. A composed stored
member instead has an ordinary physical member path and may also have a
published path. See
[Zax identity types](identity-types.md#immediate-underlying-operations-do-not-forward).

## Uncommitted integer

An **uncommitted integer** is a compiler-known mathematical integer value with
unknown, signed, or unsigned intent but no concrete type, logical width,
storage, identity, or runtime representation.

It must reach a commitment boundary before it can become a runtime value. See
[Zax integer literals and realization](integer-literals.md).

## Uncommitted integer evaluation

**Uncommitted integer evaluation** applies the closed language-defined family
of width-independent mathematical operations before a concrete integer type is
selected.

It ends for an expression node when that node receives a concrete type. General
typed expression resolution and constant evaluation may continue afterward.
See [Zax integer literals and realization](integer-literals.md).

## Width invariance

An integer operation is **width-invariant** for given uncommitted operands when
every sufficiently wide concrete interpretation that can contain the operands
and mathematical result produces the same decoded number.

```zax
myBits := 55 ^ 77 // width-invariant mathematical 122
myComplement := ~1 // error: signed and unsigned results differ
```

This test decides whether the operation may run before a concrete integer width
is selected. See
[Zax integer literals and realization](integer-literals.md#which-calculations-need-an-integer-width).

## Worked-out parameter

A **worked-out parameter** is a `$` parameter the compiler fills from the
arguments, or from the declared type at a fully typed declaration, instead of
from `$(...)`. A worked-out type is exactly the argument's type, including its
qualifiers. See
[Zax generics](generics.md#supplying-compile-time-arguments).

## Variadic parameter

A **variadic parameter** accepts any number of arguments as a
[pack](#pack). It writes `...` between its name and its colon:

```zax
sum final : (result : Integer)(values ... : Integer) = {
}
```

A variadic function is processed once per distinct argument count, or per
distinct list of argument types when a variadic `$` parameter such as
`Items ... : type` names them. A prototype may declare several packs; each one
after the first starts at its label. See
[Zax variadics](variadics.md#declaring-a-variadic-parameter).

## Variant wrapper and active alternative

A **variant wrapper** is one live variant value whose state is absent or names
exactly one active alternative.

An **active alternative** owns the conditional payload life path selected by
that name. Reset, contained reconstruction, complete wrapper replacement, or
destruction ends it. Alternative names remain distinct even when their payload
types match. See [Zax variants](variants.md).

## Value

A **value** is data together with the language-level meaning of its type. A value
may occupy a place, be copied into a new place, be moved, or be observed through
multiple access paths.

Value mutation, place replacement, and access capability are separate concerns.
See [Zax qualifiers](qualifiers.md).

## Vacant pointer and vacate

A **vacant pointer** is a live pointer value that semantically targets its
pointee type's Nothing instance rather than an ordinary target. Pointer-role
presence remains distinct from pointee lifetime and provenance.

`vacate` is the protected raw-pointer operation that discards one address and
installs vacancy without freeing anything. It is always safe on a borrowing raw
pointer. On an [owning raw pointer](#owning-raw-pointer) it gives up the
responsibility for freeing, so it must be written `unsafe vacate`. Managed
pointers reject it even under `unsafe`.

See [Zax pointers and arenas](pointers-and-arenas.md#vacating-a-raw-pointer).

## Well-formedness check

A **well-formedness check**, `wellformed{...}`, is a compile-time `Boolean`
answering whether the enclosed source would form valid code at that point. The
payload is checked but never run:

```zax
if wellformed{ ++myValue } {
  scaleUp(myValue)
}
```

See [Zax compile-time code](compile-time-code.md#checking-whether-code-is-well-formed-wellformed).

## Verification request

A **verification request** is a compiler directive that asks a named compiler
to check a claim already written in source, or sets how loudly such checks are
reported. It never changes what the program means:

```zax
[<verify=x-acme>]
safe<distinct-element>{
  dispatch(inbox[2 * i + 1] as last)
}
```

See
[asking a compiler to verify a claim](safety-and-analysis.md#asking-a-compiler-to-verify-a-claim).

## Value lifetime

A **value lifetime** is the period during which one particular value exists in a
place as its resident instance.

Construction establishes a value lifetime. Destruction or reconstructive
replacement ends it. Complete replacement renews every member resident
instance. See
[Zax construction, replacement, and destruction](construction-and-destruction.md#mental-model)
and [Zax lifetimes and references](lifetimes-and-references.md).
