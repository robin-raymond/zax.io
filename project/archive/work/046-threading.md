# 046: Threading

| Field | Value |
| --- | --- |
| Status | Historical / non-normative / audit-only; closed 2026-12-11 after promotion |
| Work Item | `046` |
| Created | 2026-12-05 |
| Owns | The bounded design of threading as a general topic: how Zax programs run work on several threads, how values and ownership cross thread boundaries, what a type may declare about threads, and how shared state is made safe, including how owners whose type is hidden are checked when they cross a thread boundary |
| Does Not Own | Current behavior, which stays with its owners until a promotion is authorized: thread transfer of pointers and pointer-layer `atomic` ([pointers, allocation, and arenas](../../language/pointers-and-arenas.md)), the thread boundary for references ([lifetimes and references](../../language/lifetimes-and-references.md#thread-boundary)), one execution context per thread ([execution context](../../language/execution-context.md)); asynchronous execution, which stays raw input until separately assigned; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `046` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Zax needs a general threading design. Several current features already touch
threads, but none of them was designed from a threading model:

- `unique` may cross a thread boundary only when the value and its
  destruction allow it; `strong` must pass through unique ownership first;
  pointer-layer `atomic` states shared accounting;
- references have a thread boundary in lifetimes;
- there is one execution context per thread;
- owners whose type is hidden from the code moving them (contract owners,
  dynamic `unique` and owning raw pointers that point inside an allocation,
  and `OpaqueOwner`) currently make the program responsible for checking that
  the hidden type may cross threads, a placeholder recorded during 045 for
  thread design to reverse if it finds a better answer;
- thread-affinity syntax and atomic pointer-value containers are deferred.

The maintainer wants threading designed as a general topic first, so that
these local rules follow from one model rather than the reverse.

### Starting input

- The maintainer's own thoughts are in
  [thread-thoughts](../raw/maintainer-notes/thread-thoughts.md), written
  before this work starts. They are the primary input for ideas and possible
  designs.
- **Zax is not committed to any existing idea of how threading should work,
  including its own history.** Current rules, legacy pages, raw input, and
  other languages' designs are material for generating ideas, not constraints
  to preserve. The goal is to find the right pattern for Zax, then decide what
  of today's rules survive, change, or go.
- Zax's recurring goals still apply: explicit cost, no hidden authority,
  composition over inheritance, low-level access, data-oriented design, and
  safety that a compiler checks by selected-contract rules rather than by one
  compiler's cleverness.
- Carried from 045: whatever model is chosen must say how a contract owner, a
  dynamic interior owner, and an `OpaqueOwner` are checked when they move to,
  or are destroyed on, another thread. The options already raised (forbid
  the transfer until the owner is cast to a visible type; record thread
  permission in the dispatcher or containment-path data) are inputs, not
  candidates to prefer.

### Starting boundaries

- Current thread-related behavior keeps its meaning until a promotion is
  authorized.
- Asynchronous execution, coroutines, and executors are adjacent. Follow a
  consequence into them only far enough to keep the threading model from
  closing off a future async design; capture the rest.
- No ABI, runtime library, or scheduler implementation is designed here.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the decisions a general threading design raises, each with
concrete Zax examples, the realistic options (including ideas from the
maintainer's notes, from current and legacy material, and from other
languages), what each costs in programmer-visible behavior and performance,
and a recommendation. Treat existing rules as one option among others, not as
the default.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, the writing rules, and the review
  prompts.
- [Maintainer notes: thread thoughts](../raw/maintainer-notes/thread-thoughts.md)
  - the maintainer's ideas, the primary design input.
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md):
  "Strong ownership", "Pointer-layer `atomic`", "Owners that point inside an
  allocation", and "Thread transfer" - the current thread rules for owners.
- [Zax lifetimes and references](../../language/lifetimes-and-references.md):
  "Thread boundary".
- [Zax execution context](../../language/execution-context.md): "One context
  shape, one current instance per thread".

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax contracts](../../language/contracts.md), "Owning a value through a
  contract", when contract owners crossing threads are decided.
- [Zax containment paths](../../language/containment-paths.md), when the
  answer records thread permission in a containment path.
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md),
  "Type-erased ownership and observation", when `OpaqueOwner` is decided.
- [Zax qualifiers](../../language/qualifiers.md), when thread permission or
  affinity becomes a qualifier.
- [Zax safety and analysis](../../language/safety-and-analysis.md), when a
  claim category or required proof is needed.
- [Zax type definitions](../../language/type-definitions.md), when a type
  declares what it allows across threads.
- [Pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md),
  "Thread affinity and release" and "Contract owners hide the type thread
  transfer would check", for preserved pressure.
- [Asynchronous execution](../raw/async.md), when the model reaches tasks,
  executors, or cross-thread preparation.
- The legacy [concurrency page](../../concurrency.md), for historical ideas to
  generate options from, not to preserve.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. The hidden-type thread question came from
  `project/archive/work/044-contract-ownership.md` and
  `project/archive/work/045-dynamic-pointers.md`.

## Working record

### How to read this record

| Section | Contents | Maturity |
| --- | --- | --- |
| 1 | The aligned model | Aligned in discussion; not accepted until a promotion places it in its owners |
| 2 | A candidate language principle | Agreed to be general; its placement is a promotion decision |
| 3 | Checks before promotion | Completed by the dry runs at the end of this file |
| 4 | Deferred raw inputs | Captured for later work; not required before promotion |
| 5 | Owners the promotion would touch | Planning input for the dry run |
| 6 | Content preserved from the maintainer's notes | Kept in case the notes are retired uncommitted |
| 7 | Discarded or superseded during discussion | Kept so the reasoning is not rerun |

Spellings marked aligned in 1.13 are aligned. All other syntax in examples,
including the names of `->` calls and lock-contract calls, is illustrative.
`Send` and `Sync` appear only as comparison shorthand. They are not Zax terms.

Additional reading done during discussion, beyond the required set:

- the "Owning a value through a contract" thread rule, and `is fulfilled` with
  `if compile`;
- `OpaqueOwner`;
- containment paths for managed pointers and their costs;
- the qualifier axes and concurrency boundary;
- partially explicit declaration types;
- type-definition transfer lists;
- `shadowable`;
- the operator catalog's symbol inventory;
- Nothing-instance vacancy;
- allocation records;
- raw input on safety, immutability, global and `once` lifetimes, async,
  mutability-indexed type families, and pointer and arena mechanics.

### 1. Aligned model

#### 1.1 What threading must and must not promise

Four different things go wrong when threads share data:

1. **Liveness.** The instance a thread touches is alive and is of the
   expected type.
2. **Synchronized access.** No thread reads or writes state while another
   writes it.
3. **Generational correctness.** A handle or index still names the entity the
   holder thinks it names. An entity table with reused rows can hand a
   square to code expecting a circle.
4. **Mutational correctness.** Decisions are made on state that is still
   current. Reading a value under a lock, computing outside it, and writing
   back under a second lock is safe at every step and still wrong. This is
   the cross-thread form of single-thread reentrancy.

The threading model guarantees liveness and synchronized access in safe code.
Generational and mutational correctness are named non-guarantees (4.6). The
model gives tools without forcing data layouts or patterns that exist only to
satisfy the checker.

#### 1.2 Three outcomes at a thread boundary

When a value reaches another thread, everything reachable from it falls into
one of three groups:

| Group | What it is | What the receiving thread may do |
| --- | --- | --- |
| Accessible | State the value fully contains: plain data, direct members, `unique`-owned values, owning raw pointees with no outside borrowers, and pointers fused into the value's own structure | Use it like a local value |
| Gated | State that several threads may hold, whose lifetime and bookkeeping are already safe across threads: `threaded` pointees, gated globals, and members whose gates are active | Use it only in a thread-safe way (1.7), usually through a grant |
| Rejected | State whose lifetime or bookkeeping is not safe across threads: borrows that leave the value, local `* strong` counts, and thread-affine values or destructors | Nothing: the crossing is a compile error |

A gate delays access. It cannot delay destruction or count updates, and it
cannot keep a borrowed target alive. That is why the "rejected" group exists:

```zax
// illustrative
MyJob :: type {
  settings : MySettings * strong     // the worker would update a non-atomic count shared with this thread
  input : MyBuffer readonly &        // the buffer ends when launch returns, while the worker still holds input
}

launch final : ()() = {
  buffer : MyBuffer = load()
  job : MyJob = makeJob(buffer)
  submit(job as last)                // error: settings and input cannot cross
}
```

#### 1.3 Crossing is declared: `sendable`

The compiler never tries to detect which threads reach a value. A value
crosses only through an API whose parameter declares that it goes to another
thread:

```zax
// illustrative
submit final : ()(job : MyJob sendable) = { ... }

submit(myIsolatedJob as last)     // fine: isolated
submit(myJobWithSharedCache)      // fine: its cache is a threaded pointer
submit(myJobWithLocalStrong)      // error: a local strong count cannot cross
```

A value is `sendable` when everything reachable from it is accessible or gated
(1.2). A generic `submit$(T)(job : T sendable)` is checked per specialization.
Inside `submit`, `job` is an ordinary value. The requirement goes on the
parameter because the job is what moves.

An owner whose type is hidden carries `sendable` in its own type (1.12).

#### 1.4 Isolation

Isolation is about containment: everything the value reaches belongs to it.
It is computed structurally for each concrete type, so a generic type is
classified per specialization and needs no annotation.

- **A `unique` pointer** allows no raw borrowers, so its pointee is isolated
  without any marker.
- **An owning raw pointer** (`* move`, `* last`) allows raw borrowers, so its
  pointee is isolated only when no raw borrower outside the value points into
  it. Tracking proves this, or a `fuse` claim asserts it.
- **`fuse` is a claim** that a pointer stays inside its owner's structure.
  The compiler accepts it where its tracking proves it, treats it as a
  `safe<...>` claim where it cannot, and reports a proved escape as an error.
- **`fuse inherit`** on an element type's members is the element type's half
  of the agreement: its pointers stay inside whatever structure fuses it.
  This follows the shape of `shadowable`, where the outer declaration grants
  and inner declarations opt in.
- **`type fuse never`** means only that the type never counts as isolated. An
  entity ID carries no pointer and causes no data race by itself; its danger
  is generational, beyond the compiler's view. It has no effect on `deep`; a
  type's own `deep` decides what independence means for it.

```zax
// illustrative
MyNode$(UseType : type) :: type {
  prev fuse inherit : MyNode$(UseType) *
  next fuse inherit : MyNode$(UseType) move *
  data : UseType
}

MyList$(UseType : type) :: type {
  head fuse : MyNode$(UseType) move *
  tail fuse : MyNode$(UseType) *
}

MyEntityId :: type fuse never {
  value : Integer
}

listOfInts : MyList$(Integer)               // isolated
listOfIds : MyList$(MyEntityId)             // not isolated: a type that is never isolated is reachable
listOfShared : MyList$(MyThing * strong)    // rejected at a thread boundary: local count
```

**Fused local `strong` families.** A local `* strong` family may cross when
every pointer in the family is fused inside one structure. Such a structure
crosses only by `as move` or `as last`, never by `copy`: a copy would leave
two structures on different threads sharing nodes, and `deep` never clones
what a pointer points to. Copying a fused `* strong` out of its structure
breaks the `fuse` claim, so that copy is an error.

```zax
// illustrative
MyGraph :: type {
  nodes fuse : MyNode * strong [0..]   // claim: every strong pointer to these nodes lives in this MyGraph
}

graph : MyGraph * unique = @
submit(graph as last)                  // fine: the whole family moves together
```

#### 1.5 Grants

A gated place is read or written only through a grant. There are two ways to
write one.

**The `grant` phrase** takes the place's governing mutex itself. The
destination decides read or write:

```zax
// illustrative
entries : & = grant cache                // write lock, held until entries ends
view : readonly & = grant cache          // read lock, held until view ends
snapshot : readonly = grant cache        // a copy: the lock is taken for the copy and released at once
```

- With no access stated, as in `entries : & = grant cache`, `grant` takes a
  write lock. Too strong is safe; it is only slower.
- `&` is what keeps the granted path. Without it, the declaration copies the
  value and the lock ends with the copy.
- `granted` is inferred from `grant` and need not be written.
- `grant` on a path that is already granted is an error, because it would
  suggest a second lock.
- `grant` needs a known mutex (1.6, 1.7). On a place whose caller brings the
  mutex (`gated()`, `threaded()`), `grant` is a compile error. On an erased
  `threaded` pointer, it panics if the block has no mutex.

These short forms put design pressure on the later rules for partially
written types (4.12).

**The explicit form** uses a lock the code already holds:

```zax
// illustrative
lock := cacheMutex.lockWrite()
entries := cache->grant(lock)            // checked against cache's governing mutex
```

Rules for every grant:

- **The lock decides read or write access,** and the grant never gives more
  than the declared types allow. A write lock on a pointer whose pointee is
  declared `readonly` still yields a `readonly` path.
- **A grant cannot outlive its lock.** Lifetime analysis treats the grant as
  borrowing from the lock. A grant that would survive `unlock`, and any
  borrow formed under a grant that would survive the lock, is an ordinary
  lifetime error. Several places can be granted under one lock.
- **A grant never adds write access.** `readonly` and `immutable` keep their
  current meanings. Zax already allows several writable aliases, so threads
  that need to write hold writable paths, and the gate is what prevents the
  race.
- **For locking, a write is any change to the value or to the bookkeeping it
  contains.** Copying or ending a local `strong` member changes a count. So
  through shared data it needs a write grant, even when the data is
  `immutable` (1.8).
- **A grant strips only the gate it opens.** The granted path has the place's
  type without that one gate. Members with their own gates stay gated.
- **Same-thread repeated grants under a held lock are ordinary aliasing.** A
  thread holding a lock may grant the same place twice with `->grant(lock)`;
  that gives two ordinary paths on one thread, which Zax already allows.

**What a grant covers:** direct members, `unique`-owned values, owning raw
pointees (given the outside-borrower condition in 1.4), and fused pointers.
It does not cover members with their own gates, or the pointees of
`threaded` pointer members, which have their own governing mutex. The pointer
members themselves are covered, so a granted path may copy, reset, or replace
them.

**Passing granted values to functions.** A granted path converts to an
ordinary parameter exactly when the type is isolated relative to the grant,
meaning the grant covers everything the function could reach. A function that
needs a granted path declares `granted` on the parameter or the receiver. The
caller passes a path that is already granted, or writes `grant`:

```zax
// illustrative
rotate final : ()(shape : MyShape writable &) = { ... }
rebuild final : ()(layer : MyLayer granted writable &) = { ... }

shape : & = grant sharedShape
rotate(shape)            // fine: MyShape is isolated, so the grant covers everything rotate reaches

rebuild(grant sharedLayer)   // the caller takes the lock for the call
rebuild(localLayer)          // fine: an exclusive value may go where a granted one is expected
rebuild(sharedLayer)         // error: sharedLayer is gated; grant it, or pass a granted path
```

**Several grants at one call** are acquired together:

```zax
// illustrative
merge final : ()(into : MyTable granted writable &, from : MyTable granted readonly &) = { ... }

merge(grant left, grant right)
```

- **Shared mutex:** a mutex that governs several of them is locked once, at
  the strongest access any of them needs. The call site compares mutexes, by
  identity at compile time or by address at runtime.
- **Distinct mutexes** are locked in address order. Two threads making the same
  call with the arguments swapped then cannot deadlock; parameter order would
  allow that classic deadlock.
- **A lock the caller already holds:** the caller passes it with the explicit
  `->grant(lock)` form. Taking the same mutex again is a compile error when
  the compiler can see it, and a defined panic otherwise, through the mutex's
  owner record (1.10).

**Narrow grants.** To give code access to one member under the outer lock,
grant the whole value and pass the member's granted path on, or form an
interior pointer and grant through it (1.9).

#### 1.6 Gates on members and globals

A gate on a member or a global is declared with the place. The argument names
what governs the place. The name resolves to one declaration, so its category
decides the meaning; capitalization only reinforces the intent.

| Form | Governing mutex | Grant check | `->mutex()` |
| --- | --- | --- | --- |
| `gated(MyMutexType)` | A mutex of that type, stored beside the place | Address comparison | Static |
| `gated(myMutex)`, global | That mutex | Address comparison | Static |
| `gated(myGatedGlobal)` | Whatever governs that global | Address comparison | Static |
| `gated(_.memberName)` | That member, if it is a mutex, or whatever governs it | Address comparison | Static |
| `gated(MyType.memberName)` | A type-owned `once` value, used the same way | Address comparison | Static |
| `gated()` | Brought by the caller | None: a claim, visible at the declaration | Compile error |

```zax
// illustrative
MyScene :: type {
  meshes : MyMesh[0..] gated(MyMutex)          // stores its own mutex
  materials : MyMaterial[0..] gated(_.meshes)  // governed by the same mutex
  scratch : MyScratch gated()                  // the caller brings the mutex, under a claim
}

frameStats : MyStats gated(statsMutex)          // a global: active once poisoned
assetCache : MyAssetCache threaded(assetMutex)  // a global: always active
```

- **One mutex may govern many places.** Each place reaches exactly one
  governing mutex, fixed by its declaration. An alias of a gated place stays
  gated with the same governance, as an alias can add `readonly` but never
  remove it.
- **The governing mutex is always found statically,** or through the control
  block for `threaded` pointees (1.7). No function needs to be specialized
  per mutex.
- **An ungranted reference to a gated member or global cannot be passed to
  code that would grant it.** The reference cannot carry its governance.
  Code passes the container, a pointer, or a granted path instead.
- **A holder can gate a place without the type author's cooperation.**
  `appTable : MyTable gated(appMutex)` works for any `MyTable`. Gates on a
  type's own members are needed only when its members must be protected
  individually.
- **`gated(MyType.memberName)`** depends on type-owned `once` values, which
  are future work in the global and `once` lifetimes raw input.
- **`gated()`** claims that every grant of the place uses the same mutex.
  Debug tooling may record which mutex each place was granted under and
  report a mismatch; normal builds check nothing.

**When member gates are active.** A member gate is active only when its
container is reached through a gated path, such as a `threaded` pointee or a
gated global. When the container is reached exclusively or through a local
family, the member gate does nothing:

```zax
// illustrative
owned : MyScene * unique = @
owned.meshes.append(myMesh)          // fine: exclusive container

local : MyScene * strong = @
local.meshes.append(myMesh)          // fine: a local family never leaves this thread

shared : MyScene * strong threaded(MyMutex) = @
shared.meshes.append(myMesh)         // error: the container is gated, so meshes needs a grant
```

**Globals.**

- **A global without a gate** belongs to one thread. Access from code that a
  `threaded` entry point reaches is an error (1.11).
- **A global declared `gated(...)`** is active only once poisoned: once some
  `threaded` entry point's call graph reaches it. Until then, access needs no
  lock.
- **A global declared `threaded(...)`** takes the same argument forms and is
  always active, on every thread. `threaded()` on a global means always
  active, with the caller bringing the mutex under a claim.

**Stack values shared with another thread** are gated like a global. The gate
handles concurrent access; that the spawning frame outlives the worker is the
programmer's responsibility under a claim, until parallel algorithms make it
provable (4.1).

#### 1.7 `threaded` pointer families

Pointer-layer `atomic` is retired. `threaded` replaces it, and `atomic` is
left free for value-level atomics.

| Declaration | Counts | Control block holds | `->mutex()` |
| --- | --- | --- | --- |
| `MyCache * strong` | Plain | Nothing extra | Compile error |
| `MyCache * strong threaded(MyMutex)` | Atomic | A `MyMutex` | Static `MyMutex &` |
| `MyCache * strong threaded()` | Atomic | No mutex: the caller brings one, under a claim | Compile error |
| `MyCache * strong threaded` | Atomic | Whichever the block has: the static knowledge was erased | Through the lock contract; panics if none |

`weak` follows the same forms, and acquires the matching `strong` form.

**A `threaded` pointee must be used in a thread-safe way.** That means one of
these:

- **It is immutable with no mutable roots,** and is read freely (1.8).
- **It is used through `concurrent` operations** that need no grant (1.12).
- **It is granted through its governing mutex:** the control block's mutex, or
  a caller-supplied one for `threaded()`.
- **It is granted through a member's own gate,** for members that declare one.

```zax
// illustrative
config : MyConfig immutable * strong threaded() = draft as last   // read freely
queue : MyWorkQueue * strong threaded() = @
queue.push(job)                                                   // a concurrent operation
cache : MyCache * strong threaded(MyMutex) = @
other := cache                                                    // copying the pointer needs no grant
entries : & = grant cache                                         // anything else needs a grant
```

**Conversions.** Widening loses only static knowledge; narrowing is checked:

```zax
// illustrative
erased : MyCache * strong threaded = cache                 // fine: from threaded(MyMutex) or threaded()
typed : MyCache * strong threaded(MyMutex) = erased        // vacant unless the block stores a MyMutex
loose : MyCache * strong threaded() = erased               // vacant if the block stores any mutex
```

The narrowing to `threaded()` must be checked. Otherwise a pointer to a block
with its own mutex could be granted with a caller's mutex, and two mutexes
would govern one value.

**Control blocks.**

- **A `threaded` block** records whether it stores a mutex and where, so that
  erased grants and `->mutex()` can find it. That is roughly one pointer plus
  the lock contract's dispatch information; it is null for `threaded()`.
- **A `threaded(MyMutex)` block** also contains the mutex itself, sized to its
  type.
- **Local `strong` blocks** carry nothing extra.
- **A `unique shareable` dormant block** reserves only what its declaration
  says, for example `MyCache * unique shareable threaded(MyMutex)`. Otherwise,
  becoming `threaded` with a mutex allocates a new block through the existing
  transactional route. A local family becomes `threaded` only through
  `unique shareable`, because exclusivity is needed to change how counts are
  done.

**Other rules.**

- **No gate is ever declared on a pointee.** The control block's mutex is the
  only allocation-level governance. Finer governance comes from member gates
  in the type definition. A gate written on a pointee would belong to one
  pointer declaration, and interior pointers and conversions would lose it.
- **A shared pointer member has no gate of its own.** Its value is protected
  by its container's grant. A pointer that needs a separate lock is wrapped
  in a small type whose member is gated.
- **Switching mutexes is not a language operation.** A program that needs it
  uses a mutex type that supports switching, such as
  `threaded(MySwappableMutex)`.
- **`threaded` counts never make the pointee's operations safe by
  themselves.** The gate does that.

#### 1.8 Immutable data shared without a grant

Shared immutable data is read without a grant when no mutable root to the
allocation remains. Entering shared ownership through an exclusive owner
proves this:

```zax
// illustrative
draft : MyConfig mutable * unique shareable = @
draft.load(path)
config : MyConfig immutable * strong threaded() = draft as last   // the only owner becomes immutable here
submit(config)                                                    // fine: no mutable root exists
```

At the conversion, `draft` was the only owner. Every later `strong` copy, and
every `weak` pointer acquired back to `strong`, inherits the `immutable`
pointee. Turning `immutable` back into `mutable writable` is already `unsafe`.

- **A temporarily immutable path,** such as a held loan, is not `sendable`.
- **`immutable` gains one locking rule.** Reading through, including reading
  through a fused local `strong` member, needs no lock. Changing a local count
  is a write to the contained bookkeeping (1.5), so it needs a write grant
  even though the value is immutable:

```zax
// illustrative
MyTheme :: type {
  palettes fuse : MyPalette * strong [0..]
  current fuse : MyPalette * strong
}

theme : MyTheme immutable * strong threaded(MyRwMutex) = draft as last

colors := theme.current.colors              // no lock: reading through changes no count

view : readonly & = grant theme
mine := view.current                        // error: copying a local strong needs exclusive access

edit : & = grant theme                      // a readonly path, because the value is immutable, but exclusive
mine := edit.current                        // fine: no other thread can touch the count now
```

Destruction is safe: it happens once, when the last `threaded` owner ends, and
no other thread holds the value then.

#### 1.9 Interior pointers through gated members

`inner` names a place without accessing it, so it may pass through gated
members without a grant. The gate is enforced when the resulting pointer is
granted:

```zax
// illustrative
MyMesh :: type {
  vertices : MyVertexBlock
}

MyScene :: type {
  mainMesh : MyMesh gated(MyMutex)
  otherMesh : MyMesh
}

shared : MyScene * strong threaded(MyMutex) = @

plain : MyMesh * strong threaded = inner shared.otherMesh
otherView : & = grant plain           // the control block's mutex; no search

block : MyVertexBlock * dynamic strong threaded = inner shared.mainMesh.vertices as dynamic
vertices : & = grant block            // the path leads to mainMesh's mutex; the result covers only vertices

wrong : MyVertexBlock * strong threaded = inner shared.mainMesh.vertices
// error: the path passes through gated mainMesh, so the pointer must be dynamic
```

- **An interior pointer whose path passes through a gated member must be
  `dynamic`.** Its grant reads the path and uses the innermost gate on it. If
  that gate is `gated()`, the grant takes the caller's lock unchecked, under
  the claim.
- **A plain interior pointer is therefore guaranteed never to lie under a
  gated member.** Its grant always uses the control block's governance, with
  no root comparison and no layout search.
- **Dropping `dynamic` checks the path.** If the path passes through a gated
  member, the result is vacant, as for a failed claim. One check at the drop
  replaces a check at every grant.
- **Other interior pointers may still be `dynamic`** for its other benefits:
  faster outer casts, owning from inside for `unique` and owning raw
  pointers, and the dispatcher for contract pointers.
- **Gate activity follows the family.** An interior pointer has the family of
  the pointer it came from, so gates along its path are active only in a
  `threaded` family.
- **`OpaqueOwner` recovery of an erased interior pointer** needs the same
  check as dropping `dynamic`.

This rule applies the principle in section 2: the code that forms a pointer
through a gated member pays for finding that gate, not every `threaded`
pointer in the program.

#### 1.10 Grant checks and the lock contract

**What a grant checks.** A grant compares the lock's mutex with the place's
governing mutex:

| Governance | Check |
| --- | --- |
| Stored or named mutex | The lock's mutex address must equal the governing mutex's address; a mismatch panics. When the lock came from that place's own lock call, the check is trivially true and can be removed |
| Caller-supplied (`gated()`, `threaded()`) | None: a claim at the declaration |
| Erased `threaded` | Checked if the block stores a mutex; claimed if it does not |

**Vacant pointers.** A grant through a vacant pointer is a defined panic, or a
compile error when the compiler proves the pointer vacant. A grant already does
runtime work, so the vacancy check costs almost nothing; `p.` stays unchecked
for cost reasons.

**The lock contract.** Mutex types come from libraries, but the language
relies on a minimum contract, through which an erased `threaded` pointer's
`->mutex()` is reached:

- `lockRead()` and `lockWrite()` return a lock token that records the mutex it
  came from. Grants compare that record.
- `tryLockRead()` and `tryLockWrite()` attempt the lock without waiting and
  return an optional lock token. They may fail even when the mutex is free. A
  mutex that cannot attempt without waiting returns absent every time.
- On a mutex that only locks exclusively, `lockRead()` takes the exclusive
  lock; the grant is still `readonly`.
- The mutex records its owning thread, so locking it a second time on the same
  thread is a defined panic rather than a silent deadlock.

#### 1.11 `->`: control information

`.` reaches a place's value. `->` reaches the control information attached to
the place: a pointer's allocation record, control block, or containment path,
or a gated place's governance. It never reaches the value.

- **Every type has `->`;** the calls available depend on the type. `->` may
  later serve reflection.
- **Every `->` operation is a call.** `p->strongCount()` reads as a momentary
  observation that may be stale as soon as it returns.
- **Questions and actions are treated differently:**
  - A question whose answer is known at compile time, such as `->hasMutex()`
    on `threaded(MyMutex)` or `->isAllocationRoot()` on a plain `unique`,
    describes the form. Only `if compile` may test it; a plain `if` is an
    error. This follows the existing `is fulfilled` rule in contracts. In a
    generic body, a plain `if` is allowed, and each specialization removes
    the branch that cannot run.
  - A question on an erased form is answered at runtime. On a vacant erased
    pointer it answers "nothing", for example `->hasMutex()` is `false`.
  - An action that can never succeed is a compile error, for example
    `->mutex()` on `threaded()`. An action that fails at runtime panics.
- **Vacancy is asked with `?`.** `->isNothing()` is the spelled-out pointer
  form of `!?p`; teaching presents `?`, and mentions `->isNothing()` only
  where pointer queries are listed.
- **References have no `->` of their own.** `->` on a reference reaches the
  referenced place's control information, as `.` reaches its value.
- **`reset p`, `vacate p`, `?p`, and `p.` keep their current meanings.**

The threading calls:

| Call | Meaning | No mutex, known statically | No mutex, found at runtime | Vacant | Mutex held elsewhere |
| --- | --- | --- | --- | --- | --- |
| `->hasMutex()` | Whether a governing mutex is stored or named | Folded to `false` | `false` | `false` | `true` |
| `->mutex()` | The governing mutex: static type, or the lock contract | Compile error | Panic | Panic | Returns it |
| `->readLock()`, `->writeLock()` | Lock the governing mutex | Compile error | Panic | Panic | Waits |
| `->tryReadLock()`, `->tryWriteLock()` | Attempt without waiting | Compile error | Panic | Panic | Absent |
| `->grant(lock)` | Grant with a lock already held | Allowed, unchecked | Allowed, unchecked | Panic | Not applicable |

```zax
// illustrative
erased : MyCache * strong threaded = someCache

if erased->hasMutex() {
  entries : & = grant erased             // the block's own mutex
} else {
  entries := erased->grant(appMutex.lockWrite())   // the caller brings one, under the claim
}

holder : MyCache * strong threaded(MyMutex) * unique = @
holder->isAllocationRoot()               // about the outer unique pointer
holder.->writeLock()                     // about the inner threaded pointer
```

Other `->` calls aligned: `->strongCount()`, `->alive()`,
`->isAllocationRoot()`, and `->isNothing()`. The wider per-role catalog is raw
input (4.9).

#### 1.12 Functions and owners across threads

**`concurrent` functions** are callable on a gated value without any grant:

```zax
// illustrative
MyCounter :: type {
  hits : MyAtomicInteger

  record final : ()() concurrent = {
    _.hits.increment()              // allowed only because increment is itself concurrent
  }

  reset final : ()() writable = {
    _.hits.store(0)
  }
}

counter : MyCounter * strong threaded() = @
counter.record()           // fine: no grant needed
counter.reset()            // error: needs a grant
```

- **`concurrent` is a declared promise,** not inferred. A body edit cannot
  silently remove it, and contract members and separately compiled functions
  need the declaration. The compiler checks the body at the declaration.
- **The body may touch** only value-level atomics, other `concurrent`
  functions, and members it grants explicitly.
- **A `concurrent` function is also callable on an ungated path.**
- **Calling a fixed (`final`) function needs no lock** just to find it.
  Reading a varying callable member is reading data, so it needs a grant.
- **The same word serves parallel algorithms'** requirement that a callable
  may be invoked concurrently from several threads (4.1).

**`granted` receivers.** A function that declares its receiver `granted` needs
a granted `_`. The caller either calls it on a granted path, or writes `grant`:

```zax
// illustrative
MyStats :: type {
  name : String

  rename final : ()(newName : String) writable granted = {
    _.name = newName
    _.touch()                      // _ is already granted, so no lock is taken
  }

  touch final : ()() writable granted = { ... }
}

stats : MyStats * strong threaded(MyMutex) = @
(grant stats).rename("totals")     // the caller takes stats' write lock for the call
stats.rename("totals")             // error: stats is gated; grant it first

owned : MyStats * unique = @
owned.rename("totals")             // no lock: the gate is inactive on an exclusive path
```

- **Every lock acquisition is visible in source,** as `grant` or
  `->grant(lock)`. Lock points are where deadlocks and stale reads happen, so
  a reader can find every one.
- **Inside the function, `_` is granted,** so further `granted` calls on it
  take no lock, and no recursive mutex is needed. Reaching the same object
  again through a different gated path inside the call is a self-deadlock;
  the mutex's owner record turns it into a panic.
- **Per-call locking invites stale reads.** A value read in one granted call
  and written back in a later one is the mutational-correctness problem. That
  is for lints, not errors (4.6).

**Callables bound to a shared receiver** follow the same rule as receivers.
Today's `bound strong atomic` and `bound weak atomic` slots become `threaded`
forms. The bound receiver, meaning a lambda's captures or the bound object,
is a `threaded` pointee, so it is gated:

```zax
// illustrative
counter := [[ total ]] ()() bound strong threaded(MyMutex) {
  total += 1
}
(grant counter)()          // the caller takes the receiver's lock for the call
counter()                  // error: the callable is not concurrent; grant it first

ticker := [[ hits ]] ()() bound strong threaded() concurrent {
  hits.increment()         // hits is a value-level atomic
}
ticker()                   // fine: a concurrent callable needs no grant
```

- **A threaded-bound callable can be invoked plainly only if it is
  `concurrent`.** Otherwise the caller writes `(grant callback)()`, which
  needs a known mutex, as every `grant` does.
- **A `bound weak threaded` slot** acquires a `bound strong threaded` receiver
  first; the same rule then applies.
- **`callback->mutex()` and the other `->` threading calls** follow 1.7 and
  1.11 for the slot's receiver.

This resolves dry-run issue F4.

**Owners whose type is hidden** (carried from 045). An erased owner's type says
whether it is `sendable`. This is checked when the owner is formed, while the
original type is visible:

```zax
// illustrative
shapeOwner : Drawable loan sendable * dynamic unique =
  myCircleOwner.drawing as dynamic as last     // checked here: Circle is sendable
submit(shapeOwner as move)                      // fine: the pointer type says so

other : Drawable loan * dynamic unique = myWidgetOwner.drawing as dynamic as last
submit(other as move)                           // error: other's type does not promise it
```

- **A `dynamic` interior owner** is checked against the whole allocation's
  type, which `inner ... as dynamic as last` sees.
- **The same property covers where the hidden destructor may run.**
- **A `threaded` erased owner** needs nothing extra for access, because its
  governance is in the control block.
- **Recovery from an `OpaqueOwner`** must not produce a typed owner that
  promises more than the erased one did.
- **Compared with 045's options:** forbidding transfer until a cast to a
  visible type would make contract-owner transfer almost unusable, and a
  runtime record would turn a compile error into a runtime failure.

#### 1.13 Thread entry points, globals, and startup

**Threads start only at functions declared `threaded`.** `threaded` is part of
the function's type, so a stored callable that will be spawned must have a
`threaded` callable type. Indirect spawns are then visible in types. Spawnable
entry points return no values; results come back through `async`/`await`.

**The "fruit of the poison tree".** A global is poisoned when a `threaded`
entry point's call graph reaches it:

- A poisoned undeclared global is a compile error. The diagnostic shows the
  chain of calls from the entry point.
- A poisoned `gated(...)` global needs a lock everywhere, including code that
  no entry point reaches.
- A `threaded(...)` global always needs a lock.
- Callables and opaque values that flow into an entry point carry the
  poisoning with them. Other callables and opaque values are not affected.
- Source modules are compiled together, so the whole-program search runs. A
  library that touches undeclared globals from a thread entry point fails to
  compile there. Some libraries will not work with several threads, which is
  acceptable.
- `async` is not inherently threaded. An event loop on one thread can run all
  async work; poisoning starts only where async work crosses a `threaded`
  boundary.

**Binary exports.**

- **An exported function is single-thread** unless marked `[<threaded>]`
  (placeholder spelling). `[<threaded>]` means callable from any thread: it is
  a poison root for the library's own search, and it may return values.
  `threaded` on a function's type stays the spawnable entry point.
- **The importer sees the marking.** If an importer's search reaches an
  unmarked export from a `threaded` entry point, the importer gets the compile
  error. Neither side needs a runtime check.
- **An exported global that the library's search poisons** is exported as
  always locked.
- **An exported global the library does not poison** can be reached only from
  single-thread code. A direct access from an importer's threaded code is a
  compile error in the importer.
- **Whether an exported global is locked depends on the library's internals,**
  so a library change that newly poisons one is an ABI compatibility event.

**`once` values and startup.**

- **The search decides whether a `once` value needs its construction guard.**
  A `once` value reached only from code no entry point reaches is constructed
  without a lock. One that is poisoned is guarded, so concurrent first calls
  construct it once. `[<lock-free>]` becomes a claim that a poisoned `once`
  value is still constructed on one thread.
- **No thread may be spawned before global construction completes.** A spawn
  reachable from a global initializer or a startup `once` constructor is a
  compile error, found by the same call-graph walk started from initializers.
  For what the walk cannot follow, a spawn before the runtime "end of global
  construction" marker panics. Compile-time execution uses the same marker at
  its own startup boundary.
- **A single spawn can be guaranteed.** Some form will promise that a
  `threaded` entry point is spawned at most once. A global reached only from
  such an entry point then belongs to that one thread. The mechanism is raw
  input (4.2).

#### 1.14 Compile errors beyond the specification are allowed

The rule is asymmetric:

- **Proving an error.** A compiler that can prove an error may report it as an
  error, even when another compiler cannot see the problem, and even when the
  specification describes how errors are normally found. A grant through a
  pointer the compiler proves vacant is an example: the code would certainly
  panic.
- **Proving safety.** A compiler that can prove something safe that the
  specification does not require it to prove still needs the explicit
  `safe<...>` claim. That compiler can enforce the claim through a
  verification directive. Acceptance of a claim-free form never depends on one
  compiler's cleverness.

```zax
// illustrative
cache : MyCache * strong threaded(MyMutex)     // proved vacant here
entries : & = grant cache                       // a compiler that proves the panic may reject this
```

This is a general rule for the safety and analysis owner, not a threading
exception. It corrects two current statements:

- **The safety owner's "Language contracts and compiler analysis".** It lists
  "a claim proved false" as the only case rejected beyond the selected
  contract. It gains the general case: any proved error.
- **The [compiler-agreement](../raw/compiler-agreement-principle.md) raw
  principle.** Its first sentence says validity "depends only on rules the
  specification states". Its wording is revised to apply that only to
  accepting code as safe. Its reasoning, "adding required errors later breaks
  them", no longer applies to errors a compiler proves; it still applies to
  claims that the specification does not require.

This resolves dry-run issue F1.

#### 1.15 Aligned spellings

- **Aligned:** `gated(...)`, `gated()`, `granted`, `grant` (phrase),
  `threaded`, `threaded(...)`, `threaded()`, `sendable`, `concurrent`, `fuse`,
  `fuse inherit`, `type fuse never`, and `->`.
- **Placeholder:** `[<threaded>]` for exports.
- **Illustrative:** the names of `->` calls and of lock-contract calls. Settle
  these with the operator owner at promotion.

**"Grant" belongs to threading.** Partials currently use "grant" for
visibility: "a visibility grant, written `Path :: expose partial`", "a
granted partial". That prose is renamed to match the `expose` keyword: "a
partial exposure" and "an exposed partial". No syntax changes. The rename
also covers:

- the intent category `grant-redirected-selection`, which becomes
  `exposure-redirected-selection`;
- the partials heading "Put grants at the top of a block", and the links to
  its anchor;
- example variables named `grant` in the `using`, `except`, declarations,
  function invocation, source structure, and core flow control owners, which
  are renamed (for example to `permit`). Phrase words don't reserve
  identifiers, so those examples stay valid, but a variable named `grant`
  beside a `grant` phrase would confuse readers.

Ordinary English uses of "grant", such as "grants no lifetime proof", stay.
This resolves dry-run issue F2.

#### 1.16 Declaration forms that are claims

Some claims are written as declaration forms rather than `safe<...>`
enclosures. The safety owner lists each form with its category, following the
precedent that an unchecked-promise directive is itself the visible marker of
its promise:

| Declaration form | You vouch that | Category (proposed name) |
| --- | --- | --- |
| `gated()` on a member or global; `threaded()` on a global | Every grant of this place uses the same mutex | `single-mutex` |
| `* strong threaded()` | Every grant of this pointee uses the same mutex | `single-mutex` |
| `fuse`, and `fuse inherit` where it applies | This pointer stays inside its owner's structure, unless tracking proves it | `fused` |

The safety owner's rule for markers becomes: a claim uses `safe<...>`, or a
declaration form listed as a claim. The other properties of narrow markers
still hold: each form names its category, attaches to the narrowest
declaration, and changes only that proof. Claims that remain ordinary
`safe<...>` enclosures:

- `thread-outlives`: a stack value shared with another thread outlives the
  worker, written at the site that shares it;
- `[<lock-free>]`: an unchecked-promise directive, already covered by the
  directive rules.

This resolves dry-run issue F3.

### 2. Candidate language principle

**The code that introduces a cost declares it.** A value whose declaration
asks for nothing must never become more expensive because of how other code
uses it elsewhere.

Threading examples:

- **Interior pointers through gated members.** If a plain interior pointer
  could lie under a gated member, every grant on every `strong threaded`
  pointer would have to check whether it is a root and possibly search the
  root type's layout. A plain, non-contained `myValue` would become expensive
  because someone else contained a value of its type inside a gated member.
  Requiring `dynamic` (1.9) puts the cost on the code that forms the pointer
  through the gate.
- **Gated globals** cost nothing until a `threaded` entry point reaches them
  (1.6). The code that introduces threading turns the gate on.
- **`grant`** makes every lock acquisition visible where it happens (1.12).

This is close to Zax's "explicit cost" goal, but sharper: it says *who* pays
and *where* the cost is declared. The maintainer agrees it is a general
principle. Whether and how it enters the principles owner is a promotion
decision.

### 3. Checks still needed before promotion

No design questions remain open. The checks listed here earlier were
completed by dry run 1. Their dispositions are recorded in "Section 3 checks"
under that dry run. The four issues dry run 1 raised were resolved in 1.12,
1.14, 1.15, and 1.16.

### 4. Deferred raw inputs

These were deliberately deferred. They are captured here so nothing is lost,
but they need not be answered before promotion. Each states its constraint on
the aligned model and a proposed destination; the destinations are written in
the promotion change set.

- **4.1 Parallel algorithms.** Borrowed state crosses threads only through
  algorithms that own the parallelism.
  - Borrows stay alive through the ordinary rule for synchronous calls.
  - Inside, the algorithm uses a claim that its workers finish, including on
    panic, and that their parts don't overlap.
  - Its callables must be `concurrent`: captures must be copies, borrows of
    held-`immutable` data, gated values, or `concurrent` operations.
  - Reductions and prefix sums are combined by the algorithm.
  - Exclusive slice views become a convenience for algorithm authors.
  - The stack-lending claim (1.6) waits on this.

  Destination: a new raw input on parallel algorithms.

  ```zax
  // illustrative
  parallelEach(values, [[ factor ]] (item : MyItem writable &) {
    item.scale(factor)          // fine: each worker reads its own copy
  })

  parallelEach(values, [[ total: & ]] (item : MyItem writable &) {
    total += item.weight        // error: every worker would write total at once
  })
  ```
- **4.2 Threaded functions and spawning.** Plan as if these exist:
  - a single-spawn guarantee, perhaps `once` on a global-scope `threaded`
    function; whether declaration-side or type-side is open, because
    declaration-side `once` already has a meaning;
  - single-thread confinement of globals to that thread, or to the first
    thread that touches them, with a runtime check;
  - the new thread's execution context: a copy that is `sendable`, a fresh
    context, or only an explicitly supplied one. Coupling to weigh: one
    module's context partial holding a local `strong` would break every
    spawn.

  Constraint: whatever a spawn copies or moves must be `sendable`.
  Destination: a new raw input on threaded functions, or the async raw input.
- **4.3 Effect tracking inside threaded code.** Ordinary indirect calls inside
  `threaded` code must state that they touch no undeclared globals. Within a
  module this can be inferred; at module boundaries it may need to be
  declared. Destination: the
  [purity and effects](../raw/purity-and-effects.md) raw input.
- **4.4 Value-level atomics and the memory model.** These are the base case
  for `concurrent` functions, and the word `atomic` is now free for them.
  Lowering to C++ makes the C++ memory model the natural floor; that is
  feasibility pressure, not a decision. Atomic pointer-value containers stay
  deferred with them. Constraint: a `concurrent` function never performs a
  non-atomic access to shared state.
- **4.5 Deadlock and lock ordering beyond one call.** The model orders the
  locks one call acquires (1.5), but not locks taken in different statements
  or functions. Possible future tools are declared lock levels and ranked
  mutexes. Destination: [safety](../raw/safety.md), as a named non-guarantee.
- **4.6 Generational and mutational correctness.** Named non-guarantees (1.1).
  Possible tooling:
  - a generation-checked handle library type;
  - a lint when a value read under one grant flows into a write under a later
    grant of the same governance, which covers successive `granted` calls;
  - a lint suggesting one explicit grant when several `grant` calls on the
    same value sit in one scope, for efficiency.

  Destination: [safety](../raw/safety.md), next to its reentrancy case 3.
- **4.7 Thread affinity and destruction scheduling.** Affine values and
  destructors are in the "rejected" group unless destruction can be scheduled
  on the right thread. Syntax and scheduling wait for a concrete affine type.
  Destination:
  [pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md#thread-affinity-and-release),
  whose section on contract owners is rewritten to point at the 1.12 rule.
- **4.8 Async.** The model constrains async through:
  - `sendable`;
  - entry-point poisoning (1.13);
  - parallel algorithms (4.1);
  - threaded functions (4.2).

  The async raw input's "cross-thread preparation" contract overlaps
  `sendable`; reconcile them at promotion. Destination:
  [async](../raw/async.md).
- **4.9 `->` beyond threading.** A per-role catalog:

  | Role | Candidate calls |
  | --- | --- |
  | Borrowing raw | None for ownership; possibly future calls about the pointer's own representation |
  | Owning raw and `unique` | `isAllocationRoot()`, `isNothing()`; later allocation queries |
  | `strong`, `weak`, `unique shareable`, and their `threaded` forms | The above, plus `strongCount()`, `alive()`, and later `weakCount()`; the threading calls of 1.11 on `threaded` forms |

  - The deferred allocator queries in
    [pointer and arena mechanics](../raw/pointer-and-arena-mechanics.md#allocator-and-control-block-queries)
    (`allocator of`, `overhead as`, `weak count probe`) would become `->`
    calls. That input's rule carries over: asking a borrowing raw pointer
    about its allocation needs proof of a known allocation, or `unsafe`.
  - Custom control blocks would have a natural place for their own calls.
  - Reflection may use `->` too.

  Destination: that raw input.
- **4.10 Concurrent cycle collection.** A process-wide collection pass must
  coordinate threads, `threaded` families, and grants. Destination: async or
  collection work, as the async raw input already records.
- **4.11 Splitting types into mutable and immutable variants.** The
  maintainer's position: Zax should not split one type into separately named
  mutable and immutable types (an Objective-C `MutableDictionary` and
  `Dictionary` pair). `MutableDictionary immutable` is tolerable;
  `ImmutableDictionary mutable` is not. `immutable` can never become
  `mutable`, but `mutable` can become `immutable`. Raw work on the split
  should instead focus on how a type can be forced to carry `immutable` by
  declaration. Destination:
  [mutability-indexed type families](../raw/mutability-indexed-type-families.md),
  "Declaring which qualifiers a type allows". Not a threading constraint,
  because grants never add write access.
- **4.12 Partial types for grants.** Design pressure on the later rules for
  partially written declaration types:
  - `granted` is inferred from `grant`;
  - an access qualifier alone chooses the lock: `view : readonly & = grant cache`;
  - `&` is required to keep the granted path;
  - `entries := grant cache` means the same as `: & =` if `:=` keeps
    references from reference-producing expressions; otherwise it is a copy,
    and a lint warns, because taking a lock only to copy is rarely intended.

  That later work may reverse these if partial-type rules turn out
  differently. Destination: to be proposed at the dry run.
- **4.13 Initialization order.** One thread touching a global during startup
  before that global's initializer has run is an ordering problem, not a
  threading one. Recommended combination: construct in dependency order found
  by walking each initializer's call graph, with a cycle as a compile error;
  and a runtime "not yet constructed" check, only in initializer-reachable
  code, for what the walk cannot follow. Destination: the
  [global and `once` lifetimes](../raw/global-and-once-lifetimes.md) raw
  input, which also records the new claim meaning of `[<lock-free>]`.
- **4.14 The lock contract's library owner.** Everything beyond the minimum in
  1.10, such as timed locks, upgradeable read locks, and swappable mutexes,
  belongs to the library that eventually defines mutex types. Destination: to
  be proposed at the dry run.

### 5. Owners the promotion would touch

Planning input for the dry run, not a dry run:

- **[Pointers, allocation, and arenas](../../language/pointers-and-arenas.md):**
  - `atomic` becomes `threaded`, `threaded()`, and `threaded(MyMutex)`, with
    the conversions;
  - thread transfer becomes the three outcomes and `sendable`;
  - control-block contents and costs;
  - interior pointers through gated members must be `dynamic`, and dropping
    `dynamic` checks the path;
  - `->` replaces `liveness probe`, `strong count probe`, and
    `is allocation root`;
  - `OpaqueOwner` and dynamic interior owners follow 1.12.
- **[Contracts](../../language/contracts.md):** atomic contract owners become
  `threaded`; transfer of contract owners follows 1.12.
- **[Lifetimes and references](../../language/lifetimes-and-references.md),
  "Thread boundary":** references are rejected at a thread boundary, except
  through parallel algorithms once those exist; grants borrow from their lock.
- **[Qualifiers](../../language/qualifiers.md):**
  - `gated` and `granted`, how a grant strips a gate, and what counts as a
    write for locking;
  - the concurrency boundary gains the rule for immutable data with no
    mutable roots;
  - the `concurrent` and `granted` receivers.
- **[Type definitions](../../language/type-definitions.md):** the
  `type fuse never` clause, and gated members with their storage.
- **[Containment paths](../../language/containment-paths.md):** dropping
  `dynamic` across gated members, and grants through paths.
- **[Declarations and bindings](../../language/declarations-and-bindings.md):**
  gated globals, `threaded` globals, and the `grant` declaration forms.
- **[Function invocation](../../language/function-invocation.md):** grants
  created at a call site, merged and ordered.
- **[Safety and analysis](../../language/safety-and-analysis.md):**
  - claim categories (section 3);
  - the rule from 1.14.
- **[Compiler directives](../../language/compiler-directives.md):**
  `[<threaded>]` and the new meaning of `[<lock-free>]`.
- **[Lambdas and callable composition](../../language/lambdas-and-callable-composition.md):**
  `threaded` and `concurrent` callable types.
- **[Execution context](../../language/execution-context.md):** only when 4.2
  settles spawn context.
- **[Operator catalog](../../language/operator-catalog.md):** `->` as
  control-information access, and the `grant` phrase; retire the superseded
  legacy `->` result form.
- **[Principles](../../language/principles.md):** possibly the principle in
  section 2.
- **Raw inputs:** async, pointer and arena mechanics, safety, purity and
  effects, mutability-indexed type families, global and `once` lifetimes, and
  new raw inputs for parallel algorithms and threaded functions.
- **The legacy [concurrency page](../../concurrency.md):** retire its thread
  material once promoted.
- **[The raw index](../raw/README.md):** new raw files, and the maintainer
  notes' retirement.

### 6. Preserved from the maintainer's notes

This content is unique to the notes, apart from findings already absorbed
above. It is kept here in case the notes are retired uncommitted.

- **Why Zax should not copy Rust's model.** Rust guarantees liveness and
  synchronized access but not generational or mutational correctness. Its
  tradeoffs push programs toward particular patterns:
  - a wrapper around every shared value;
  - unsafe external locking;
  - `Send` even when nothing about the value is thread-specific;
  - `Sync` on all global data;
  - cloning everything.

  Programs then adopt patterns, such as entity tables with reused rows, that
  avoid the checker without solving synchronization. "There are worse things
  than crashing": a security structure in the wrong state can be a
  vulnerability even without a memory error.
- **The rotation example of mutational correctness.** Read a shape's angle
  under a lock, release, compute a new angle from it, lock again, and write
  it. Every access was synchronized, yet the result is wrong if the angle
  changed in between. The same happens on one thread when a callback changes
  state during a call-out.
- **The original gate and grant sketch.** Several instances granted under one
  lock, each through its own binding object:

  ```zax
  // original illustrative sketch; superseded by gated(...) places, grant, and ->grant(lock)
  myMutex : MutexType
  a : TypeA gated
  b : TypeB gated
  aMutex : MutexInstance = a
  bMutex : MutexInstance = b

  myLock := myMutex.lock()
  aGranted : TypeA granted & = aMutex.grant(myLock, a)
  bGranted : TypeB granted & = bMutex.grant(myLock, b)
  bGranted.externalShared.value = 5    // error: access is not granted to the external instance
  ```
- **The design intent: tools rather than restrictions.** Zax should give tools
  that help prevent problems without restricting so severely that useful
  patterns are traded away.

### 7. Discarded or superseded during discussion

- **"Send by default; whatever isn't isolated arrives gated".** A gate can't
  protect lifetimes or count updates, so the three outcomes replace it (1.2).
- **Grants adding write access through `readonly` or `immutable` paths.**
  Rejected (1.5).
- **Detecting which threads reach a value.** Replaced by declared crossing
  (1.3) and declared gates (1.6).
- **`MutexInstance`, guard slots, first-grant binding, and rebinding.**
  Replaced by gates that name or store a mutex, checked by address, and
  `gated()`/`threaded()` for caller-supplied mutexes under a claim. Switching
  mutexes became a mutex type's job.
- **A dormant guard slot in every control block.** Replaced by `threaded`
  blocks recording their mutex, and `threaded(MyMutex)` blocks storing it
  (1.7).
- **`gated()` meaning "own guard", `gated(#)`, and `gated(external)`.**
  `gated()` now means the caller brings the mutex.
- **Opt-in guard slots and an implicit registry checking every guard.**
  Withdrawn with guard slots.
- **A panic on a second grant of the same place.** Same-thread repeated grants
  are ordinary aliasing.
- **A blind swap for binding.** Withdrawn with binding.
- **The `* strong gated` family.** A pointer whose count needs a grant would
  have to end under a lock, and a scope's lock always closes after the
  pointer it protects.
- **Gating implied by `atomic`, and the names `guarded` and `monitored`.**
  `atomic` names a mechanism, not the meaning, and `guarded` is too close to
  `gated`. Replaced by `threaded`.
- **`gated()` on the pointee or the pointer layer of a shared pointer, and
  gates declared on pointees.** Interior pointers and conversions would lose
  them (1.7).
- **Searching the root's layout at every grant.** Replaced by the `dynamic`
  requirement, so plain pointers never pay (1.9, section 2).
- **Requiring a static presence proof before a grant.** Replaced by a defined
  panic, or a compile error when vacancy is proved (1.10).
- **A general scoped-thread block (`parallelScope { spawn ... }`).** Replaced
  by parallel algorithms (4.1).
- **Grant calls split by access (`->read`, `->write`).** Replaced by the lock
  kind, or the destination, deciding access.
- **"try" meaning "if a mutex exists".** "try" means only "attempt without
  waiting"; existence is asked with `->hasMutex()`.
- **A plain `if` on a known answer as a lint.** Replaced by the `if compile`
  requirement, following `is fulfilled`.
- **`gated` as the marker for self-protecting functions.** It read as the
  opposite of its meaning. Replaced by `concurrent`.
- **Automatic grants taken implicitly at a call, and `as granted`.** `as`
  forms change nothing, while a grant takes a lock. Replaced by the `grant`
  phrase.
- **Ordering locks by parameter order.** It allows the swapped-arguments
  deadlock. Replaced by address order.
- **`transferable` and `type fuse ban`.** Replaced by `sendable`, which avoids
  colliding with the `transfer` clause, and `type fuse never`.
- **Exports assumed callable from any thread.** Replaced by single-thread
  exports unless marked `[<threaded>]`.
- **`entries := grant cache` as the teaching form.** Replaced by
  `entries : & = grant cache`, because `:=` may copy.

### 8. Teaching decision: "fruit of the poison tree"

The documentation rules forbid metaphors and invented labels in teaching. The
maintainer makes an explicit exception for "fruit of the poison tree" and
"poisoned", because the image describes the algorithm accurately: every
function a `threaded` entry point reaches is affected, and so is every global
those functions touch. The owner may teach the concept under that name. It
must still say the concrete rule in plain words where it is first used.
"Poisoned" is then defined as a term.

## Dispositions and promotion dry run

### Dry run 1: result FAIL

Dry run of the record as of 2026-12-10. It was read-only, apart from
recording this result. The record is complete enough to map, but four
material issues need alignment before a promotion change set can be fixed.
Everything else maps cleanly. The checks from section 3 are dispositioned in
"Section 3 checks" below.

#### Issues that require alignment

**F1. Finding 1.14 conflicts with current safety design.**

1.14 says a compiler may reject code it proves will panic, even when a less
capable compiler accepts it. The current
[safety and analysis](../../language/safety-and-analysis.md#language-contracts-and-compiler-analysis)
owner says the opposite for valid code:

- the selected contract defines what every compiler must prove;
- "one compiler's stronger private proof cannot make omitting [a claim]
  portable";
- only a claim that any compiler proves *false* is rejected beyond the
  contract.

The [compiler-agreement](../raw/compiler-agreement-principle.md) raw principle
gives the reason: "Adding required errors later breaks them." A claim proved
false describes undefined behavior. A grant through a vacant pointer is a
*defined* panic, so it is valid code under the current rules.

```zax
// illustrative
cache : MyCache * strong threaded(MyMutex)     // vacant
entries : & = grant cache                       // 1.14: a capable compiler may reject this
                                                // current safety: valid; it panics at runtime
```

Options:

- **(a) Revise 1.14.** The specification lists which vacancy proofs every
  compiler must make; those cases are portable errors. Beyond them, a
  compiler reports a proved panic as a warning at a level the build chooses.
- **(b) Keep 1.14 and revise the safety owner and the raw principle.** "Code
  proved to panic" becomes a second class that any compiler may reject.

Recommendation: (a). It keeps acceptance portable. The maintainer's point
survives as a diagnostic, and the "statically proved vacant" diagnostic in
pointers stays as it is.

**F2. "Grant" already means something in Zax.**

Partials use "grant" for visibility: "a visibility grant, written
`Path :: expose partial`", "a granted partial". It appears about 49 times in
[partials](../../language/partials.md), and in terms, declarations,
`using`, and other owners. Threading adds the `grant` phrase, the `granted`
qualifier, and `->grant`. A reader would meet "a granted partial" and "a
granted path" with unrelated meanings.

Options:

- **(a) Rename the partial wording to match its syntax.** The keyword is
  already `expose`: "a visibility grant" becomes "a partial exposure", and "a
  granted partial" becomes "an exposed partial". No syntax changes. The prose
  edit is mechanical and spans many files, as its own change set.
- **(b) Rename the threading words,** for example to `open`, `opened`, and
  `->open`. Every threading example changes, and "open" is weaker at saying
  "access was given".
- **(c) Accept the overlap** and teach both meanings. That is the lowest
  effort and a lasting source of confusion.

Recommendation: (a). The partial prose then matches the partial keyword, and
the threading words keep their meaning.

**F3. Declaration-level claims don't fit "markers are narrow".**

The [safety owner](../../language/safety-and-analysis.md#markers-are-narrow)
requires every claim to use the literal word `safe` and to enclose or name the
operation at the narrowest location. The model has three claims written
without that word:

- `gated()` and `threaded()`: every grant uses the same mutex;
- `fuse`: the pointer stays inside its structure.

There is a precedent for a marker without `safe`: an unchecked-promise
directive "is itself the visible marker of the promise".

```zax
// illustrative
MyScene :: type {
  scratch : MyScratch gated()       // a claim, written without safe
  tail fuse : MyNode *              // a claim, written without safe
}
```

Options:

- **(a) The safety owner admits declaration markers.** These forms join the
  categories table with their marker spelling. The rule becomes "a claim
  uses `safe<...>`, or a declaration form the safety owner lists as a
  claim".
- **(b) Spell the claims with `safe`,** for example `gated(safe)` or a
  `safe<fused>` declaration attachment. That is consistent, but noisier on
  every such declaration.
- **(c) Put the claim at each use site:** every grant of a `gated()` place
  sits inside `safe<single-mutex>{...}`. That is the narrowest form, and
  burdensome.

Recommendation: (a), following the directive precedent. `[<lock-free>]`
already fits as an unchecked-promise directive, with no change.

**F4. Bound callables with `atomic` receivers were not designed.**

[Lambdas](../../language/lambdas-and-callable-composition.md#storage-capacity-and-installed-target)
and
[declarations](../../language/declarations-and-bindings.md) define
`bound strong atomic` and `bound weak atomic` slots, and lambdas like
`[[ value ]] ()() bound strong atomic @{ myArena } { ... }`. Under `threaded`,
the bound receiver, meaning the lambda's captures or the bound object, is a
`threaded` pointee. So it is gated, and invoking the callable reaches it:

```zax
// illustrative
callback := [[ total ]] ()() bound strong threaded(MyMutex) {
  total += 1                       // the captures are gated: who holds the grant?
}
callback()                         // from two threads at once
```

Options:

- **(a) Same rule as receivers.** A threaded-bound callable can be invoked
  plainly only if its function is `concurrent`. Otherwise the caller writes
  `(grant callback)()`, which takes the receiver's lock for the call.
- **(b) A threaded-bound slot only accepts `concurrent` targets.**
- **(c) Captures in a threaded-bound lambda must be immutable or
  `concurrent`,** so invocation needs no lock.

Recommendation: (a). It reuses 1.12 unchanged, and the slot's `->mutex()`
follows from 1.7.

#### Section 3 checks

- **Contract owners and `OpaqueOwner` recovery: passes, with consequences.**
  Recovery already compares "the exact canonical target type and requested
  ownership/capability profile". So:
  - `sendable` joins the capability profile in the private witness, and
    erasing a `sendable` contract owner records it;
  - recovery to a typed owner gives the type's own structural `sendable`,
    which never promises more than the erased owner did;
  - recovery to a contract owner that requests `sendable` checks the
    witness, and gives a vacant result on mismatch;
  - erasing an interior pointer keeps its target, so recovery to a plain
    (non-`dynamic`) interior pointer under a gated member gives a vacant
    result, as dropping `dynamic` does (1.9);
  - forms change from `OpaqueOwner strong atomic` to
    `OpaqueOwner strong threaded`, the erased form.

  The 045 placeholder in
  [contracts](../../language/contracts.md#owning-a-value-through-a-contract)
  ("the program is responsible") retires.
- **`concurrent`: free.** It appears only in prose ("concurrent first use",
  "concurrent requests"). Those passages need no change.
- **Partial-type pressure (4.12):** no raw input exists. Destination: a new
  raw input, `project/raw/declaration-type-inference.md`, which also absorbs
  the "exact set of partially explicit qualifiers remain later design" line
  in declarations.
- **Directive kinds:**
  - `[<threaded>]` is a semantic control: it changes which code may reach
    which globals;
  - `[<lock-free>]` is an unchecked promise, whose check is its panic
    category.
- **Claim and panic categories.** Claim names depend on F3. Proposed: `fused`,
  `single-mutex`, and `thread-outlives` for stack lending. New panic
  categories, recorded in the
  [analysis-control registry](../raw/analysis-control-registry.md):
  - grant with the wrong mutex;
  - grant or lock through a vacant pointer;
  - lock call where no mutex exists;
  - spawn before startup completes;
  - second lock of a mutex on the same thread;
  - access before construction (4.13).

#### Proposed structure

**A new concept owner is needed:**
`language/threading.md`. Threading would otherwise be reconstructed from more
than ten owners, which the cohesive-teaching test forbids. It owns:

- the four failures and what is promised;
- the three outcomes, `sendable`, and isolation with `fuse`;
- gates, grants, the `grant` phrase, coverage, and grants at one call;
- member and global gates;
- `concurrent` and `granted` functions;
- immutable sharing;
- entry points, the "fruit of the poison tree", exports, `once` values, and
  startup;
- the minimum lock contract.

The other owners keep their domain rules and link to it.

| Concern | Owner |
| --- | --- |
| Threading model (above) | `language/threading.md` (new) |
| `threaded` pointer families, control-block contents and costs, conversions, interior pointers through gated members, pointer `->` calls | [Pointers, allocation, and arenas](../../language/pointers-and-arenas.md) |
| `->` as an operator; the `grant` phrase | [Operator catalog](../../language/operator-catalog.md), [operators](../../language/operators.md) |
| Erased contract owners: `sendable`, `threaded` | [Contracts](../../language/contracts.md) |
| `gated`, `granted`, `concurrent` receivers, canonical ordering with `threaded`, what counts as a write, the immutable rule | [Qualifiers](../../language/qualifiers.md) |
| `type fuse never`; gated members and their storage | [Type definitions](../../language/type-definitions.md) |
| Dropping `dynamic` across gated members | [Containment paths](../../language/containment-paths.md) |
| Gated and `threaded` globals; `grant` declarations; callable storage roles | [Declarations and bindings](../../language/declarations-and-bindings.md) |
| Grants made at a call: merging and ordering | [Function invocation](../../language/function-invocation.md) |
| `threaded` and `concurrent` callables; threaded-bound slots (F4) | [Lambdas and callable composition](../../language/lambdas-and-callable-composition.md) |
| Thread boundary for references; grants borrow from their lock | [Lifetimes and references](../../language/lifetimes-and-references.md) |
| Claims (F3), panic categories, compile errors (F1) | [Safety and analysis](../../language/safety-and-analysis.md) |
| `[<threaded>]`; `[<lock-free>]` | [Compiler directives](../../language/compiler-directives.md) |
| Terms: poisoned, `sendable`, gate, grant, governing mutex, `threaded`; `->` replacing probes | [Terms](../../language/terms.md) |
| The cost principle (section 2) | [Principles](../../language/principles.md), proposed separately |

**Raw inputs:**

- New:
  - `project/raw/parallel-algorithms.md` (4.1);
  - `project/raw/threaded-functions.md` (4.2);
  - `project/raw/declaration-type-inference.md` (4.12).
- Updated:
  - async (4.8, with its cross-thread preparation reconciled with
    `sendable`);
  - pointer and arena mechanics (4.7, 4.9, and its contract-owner thread
    section rewritten);
  - safety (4.5, 4.6);
  - purity and effects (4.3);
  - global and `once` lifetimes (4.13, and `[<lock-free>]`);
  - mutability-indexed type families (4.11);
  - immutability (its threading line points at the threading owner);
  - usage and provenance tracking (its raw-pointer thread line);
  - analysis-control registry (panic and claim categories);
  - library surface and namespaces (4.14, the lock contract's library
    home).
- Retired: `project/raw/maintainer-notes/thread-thoughts.md`. Its unique
  content is preserved in section 6. It is not in the raw index today, so
  retiring it needs no index edit.
- The [raw index](../raw/README.md) gains the three new files.

**Routing:**

- [index.md](../../index.md): add `language/threading.md` to the reading
  routes near pointers and execution context, and to the owner list.
- The legacy [concurrency page](../../concurrency.md): its thread and
  allocator sections are replaced by links to the new owner; its async
  sections stay legacy input for async work.
- Root legacy [compiler directives](../../compiler-directives.md) and
  [basics](../../basics.md): remove their `atomic` and `lock-free` thread
  claims, which the new owners supersede.

**Archive effects:** none until closure.

#### Proposed split

The promotion is too large for one reviewable change set. Proposed order:

1. **Partial wording,** only if F2 (a) is chosen. Mechanical prose: "exposed"
   for "granted", in partials, terms, and every owner that uses it.
   Delegable, because it is a mechanical edit.
2. **`->` control-information access.** No threading content.
   - Operator catalog and operators: `->`, and retire the legacy `->` result
     form.
   - Probe phrases become calls: `liveness probe`, `strong count probe`, and
     `is allocation root` become `->alive()`, `->strongCount()`, and
     `->isAllocationRoot()`, plus `->isNothing()`. This touches pointers,
     containment paths, contracts, lambdas (callback liveness), optional
     values, Nothing instances, and terms.
   - The `if compile` rule for known answers.
   - Raw pointer and arena mechanics: allocator queries as `->` candidates.
3. **Threading.**
   - The new owner.
   - Every threading row of the ownership map: `atomic` becomes `threaded`
     across pointers, contracts, qualifiers, declarations, lambdas, unions,
     construction, lifetimes, and terms.
   - Safety and directives, raw inputs, routing, legacy pages, and the
     maintainer notes' retirement.
4. **The cost principle** into principles, together with a disposition of the
   compiler-agreement raw principle, which F1 touches. This can go
   separately.

#### Teaching plan

- **`language/threading.md`:**
  - Why a reader is there: to share data between threads, or to understand
    an error at a thread boundary.
  - What they know: pointers, qualifiers, lifetimes.
  - What changes for them: values cross only when `sendable`; shared state is
    reached through `grant`; globals are poisoned by entry points.
  - What they might wrongly try: expecting `readonly` to make sharing safe;
    expecting `threaded` counts to protect the pointee; writing
    `entries := grant cache` and losing the lock.
  - Order: lead with `submit` and a `grant` example, then the three outcomes,
    then gates, then functions, then globals and startup, then the lock
    contract.
- **Pointers, "Thread transfer" and pointer-layer `atomic` sections:**
  - The reader is choosing a pointer for shared data.
  - What changes: `threaded`, `threaded()`, `threaded(MyMutex)`, and the
    conversions; control-block costs.
  - What they might wrongly try: a plain interior pointer through a gated
    member.
  - The model itself links to threading.
- **Qualifiers:**
  - The reader is meeting `gated` and `granted` in a type.
  - What changes: a grant never adds write access; the immutable rule.
  - What they might wrongly try: assuming a grant on immutable data needs
    only a read lock when copying a local `strong`.
- **Declarations:**
  - The reader is declaring a global.
  - What changes: `gated(...)` versus `threaded(...)`; `: & = grant`.
- **Lambdas:**
  - The reader is storing a shared callback.
  - What changes: per F4.
- **Safety:**
  - The reader is meeting `gated()` or `fuse`.
  - What changes: those forms are claims; the new panic categories.
- **Operator catalog:**
  - The reader is meeting `->`.
  - What changes: `.` reaches the value and `->` reaches control
    information.
  - What they might wrongly try: reading `->` as C's pointee access.

### Dry run 2: result PASS

Re-run on 2026-12-10, after the four issues from dry run 1 were resolved by the
maintainer. Dry run 1's structure, ownership map, raw dispositions, routing,
and teaching plan still hold, except as amended here. PASS means the aligned
findings have a coherent owner structure, reading path, deferred destinations,
and promotion set. It does not authorize promotion.

#### How each issue was resolved

| Issue | Resolution | Recorded in |
| --- | --- | --- |
| F1: compile errors beyond the specification | A compiler may reject any error it proves. Proving safety beyond the specification still needs a claim | 1.14 |
| F2: "grant" already used by partials | The partial prose becomes "exposure" and "exposed partial"; threading keeps "grant" | 1.15 |
| F3: declaration-level claims | The safety owner lists declaration forms that are claims, with their categories | 1.16 |
| F4: threaded-bound callables | Invoked plainly only if `concurrent`; otherwise `(grant callback)()` | 1.12 |

#### What the resolutions add to the change sets

**Change set 1, partial wording:**

- **Owners:**
  - [partials](../../language/partials.md), including its heading "Put grants
    at the top of a block" and that anchor;
  - [terms](../../language/terms.md): "Visibility grant" becomes "Partial
    exposure";
  - [intent acknowledgements](../../language/intent-acknowledgements.md):
    the category `grant-redirected-selection` becomes
    `exposure-redirected-selection`, with its link;
  - [contracts](../../language/contracts.md),
    [composition](../../language/composition.md),
    [namespaces and modules](../../language/namespaces-and-modules.md),
    [compile-time code](../../language/compile-time-code.md),
    [operators](../../language/operators.md),
    [identity types](../../language/identity-types.md),
    [mixfix operators](../../language/mixfix-operators.md),
    [operator phrases](../../language/operator-phrases.md),
    [execution context](../../language/execution-context.md),
    [integer literals](../../language/integer-literals.md), and
    [integers](../../language/integers.md).
- **Example variables named `grant`** in
  [`using`](../../language/using.md), [`except`](../../language/except.md),
  [declarations and bindings](../../language/declarations-and-bindings.md),
  [function invocation](../../language/function-invocation.md),
  [source structure](../../language/source-structure.md), and
  [core flow control](../../language/core-flow-control.md), along with names
  such as `acquireGrant`.
- **Outside `language/`:** [index.md](../../index.md); the raw inputs
  [type parameters and generics](../raw/type-parameters-and-generics.md),
  [analysis controls](../raw/analysis-controls.md), and the
  [feature catalog](../raw/feature-catalog.md).
- **Ordinary English uses stay,** such as "grants no lifetime proof" and
  "grant permission" for shadowing and labels. Every remaining "grant" is
  read in place, not replaced by search.
- **Delegation:** the change is mechanical, so it may be delegated. The
  delegating agent reads every changed line, because the partial sense and
  the English sense need judgment.

**Change set 3, threading, gains:**

- [Safety and analysis](../../language/safety-and-analysis.md):
  - the asymmetric rule from 1.14, in "Language contracts and compiler
    analysis" and "A compiler may prove more";
  - the declaration-claim forms from 1.16, in "Markers are narrow" and the
    categories table (`single-mutex`, `fused`, `thread-outlives`);
  - the new panic categories.
- The [compiler-agreement](../raw/compiler-agreement-principle.md) raw
  principle's wording is revised as 1.14 describes, in the same change set,
  so that the raw input never contradicts the owner. Change set 4 still
  decides whether it becomes a principle.
- [Lambdas](../../language/lambdas-and-callable-composition.md) and
  [declarations](../../language/declarations-and-bindings.md): threaded-bound
  slots, and the rule from 1.12.

#### Checks repeated against the resolutions

- **No resolution contradicts another finding.**
  - F1 changes only what may be rejected, so no claim category changes.
  - F2 changes no syntax.
  - F3 keeps every narrow-marker property except the literal word `safe`.
  - F4 reuses the receiver rule.
- **Cold-reader risk in threading teaching:** "grant" now has one meaning in
  current owners only once change set 1 lands. So change set 1 must land
  before change set 3.
- **The F3 precedent stays visible.** The safety owner states the
  declaration-claim rule next to the directive precedent, so a reader sees
  why `gated()` is a claim without the word `safe`.

#### Final proposed order

1. Partial wording (F2).
2. `->` control-information access.
3. Threading, including the F1, F3, and F4 owner text.
4. The cost principle, with the disposition of the compiler-agreement raw
   principle.

Each change set needs its own authorization. Validation after each follows
the review prompts:

- a cold-reader review of the changed owner sections;
- a sentence-level review on a different model;
- the maintainer's read-through.

### Promotion status

Change sets 1, 2, and 3 were applied on 2026-12-10 under the maintainer's
authorization for the material promotions.

Change set 4 was applied on 2026-12-11 after the maintainer agreed to promote
the section 2 principle:

- **[Principles](../../language/principles.md):** a new section, "A cost is
  declared where it is introduced", placed after "Costs follow chosen behavior
  and remain discoverable". The statement was reworded from "the code that
  introduces a cost declares it", because code does not declare anything; the
  programmer does. The meaning is unchanged.
- **[Vision](../../language/vision.md):** its summary bullet on costs gains
  "declared where they are introduced".
- **The compiler-agreement raw principle** stays raw input for its own review.
  Its wording was already revised in change set 3 to match 1.14.

**Validation.**

- **Link and anchor check:** passed across the live tree.
- **Cold-reader review:** GPT-6.2 Sol, high effort. Every finding was fixed or
  dispositioned. The four partials findings concern teaching underneath a word
  substitution and went to the teaching-debt log.
- **Sentence-level review:** Gemini 4 Neon, high effort. Every finding was fixed
  or dispositioned. One was rejected: renaming the heading "The 'fruit of the
  poison tree'", because the maintainer's exception in section 8 allows the
  name, and the section now leads with the plain rule.
- **Still to do:** the maintainer's read-through.

**Fixes beyond the aligned record.** Validation exposed these, and they were
fixed in owner text as direct consequences of aligned rules:

- the mutex contract's calls use the same names as the `->` calls:
  `readLock()`, `writeLock()`, `tryReadLock()`, `tryWriteLock()`;
- qualifier order is `writable granted &` for parameters, matching receivers;
- `->` lock calls are offered on `strong threaded` pointers, not `weak
  threaded`, which must acquire first (1.2);
- a `unique shareable` transfer to `threaded(MyMutex)` without a reserved mutex
  is an error, so that block allocation stays explicit;
- grants and lock calls through a `dynamic` pointer under a gated member use
  that member's mutex;
- `grant` on a place whose gate is not in effect is allowed and takes the
  lock;
- a failed weak acquisition makes `(grant weakCallback)()` do nothing, as any
  weak call does.

**Open design gap found by validation.** In shared immutable data, copying a
fused local `strong` member under a write grant (1.8) is unsound as aligned:
the copy can outlive the grant and then decrement the non-atomic count without
the lock, and it contradicts the `fuse` rule against copying a fused pointer
out of its structure.

Proposed fix: a `strong` copy taken through a grant cannot outlive that grant,
just as a reference formed through a grant cannot. The alternative is to
forbid the copy outright.

**Resolved by the maintainer, 2026-12-11.** The proposed fix is aligned and
promoted: a local `strong` copy taken through a grant cannot outlive the grant.
It is the one exception to the rule against copying a fused `strong` pointer
out of its structure.

**Maintainer review, 2026-12-11.** The read-through found phrasing in which
non-people act ("says so", "asks", "decides", "pays", "sits", "brings"), and
four design points. All are fixed in owner text:

- `fuse never` may also be written on a member, where `fuse` is allowed;
- a `deep` copy of a fused `strong` family is rejected, because the compiler
  cannot verify that a type's `deep` operation rebuilds every node;
- the compiler rejects a visible second lock of the same place whatever the
  mutex type. At run time the outcome depends on the mutex type: a recursive
  mutex allows the second lock, a mutex that records its owner panics, and
  others may deadlock. Owner recording is a recommendation in the lock
  contract, not a requirement, because Zax cannot enforce it in a library
  type;
- why `grant` twice is an error while `->grant(lock)` twice is not: `grant`
  takes the lock and the grant in one step;
- a member function without `granted` cannot be called on a granted shared
  value whose type has separately gated parts, because its body cannot tell
  whether those gates are in effect.

**Resolved by the maintainer, 2026-12-11, and promoted:**

- a member function without `granted` is not a viable candidate on a granted
  shared value whose type has separately gated parts;
- two member functions may not differ only by `granted`.

**Review process change, authorized 2026-12-11.** `project/review-prompt.md`
gains a pre-check for phrasing in which non-people act, and a step in both
review prompts, each with its reasoning.
