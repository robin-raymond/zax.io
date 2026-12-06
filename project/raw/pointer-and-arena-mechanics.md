# Raw input: pointer and arena mechanics

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work defining complete pointer provenance, arena interfaces, custom control blocks, collector algorithms, recovery internals, or affinity |
| Applies To | Mechanics deferred by current lifetime and pointer design |
| Owns | Preservation of unresolved arena interfaces, custom control-block implementation, unsafe interior ownership, pointer provenance, raw-memory byte views, allocator and control-block metadata queries, managed-pointer and `OpaqueOwner` layout, pointer-layer presence mechanics, cycle-tracing algorithms, recovery implementation, prompt-disposition generic pressure, and thread-affine release |
| Does Not Own | Current reference lifetime, pointer ownership semantics, `unsafe cast` and pointer/integer conversion ([conversions and casts](../../language/casting.md)), or the programmer-facing Nothing-instance model |
| Source / Provenance | Former raw lifetime input; legacy `pointers.md`, `memory-allocation.md`, `custom-allocators.md`, `strong-weak.md`, and `handle-hint.md`; legacy `basics.md` pointer operator list; work items `014`, `015`, `031`, `041` (opaque recovery revalidation), and `045` (dynamic pointer layouts, detached-block location, and opaque facilities as erased-type pointers) |

## Current constraints

Current behavior is owned by:

- [Zax lifetimes and references](../../language/lifetimes-and-references.md);
- [Zax pointers and arenas](../../language/pointers-and-arenas.md);
- [Zax transfer stances](../../language/transfer-stances.md);
- [Zax conversions and casts](../../language/casting.md); and
- [Zax safety and analysis](../../language/safety-and-analysis.md).

Future work must preserve:

- permanent reference binding;
- raw, `unique`, `unique shareable`, `strong`, and `weak` pointer roles, with
  interior pointers as ordinary `strong` or `weak` pointers;
- pointer-layer `atomic` as shared lifetime accounting rather than pointee thread
  safety;
- arena-backed dynamic allocation;
- independent destruction timing, storage recovery, and cycle probing;
- inline or detached control blocks;
- declaration-bound `@`, `@!`, `@<`, and `@!<` allocation;
- protected pointer `reset`;
- universal allocation records distinct from shared-ownership control blocks;
- destination-directed ownership transitions;
- weak probing without acquisition;
- weak-to-strong `copy`;
- `inner` over direct member paths, and role-preserving `outer cast`;
- no interior-to-blockless-`unique` conversion for a pointer that is not
  dynamic, while a dynamic `unique` or owning raw pointer may point inside an
  allocation through its containment path; and
- vacancy-preserving `unsafe cast` that changes only the pointee type.

## Custom shareability implementation

A blockless unique owner cannot become strong until a control block is
allocated:

```zax
owner : MyValue * unique

prepared : MyValue * unique shareable =
  @!{
    controlArena: myControlArena
  } owner as last
```

Current allocation source and transactional failure behavior are defined by
[Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md#shareable-unique-ownership).
Future implementation work must decide:

- how allocation records locate detached blocks;
- and how custom block implementations expose local and atomic shared modes.

Shedding a detached block may recover its allocation. Shedding an inline block
retires its semantic role but normally cannot recover its bytes without
relocating the instance.

## Unsafe interior ownership

Current `inner` accepts a direct member path, including an uninterrupted chain of
direct members, and rejects paths that cross a pointer, reference, optional
payload, variant alternative, dynamic array element, unmanaged overlay, or
separate allocation:

```zax
wheel : Wheel * strong = inner car.axle.wheel
```

Legacy `unsafe lifetime of` preserved arbitrary adoption of another pointer's
ownership control block. If an unsafe successor exists, it must state the exact
relationship being claimed:

- the target lies within the root pointer's allocation;
- the target instance place remains valid for every use;
- replacement or relocation behavior is intentional;
- representation and alignment are suitable; and
- the interior target cannot become a blockless `unique` allocation root.

Illustrative future source:

```zax
// Illustrative only; the spelling is not accepted.
/// myTarget is a stable subplace of owner despite opaque projection.
target : Target * strong = unsafe inner owner with myTarget
```

## Managed-pointer and `OpaqueOwner` layout

Current design requires `strong`, `weak`, and `unique shareable` pointers to
record their target and control block separately, and requires `OpaqueOwner` to
remember an interior target and its type so erasure round-trips exactly.
Blockless `unique` stays a single address.

Future work must define the physical layout. `OpaqueOwner` may need more storage
than a root-only owner; that is acceptable if no better representation is found.
Activate when pointer representation, ABI, or opaque-owner storage is designed.

### Dynamic pointer layouts

A pointer whose dispatch is `dynamic` also carries a
[containment path](../../language/containment-paths.md). The compiler and
target choose its representation; the choice is predictable, documented, the
same throughout one compilation, and never undefined behavior. Layouts
considered for a `Drawable loan * dynamic strong`:

- three words: address, control block, and containment path;
- two words: address and containment path, with the control block found
  from the allocation root;
- a control-block slot: the pointer points to a per-target entry inside the
  control block, which holds the containment path and leads back to the block.

The two-word layout cannot find a **detached** control block unless the
allocation record can locate it:

```zax
// Current design
owner : MyValue * unique = @                         // no control block anywhere
prepared : MyValue * unique shareable =
  @!{ controlArena: myControlArena } owner as last   // the block is allocated elsewhere, afterwards
```

Nothing at the root points to that block, so a future arena and control-block
interface that does not let a compiler find a detached block from the root
rules out the two-word layout for such allocations. That is an interface
constraint, not a language requirement.

A source-level hint that selects a representation without changing meaning
was raised and not designed:

```zax
// Illustrative only; no such hint exists
view : Engine readonly loan * dynamic [<layout=wide>] = myCar.engine as dynamic
```

Activate when the arena and control-block interfaces are designed, when a
measured cost needs a layout choice, or when an ABI for dynamic pointers is
designed.

### Opaque facilities as pointers with an erased type

`OpaqueOwner`, `OpaqueObserver`, and `OpaqueReferenceObserver` can be explained
as pointers whose pointed-to type is erased and which carry a type-and-stance
record, in the way a dynamic pointer carries a containment path. Their
spelling and behavior are unchanged; an empty contract was considered as a
replacement and rejected, because it works only for types that opt in and its
pointed-to value is always `loan`.

Activate with any review of type-erased ownership, together with the
revalidation below.

## Revalidating opaque owner recovery

Current [type-erased ownership](../../language/pointers-and-arenas.md#type-erased-ownership-and-observation)
teaching needs to be revalidated on two points, and the `safe<opaque-type>`
classification depends on the outcome.

**Recovery to a compatible type, not only the exact type.** Recovery today
compares the exact canonical target type. Code may need to recover an erased
owner as a type compatible with the stored one:

```zax
typed : MyWidget * unique = @
erased : OpaqueOwner unique = typed as last

exact : MyWidget * unique = erased as last           // allowed today: the exact type
// illustrative, not current design:
shown : MyWidgetView * unique = erased as last       // a compatible type: not allowed today
```

Future work must decide which compatibility counts (structural
compatibility, a composition relationship, or another rule), whether the check
stays a runtime witness comparison, what a mismatch produces, and how
`is type` extends to compatible types.

**No leak when an opaque owner ends without extraction.** An opaque owner that
holds `last`, `unique`, or other owning captures and is destroyed without
anything being recovered from it must still destroy the value and release its
allocation, exactly once:

```zax
{
  typed : MyWidget * unique = @
  erased : OpaqueOwner unique = typed as last
}                                  // erased ends without recovery: the MyWidget must be
                                   // destroyed and its allocation released, exactly once
```

The current owner says the opaque owner retains the destructor, arena,
disposition, and control-block participation, which suggests this holds.
Future work must confirm it for every ownership role an opaque owner can hold,
including interior targets, `strong` owners whose other owners remain, and a
checked recovery that fails and leaves ownership in the opaque source.

How `safe` relies on this: a `safe<opaque-type>` claim skips the type-witness
check during recovery. If compatible-type recovery is added, the claim's fact
("an erased owner holds this type") must say whether it means exactly this
type or a compatible one.

**An exact-match test.** Current design has two tests: `is type MyType` for the
erased type alone, and `is recoverable as MyType readonly loan &`, which is
true when recovery into that destination would succeed, including by
narrowing the stance and qualifiers. A third test was considered and not
added because nothing needs it yet:

```zax
// illustrative, not current design
if opaque is exact type MyType writable copy & {
  // the erased value was recorded with exactly this stance and these qualifiers
}
```

It would answer a question the other two cannot: which destination is the
widest that recovery accepts. Stances such as `copy` and `move` do not
contain each other, so testing `is recoverable as` with one of them does not
tell the program whether the other would also fit. Compatible-type recovery
above would need to say how all three tests treat a compatible type.

Activation: any review of type-erased ownership, opaque observers, or
structural compatibility of owners; for the exact-match test, a program that
needs the widest destination recovery accepts.

## Blockless `unique` disposal information

A blockless `unique` must target its allocation root, and current
[conversions and casts](../../language/casting.md#pointer-ownership-roles)
permits `unsafe cast` to change its pointee type under programmer
responsibility. Because the target is always the root, the root allocation could
record basic destructor information for the constructed type, so that a retyped
blockless `unique` still disposes the real type. Future work must decide whether
that record exists and therefore which type a retyped blockless `unique`
destroys. A dynamic `unique` may point inside its allocation and finds the
root through its containment path, so every `unsafe cast` on a dynamic owner
is currently an error; any design for retyping owners must say whether that
stays so. This joins the open question below of how a blockless `unique`
retains its object arena, disposition, destructor, size, and alignment.

## Allocator and control-block queries

Legacy `basics.md` proposed operators that observe allocation metadata. Their
surviving direction:

```zax
// Illustrative only; exact words and result types are not accepted.
arena := allocator of myValue           // requires proof of a known allocation
arena := unsafe allocator of myValue    // programmer asserts a known allocation
block := overhead as myShared           // protected access to a control-block description
bytes := target overhead size of MyValue * strong
```

- `allocator of` returns the arena by reference, because both forms are
  non-failing. Until an arena interface exists, a placeholder such as
  `OpaqueReferenceObserver`, recovered with `is type`, stands in for the result
  type. A blockless `unique` qualifies only if it retains its arena.
- `overhead as` would be protected and return a pointer to a yet-undefined
  control-block description type.
- An overhead size query is design pressure only. The size varies by pointer
  role and by compiler host versus target, so like every layout query it must
  name its environment, `active`, `target`, or `host` (see
  [layout queries name their environment](../../language/compile-time-code.md#layout-queries-name-their-environment)).
  Custom control blocks are considered unlikely and are not its motivation.
- A `weak count probe` beside the current `strong count probe` may be added if
  weak-count observation is needed.

Activate when arena interfaces, control-block representation, or allocation
reflection is designed.

## Pointer provenance and conversion

Pointer-representation integer capacities are owned by
[Zax integers](../../language/integers.md#pointer-representation-integer-roles).
Conversion between pointers and `UPointer` is owned by
[Zax conversions and casts](../../language/casting.md#pointers-and-integers).
Numeric fit does not establish pointer validity.

Future pointer work must define:

- raw pointer creation and address-of behavior;
- how a blockless unique pointer retains or recovers its object arena,
  disposition, destructor, size, and alignment without a shared control block;
- provenance carried, lost, or asserted across pointer/integer conversion;
- provenance preservation;
- alignment;
- segment or address-space identity;
- comparability and ordering;
- pointer subtraction and `PointerDelta`;
- one-past and range boundaries;
- ownership-preserving versus ownership-losing conversions beyond the current
  role transitions;
- and FFI adoption.

A helper that views raw memory as an array or iterator of bytes is also
pressure here. Raw pointers already reach bytes, but a bounded view would make
serialization and FFI code clearer. Its shape touches
[arrays and slices](../../language/arrays-and-slices.md). Viewing a pointer
object through `unsafe cast UPointer &` is not such a view: it yields one integer,
not bytes.

Near, ordinary, and far representations may share machine layouts while
retaining distinct source identities and intent.

`pointerA delta pointerB` must not overflow for a semantically valid difference,
but that does not make arbitrary pointers comparable.

## Vacant-pointer and Nothing-instance mechanics

Current semantics are defined by
[Zax Nothing instances](../../language/nothing-instances.md). A vacant pointer
semantically targets its pointee type's Nothing instance, and `?pointer` reports
the guarantee appropriate to the pointer role. `@!` and `@!<` produce the
destination pointer role's vacancy when a storage request fails. This is not
optional absence and creates no ownership of Nothing backing.

Future pointer mechanics must define:

- exact tags, sentinel addresses, protected target storage, or other
  representations by pointer role and target;
- whether compatible compiler-provided Nothing backing has an address at all;
- provenance and alignment attributed to a vacant representation;
- arithmetic checks when an ordinary target is required;
- safe type-aware conversion that remaps vacancy to the destination role;
- the vacancy test performed by `unsafe cast`, which remaps a vacant source to
  the destination's vacancy, and when it can be elided;
- the raw representation produced when a vacant pointer converts to `UPointer`;
- same-type vacant equality and any permitted byte-level observation; and
- interaction with foreign nullability, target protection, and debug
  instrumentation.

Pointer mechanics must not assume a universal software vacancy check. Hardware
write protection is used when available; trapping reads likewise depend on
target capability. When required hardware support is absent, debugger detection
does not create an equivalent panic guarantee and an access relying on that trap
has undefined behavior.

No representation may weaken the rule that raw pointer presence proves no
pointee lifetime, provenance, alignment, or authority. A managed vacant pointer
owns no target and never retains, releases, counts, or destroys a Nothing
instance.

## Arena interfaces

Every dynamic allocation uses an arena, but complete interfaces remain open:

- allocation request shape;
- size and alignment types;
- backing block acquisition, release, and bulk reset;
- concurrency and thread-affinity declarations;
- capacity and memory-pressure reporting;
- object and control-block arena relationships;
- failure and panic behavior;
- nested arenas;
- arena ownership;
- and queued release for thread-confined arenas.

The arena supplies basic storage operations. Language-managed machinery owns
object-by-object construction/destruction registration, control blocks,
attached-lifespan and deferred-recovery lists, collector metadata, and teardown
validation.

Arena implementation may recover memory immediately, lazily, in batches, or at
teardown. Current allocation disposition controls the programmer-visible
destruction and recovery contract; an implementation must not silently change
it.

## Allocation failure implementation

Current source exposes panicking `@` and reporting `@!`. There is no independent
unchecked allocation form. A future category-specific panic control may omit the
allocation-failure check under a programmer guarantee; exact syntax remains in
[analysis-control input](analysis-controls.md).

Arena interfaces must report request success or failure in a form that lets the
language implement `@!`, enter the allocation-failure panic for `@`, and retry a
blocked request after a matching helper repairs its condition.

## Prompt-disposition requirements

Ordinary `strong` ownership may use prompt, deferred-recovery, attached, or
collected allocation behavior. A generic API that accepts only `T * strong`
therefore cannot assume that final release immediately runs the destructor or
recovers storage.

Future work must decide how an API requests:

- prompt destruction;
- prompt storage recovery;
- an explicit resource-closing operation independent of lifetime;
- rejection of attached or collected disposition;
- or a generic allocation-disposition constraint.

The requirement must remain visible in source and callable compatibility rather
than depending on hidden allocation history.

## Teardown and recovery

Future arena work must define exact ordering among:

- closing the arena to new allocations;
- cycle probing;
- attached-lifespan destruction;
- prompt-destroyed deferred-recovery blocks;
- externally owned allocations;
- inline control blocks retained by weak pointers;
- detached control blocks in another arena;
- destructor-created work;
- panic during teardown; and
- final backing-storage release.

The current contract requires panic rather than successful teardown when a
dependency would outlive required backing storage.

## Process-wide cycle collection

Cycle probing is optional allocation behavior layered on strong ownership. The
programmer explicitly triggers one process-wide pass; an arena may report global
memory pressure but does not initiate an arena-local collection.

Future work must define:

- compiler emission of collector support only when reachable build output uses
  collectable allocations;
- root registration or stack/global metadata;
- process-wide coordination across object and control-block arenas;
- how external roots are distinguished from strong edges inside a candidate
  cycle;
- how interior pointers participate;
- whether custom types expose outgoing strong edges through reflection or
  generated traversal;
- collector interaction with local versus atomic control blocks;
- concurrent graph mutation;
- eviction ordering;
- destructor reentrancy;
- weak termination publication;
- attached-lifespan behavior after cycle eviction; and
- library-provided memory-pressure events and explicit programmer-triggered
  collection APIs.

An unreachable cycle is not merely “strong count greater than zero.” Collection
requires proving that no ownership path from outside the candidate graph
remains.

Mark state may live in the existing control block, so collectable pointers need
not be wider. The compiler still needs generated traversal or equivalent type
metadata to discover outgoing strong edges.

## Thread affinity and release

Arenas are not inherently thread-safe. An arena may be thread-confined,
synchronized, movable under exclusive ownership, or able to queue work to an
owning thread while resident instances remain separately thread-affine.

Future work must define:

- whether ownership may move to another thread;
- where final destruction may execute;
- whether the arena itself may receive allocation, release, or teardown on that
  thread;
- executor or thread scheduling for affine destruction;
- what happens when scheduling fails;
- whether control-block arenas may be released from another thread;
- interaction with cancellation;
- and which guarantees an atomic pointer actually exposes.

Pointer-layer `atomic` protects shared lifetime accounting only.

### Contract owners hide the type thread transfer would check

Current [contracts](../../language/contracts.md#owning-a-value-through-a-contract)
allow `atomic` owning contract pointers, and allow moving a contract owner to
another thread, although the compiler cannot check from the contract whether
the hidden original type allows its values to move or be destroyed on
another thread:

```zax
// Current design
shapeOwner : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
worker.submit(shapeOwner as move)          // Circle's thread rules are not visible through Drawable
shared : Drawable loan * dynamic strong atomic = inner myAtomicScene.circle.drawing as dynamic
```

This was a deliberate choice: let thread design tighten it if it proves
wrong. Possible tightenings include a contract that requires every container
to allow transfer, or a dispatcher entry that records whether the original
type allows it. Thread work must decide which, and must not assume the
compiler already checks contract owners.

A dynamic `unique` or owning raw pointer to an ordinary type that points
inside an allocation hides the allocation's type in the same way: the pointer
names only its target's type. Current
[pointers and arenas](../../language/pointers-and-arenas.md#owners-that-point-inside-an-allocation)
applies the same rule, making the program responsible:

```zax
// Current design
consume final : ()(engine : Engine move * dynamic unique) = {
  worker.submit(engine as move)   // the whole Vehicle moves to another thread; its thread rules are not visible here
}
```

The current rule, programmer responsibility, was kept deliberately until
thread design takes this up. It is a design pressure, not a settled answer.
Thread design may reverse it, for these owners and for contract owners alike.
Options raised:

- forbid handing a dynamic interior owner to another thread until it is cast
  outward to its root, so that the compiler sees the whole allocation's type;
- record whether the root type may cross threads in the containment-path data
  when the owner is formed, and check that record at the transfer.

Whatever thread design chooses should cover both kinds of owner, and should
update the rule in pointers and arenas and in contracts together.

## Arrays and relocated elements

Current [arrays and slices](../../language/arrays-and-slices.md) permits shared
raw storage providers with one unique backing handle per array. Providers own
raw chunks/slots and physical lookup; arrays own element lifetimes and
programmer-visible invalidation. Backing relocation invalidates ordinary element
pointers, references, slices, and cursors; keeping the provider alive does not
keep one relocated element place valid.

Future pointer work must define:

- strong ownership of the provider versus unique ownership of one array handle;
- transferring or adopting the unique handle during `move`/`last`;
- provider/handle lifetime when an array is inline;
- storage-erased versus exact provider references;
- unsafe raw pointers to an erased provider object;
- why such a pointer exposes no element contiguity;
- provider-root provenance and safe typed access when storage type is known;
- provider physical allocations hidden behind one array handle; and
- failure/disposition when changing providers.

The shared provider, unique handle, slot/chunk lookup, stability, factory, and
storage-change protocol pressure is preserved by
[raw array storage strategies](array-storage-strategies.md). This file owns the
pointer provenance and ownership consequences of that future contract.

Ordinary slices remain non-owning. If future design provides an owning or
allocation-anchored slice, it must retain the exact array root while separately
proving that every targeted element place remains current. Pointer provenance
work must consume array operation guarantees rather than inventing hidden
stability or treating one element as an allocation root.

## Structural slicing and copied pointers

[Zax structural shapes and compatibility](../../language/structural-shapes-and-compatibility.md)
treats a pointer as one atomic leaf and leaves pointer-copy validity to the
pointer and lifetime contract.

Structural slicing can separate a copied pointer from storage it references:

```zax
Packet :: type {
  payload : Buffer
  cursor : Byte *
}

CursorOnly :: type {
  cursor : Byte *
}
```

Future pointer work must decide whether copying `cursor` while excluding
`payload` is:

- safe because another proved owner preserves the target;
- valid through a managed or interior-pointer relationship;
- unavailable because lifetime cannot be proved; or
- permitted only through local unsafe responsibility.

Destination copy behavior may repair, retain, or reject the relationship.
Structural conversion does not prohibit pointer-bearing slices and does not
invent another pointer model.

## Activation and retirement

Activate this input when arena interfaces, control-block customization, unsafe
interior ownership, provenance, raw-memory views, allocation metadata queries,
pointer representation, pointer-layer presence mechanics,
process-wide cycle-collection algorithms, memory recovery implementation, or
thread-affine release is reviewed. Current allocation and pointer source is
owned by
[Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md).
Programmer-facing Nothing-instance and dereference behavior belongs to
[Zax Nothing instances](../../language/nothing-instances.md).

Move accepted behavior into domain-oriented current owners, preserve remaining
future concerns in narrower indexed inputs, then retire this file.
