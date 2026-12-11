# Zax threading

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers sharing data between threads, or reading an error at a thread boundary |
| Applies To | What may cross to another thread, how shared state is locked, where threads start, and which globals they may touch; not a formal grammar, runtime library, scheduler, or ABI |
| Implementation State | Not established by this repository |
| Owns | What threading promises; `sendable` and isolation, including `fuse`; gates, `grant`, and what a grant covers; gates on members and globals; immutable data shared without a lock; `concurrent` and `granted` functions; `threaded` entry points, poisoning, and binary exports; `once` values and startup; the lock contract |
| Does Not Own | `threaded` pointer families, control blocks, and pointer `->` calls ([pointers, allocation, and arenas](pointers-and-arenas.md)); qualifier axes ([qualifiers](qualifiers.md)); claim and panic rules in general ([safety and analysis](safety-and-analysis.md)); the per-thread execution context ([execution context](execution-context.md)); asynchronous execution |
| Source / Provenance | Maintainer threading direction, reconciled with current pointer, lifetime, qualifier, and execution-context design |
| Supersedes | The thread material of the legacy [concurrency page](../concurrency.md) |

## Start with two examples

Handing a job to another thread:

```zax
MyJob :: type {
  name : String
  pixels : MyPixel[0..]
}

// a worker library: its body queues job to run on another thread
submit final : ()(job : MyJob sendable) = { ... }

job : MyJob = makeJob()
submit(job as last)          // fine: everything in job belongs to job
```

`as last` hands `job` over: after the call, this thread can no longer use it,
and only the worker can. `sendable` on the parameter is what makes the compiler
check that `job` is safe to use on another thread.

Sharing a cache between threads:

```zax
cache : MyCache * strong threaded(MyMutex) = @   // several threads may hold copies of this pointer

entries : & = grant cache    // lock cache's mutex; entries gives access to the MyCache until it ends
entries.add(myEntry)
```

Each thread holds its own copy of the `cache` pointer, and copying the pointer
needs no lock. Reading or writing the `MyCache` it points to does: a thread
first locks the cache's mutex with `grant`. The exceptions, data that can never
change and functions built to be called concurrently, come later on this page.
The rest of this page explains both examples, and how the compiler checks them.

## What threading promises

Four properties must hold when threads share data, and each fails in its own
way:

1. **Liveness.** The instance a thread touches is still alive and still holds
   the expected type. It fails when the instance has ended, or its storage now
   holds something else.
2. **Synchronized access.** While one thread writes some state, no other thread
   reads or writes it; the others wait. It fails when two threads touch the
   state at once and one of them writes.
3. **Generational correctness.** A handle or index still names the entity its
   holder thinks it names. It fails when an entity table reuses an entity; for
   example, a square is handed to code expecting a circle.
4. **Mutational correctness.** A decision is made on state that is still
   current. It fails when code reads an angle under a lock, computes a new angle
   outside it, and writes it back under a second lock: every step was
   synchronized, but another thread may have changed the angle in between.

In safe code, Zax checks the first two, with a few facts the programmer vouches
for through [claims](safety-and-analysis.md#declaration-forms-that-are-claims),
such as a promise to always lock a place with the same mutex. It does not check
the last two: no lock can, because they depend on what the program means.
Instead, every place a lock is taken is visible in source, and `fuse never`
marks values that name shared rows, as
[costs and limits](#costs-and-limits) describes.

Every value's threading behavior comes from a declaration that the programmer
writes. A function that moves a value to another thread declares its parameter
`sendable`. A place that threads share is declared with how it is locked. A
value that is neither passed to a `sendable` parameter nor reached through a
lock stays on one thread.

## Sending a value: `sendable`

A function that hands a value to another thread declares the parameter
`sendable`. The compiler then checks, at each call, that the value is safe to
use on the other side:

```zax
submit final : ()(job : MyJob sendable) = { ... }
```

Inside `submit`, `job` has its ordinary type: the parts that belong to `job`
are used like local values, and any gated part still needs a grant. `sendable`
only restricts what a caller may pass. A generic
`submit$(JobType : type)(job : JobType sendable)` is checked separately for
each concrete type it is used with.

### Three outcomes at a thread boundary

The compiler sorts everything the value can reach into three groups:

| Group | What belongs to it | What the receiving thread may do |
| --- | --- | --- |
| Accessible | State the value fully contains: plain data, direct members, `unique`-owned values, owning raw pointees that nothing outside the value borrows, and pointers that stay inside the value's own structure ([isolation](#isolation)) | Use it like a local value |
| Gated | State that several threads may hold, whose lifetime and bookkeeping are already safe across threads: `threaded` pointees, gated globals, and members with their own gates ([gates](#where-gates-come-from)) | Use it only through a lock, or in another thread-safe way |
| Rejected | State whose lifetime or bookkeeping is not safe across threads: references and borrowing pointers that point outside the value, local `strong` and `weak` pointers (except a whole family that moves together, below), and values or destructors that must stay on one thread | Nothing: passing the value is a compile error |

A value is `sendable` when nothing it reaches is rejected:

```zax
MyBadJob :: type {
  settings : MySettings * strong     // a local count, shared with this thread
  input : MyBuffer readonly &        // borrows a buffer this thread owns
}

submitBad final : ()(job : MyBadJob sendable) = { ... }

launch final : ()() = {
  buffer : MyBuffer = load()
  job : MyBadJob = makeBadJob(buffer)
  submitBad(job as last)             // error: settings and input cannot cross
}
```

Locking cannot rescue either member. A lock delays reads and writes, but the
worker would still update `settings`' count when its copy of the pointer ends,
racing with this thread's copies. And `buffer` ends when `launch` returns, so
no later lock could make `input` valid. To share `settings`, make it a
`threaded` pointer; to share the buffer's contents, send a copy or move the
buffer itself.

### Isolation

A value is **isolated** when everything it reaches belongs to it: no other
path, on this thread or another, can reach the same state. The compiler works
this out from the type's structure, separately for each concrete type, so a
generic type needs no annotation:

- what a `unique` pointer owns belongs to the value, because `unique` allows
  no raw borrowers, and handing a value over with `as last` requires that no
  reference into it is still in use;
- what an owning raw pointer (`* move`, `* last`) owns belongs to the value
  only when no raw pointer outside the value borrows into it, because owning
  raw pointers allow raw borrowers;
- a borrowing pointer belongs to the value only when it points at something
  the value itself owns.

The compiler cannot always see the last two. A linked list's `tail` pointer
points at a node the list owns, but nothing in the pointer's type records
that. The type's author states it by writing `fuse` on the member:

```zax
MyNode$(UseType : type) :: type {
  prev fuse inherit : MyNode$(UseType) loan *    // borrows the previous node
  next fuse inherit : MyNode$(UseType) * last    // owns the next node
  data : UseType
}

MyList$(UseType : type) :: type {
  head fuse : MyNode$(UseType) * last            // owns the first node
  tail fuse : MyNode$(UseType) loan *            // borrows the last node
}

listOfNumbers : MyList$(Integer)              // isolated
listOfShared : MyList$(MyThing * strong)      // not sendable: each node reaches a local count
```

- Writing `fuse` on a pointer member states two things: the pointer points
  only at something the containing structure owns, and no pointer outside that
  structure borrows what it owns. So `head` and `tail` point only at the
  list's own nodes, and nothing outside the list points into them.
- Writing `fuse inherit` on a member of an element type states the same thing,
  relative to whichever structure contains the element. The author of `MyNode`
  cannot know which structure will contain its nodes. Their `prev` and `next`
  pointers are covered when a `fuse` member, here `head`, owns the node,
  directly or through other fused members. A `MyNode` that no fused member owns
  is not isolated.
- `fuse` is a [claim](safety-and-analysis.md#declaration-forms-that-are-claims).
  Where the compiler's pointer tracking proves it, the compiler checks it, and
  a proved escape is an error. Where tracking cannot prove it, the programmer
  vouches for it.

A plain value can still refer to shared state. An entity ID is an integer, but
it names a row in a table that other threads use. The type's author marks such
a type as never isolated with `fuse never`, and can mark a single member the
same way where `fuse` is allowed:

```zax
MyEntityId :: type fuse never {
  value : Integer
}

MyBullet :: type {
  position : MyVector
  ownerRow fuse never : Integer        // a row in the shared entity table
}
```

A `MyEntityId`, and a `MyBullet` with its marked member, is not isolated, so
neither is any value that contains one, and none of them is `sendable` by
itself. An ID can still reach another thread as part of gated state, read
under a grant. The integer itself causes no data race; the danger `fuse never`
records is that the row may have been reused by the time the other thread
looks, which no lock can check. `fuse never` does not change what `deep` does
for the type, because the type's own `deep` operation defines what an
independent copy means.

### Local `strong` pointers inside one structure

A local `strong` count can cross only when every pointer sharing that count is
fused inside one structure, and that whole structure moves:

```zax
MyGraph :: type {
  nodes fuse : MyNode * strong[0..]   // every strong pointer to these nodes lives in this MyGraph
}

submitGraph final : ()(graph : MyGraph sendable) = { ... }

first : MyGraph = buildGraph()
submitGraph(first as last)            // fine: the whole family of pointers moves together

second : MyGraph = buildGraph()
submitGraph(second as copy)           // error: the copy would share nodes with second
```

A copy of `second` would hold new `strong` pointers to the same nodes, so the
two graphs, on two threads, would update the same non-atomic counts.
`second as deep` is rejected too. A type's own `deep` operation might rebuild
every node, but the compiler cannot verify that, so it treats a `deep` copy of
a fused `strong` family like any other copy.

Copying one of a graph's fused `strong` pointers into a variable outside the
graph is also an error, because that copy would share the count from outside
the structure. The one exception is a copy taken through a grant, which cannot
outlive the grant; see
[immutable data shared without a grant](#immutable-data-shared-without-a-grant).

## Sharing a value: gates and grants

A value that several threads hold at once is **gated**: no thread may read or
write the value until that thread takes the lock that protects it, apart from
the exceptions for immutable data and `concurrent` functions described below.
Taking that lock and getting access is a **grant**.

The lock is a mutex. Every grant of a given place must use the same mutex, its
**governing mutex**. Most declarations name or store that mutex, and the
compiler checks each grant against it. A few leave the mutex to the caller, who
then promises to always use the same one, as
[where gates come from](#where-gates-come-from) describes. Mutex types come
from libraries; Zax only requires the [lock contract](#the-lock-contract).

### Taking a grant with `grant`

`grant` locks the governing mutex of a place and gives access to it. The access
written on the declaration that receives the grant determines whether the lock
is for reading or writing. These are three separate alternatives; each one
ends before the next begins:

```zax
cache : MyCache * strong threaded(MyRwMutex) = @

{
  entries : & = grant cache            // write lock, held until entries ends
  entries.add(myEntry)
}
{
  view : readonly & = grant cache      // read lock, held until view ends
  show(view.count)
}
{
  snapshot : readonly = grant cache    // a copy: locked while copying, released at once
  show(snapshot.count)                 // no lock held here
}
```

- With no access written, `grant` takes a write lock, which is correct
  wherever a read lock would be, though it may make other threads wait longer.
- `&` is what keeps the access. Without it, as for `snapshot`, the declaration
  copies the value, and the lock is released as soon as the copy is made.
- The granted path refers to the gated value, here the `MyCache` the pointer
  points to, with its gate removed, so the declaration need not write the
  type. Which qualifiers may be written without a
  type is still being settled; `: & =` and `: readonly & =` are the forms to
  use.
- Writing `grant cache` a second time while an earlier grant of `cache` is
  still in use locks the same mutex twice on one thread. The compiler rejects
  that wherever it can see it, whatever the mutex type. Where it cannot see
  it, what happens depends on the mutex: a recursive mutex allows the second
  lock, a mutex that records its owning thread panics, as the
  [lock contract](#the-lock-contract) recommends, and a mutex that records
  neither may deadlock.
- `grant` on a path that is already granted is an error, because it would
  suggest taking a second lock.

`grant` can only be written where the declaration attaches a governing mutex.
When it attaches none, the caller locks a mutex of its own and grants with that
lock:

```zax
loose : MyCache * strong threaded() = @     // no mutex is attached; callers use their own

lock := appMutex.writeLock()                // the caller locks
entries : & = loose->grant(lock)            // grant with that lock; entries cannot outlive lock
grant loose                                 // error: threaded() attaches no mutex to take
```

The difference between the two forms is when the lock is taken. `grant place`
takes the lock and the grant in one step, so writing it twice takes the lock
twice. `place->grant(lock)` only checks a lock the caller already took, so a
caller can take one lock and then grant several places under it, or the same
place more than once, without locking again.

### Rules every grant follows

- **A grant cannot outlive its lock.** The compiler treats a grant as
  borrowing from the lock. A grant that would survive the lock being released,
  or any reference formed through a grant that would, is an ordinary lifetime
  error.
- **The lock determines read or write,** and a grant never gives more access
  than the declared types allow. A write lock on a pointer whose pointee is
  declared `readonly` still gives a `readonly` path.
- **A grant never makes something writable.** `readonly` and `immutable` mean
  what they always mean. Zax already allows several writable paths to one
  value, so each thread that writes holds a writable path, and the lock keeps
  those threads from colliding.
- **A write includes changes to bookkeeping.** Copying or ending a local
  `strong` member changes a count stored with the value. For locking, that is
  a write, even when the value itself is `immutable`.
- **A local `strong` copy taken through a grant cannot outlive the grant.**
  Copying a local `strong` member out of gated state increments its count
  under the lock; the copy must also end while the lock is held, so that its
  decrement happens under the lock too. Keeping such a copy past the grant is
  the same lifetime error as keeping a reference past it.
- **Granting again under a held lock is ordinary aliasing.** A thread that
  holds a lock may grant the same place twice with `->grant(lock)`. The two
  paths are on one thread, which Zax already allows.

### What a grant covers

A grant covers the state that belongs to the granted value: direct members,
`unique`-owned values, owning raw pointees that nothing outside the value
borrows, and fused pointers. It does not cover state that something else
governs:

```zax
MyDocument :: type {
  title : String                         // covered: direct member
  body : MyBody * unique                 // covered: owned by the document
  pages fuse : MyPage * strong[0..]      // covered: fused family
  fonts : MyFonts * strong threaded(MyMutex)  // the pointer is covered; MyFonts has its own mutex
  notes : MyNotes gated(MyMutex)         // not covered: its own gate
}

document : & = grant sharedDocument
document.title = "Draft"                 // fine
document.fonts = otherFonts              // fine: replacing the pointer member is covered
document.fonts.size = 12                 // error: MyFonts is governed by its own mutex
notes : & = grant document.notes         // the member's own gate needs its own grant
```

A grant removes only the gate it opens. Members with their own gates stay
gated, and pointees with their own mutex stay gated.

### Passing granted values to functions

Most functions are written without threads in mind. A granted path can be passed to an
ordinary parameter when the parameter's type has no part the grant leaves
gated. The compiler checks the type, not the function body:

```zax
rotate final : ()(shape : MyShape writable &) = { ... }

shape : & = grant sharedShape
rotate(shape)            // fine: MyShape has no separately gated part
```

When the type has a part the grant does not cover, such as a member with its
own gate, an ordinary function could touch that part without a lock. So the
conversion is an error, even if this particular function never touches the
part. A function that expects such a value declares the parameter `granted`
and grants the gated parts itself:

```zax
MyLayer :: type {
  name : String
  contained : MyContents gated(MyMutex)    // its own mutex
}

rebuild final : ()(layer : MyLayer writable granted &) = {
  contained : & = grant layer.contained    // the part with its own gate
  contained.refresh()
}

rename final : ()(layer : MyLayer writable &) = { ... }

layer : & = grant sharedLayer
rebuild(layer)               // fine: rebuild handles the gated part
rename(layer)                // error: layer.contained is still gated, and rename is not declared granted

rebuild(grant sharedLayer)   // the caller locks sharedLayer for the call
rebuild(localLayer)          // fine: a value only this thread can reach may go where a granted one is expected
rebuild(sharedLayer)         // error: sharedLayer is gated; grant it, or pass a granted path
```

When `rebuild` receives `localLayer`, the gate on `contained` is not in effect,
because only this thread can reach the value. `grant layer.contained` still
locks the member's mutex; it is never required in that case, but it is always
allowed, so one function body serves both kinds of caller.

### Several grants in one call

When one call grants several places, the caller acquires all the locks before
the function starts, and releases them when the call completes. Each
parameter's declared access determines whether its lock is a read or a write
lock:

```zax
merge final : ()(into : MyTable writable granted &, from : MyTable readonly granted &) = { ... }

merge(grant left, grant right)   // write lock for left, read lock for right
merge(grant left, grant left)    // one mutex: locked once, for writing
```

- **One mutex, several places.** If one mutex governs more than one of the
  places, the call locks that mutex once: for writing if any of its
  parameters needs write access, and for reading otherwise. The compiler finds
  shared mutexes while compiling when it can; otherwise the call compares the
  mutexes' addresses at run time.
- **Different mutexes.** They are locked in order of their addresses. If one
  thread calls `merge(grant a, grant b)` while another calls
  `merge(grant b, grant a)`, both lock in the same order, so the two calls
  cannot deadlock each other.
- **A lock the caller already holds.** Pass that place as
  `place->grant(lock)` instead of `grant place`, as in
  `merge(left->grant(lock), grant right)`. Locking the same mutex twice on
  one thread is a compile error where the compiler can see it; otherwise the
  outcome depends on the mutex type, as
  [the lock contract](#the-lock-contract) describes.

### Narrow grants

To give code access to one member under the outer lock, grant the whole value
and pass the member on:

```zax
scene : & = grant sharedScene
repaint(scene.background)        // repaint cannot reach the rest of the scene
```

To let another thread work on just one member, send it an interior pointer to
that member, formed with `inner`. The receiving thread grants through that
pointer: it locks the same mutex that governs the member, but its access covers
only the member. When a member on the way has its own gate, that member's mutex
is the one used; see
[interior pointers through gated members](pointers-and-arenas.md#interior-pointers-through-gated-members).

## Where gates come from

A place is gated because of how it is declared. Three kinds of declaration
gate a place: a `threaded` pointer, a gated member or global, and a stack value
shared with another thread.

### `threaded` pointers

A pointer family that several threads may hold is declared `threaded`. Its
counts are atomic, and its pointee is gated:

```zax
cache : MyCache * strong threaded(MyMutex) = @   // the control block holds a MyMutex
other := cache                                   // copying the pointer needs no lock
entries : & = grant cache                        // reaching the MyCache does
```

`threaded(MyMutex)` stores the mutex with the pointer's control block,
`threaded()` leaves the mutex to the caller, and plain `threaded` accepts
either. These forms, their conversions, and their costs belong to
[pointers, allocation, and arenas](pointers-and-arenas.md#threaded-shared-ownership).

### Gated members and globals

A member or a global is gated by writing `gated(...)` after its type. What the
programmer writes in the parentheses determines what governs the place:

| Form | Governing mutex | Checked |
| --- | --- | --- |
| `gated(MyMutexType)` | A mutex of that type, stored beside the place | Yes |
| `gated(myMutex)` | A global mutex | Yes |
| `gated(otherPlace)` | Whatever governs another gated global | Yes |
| `gated(_.memberName)` | A member of the same value: a mutex, or another gated member | Yes |
| `gated()` | None attached: each grant must use the caller's own lock | No: a claim |

```zax
MyScene :: type {
  sceneLock : MyMutex
  meshes : MyMesh[0..] gated(_.sceneLock)       // governed by the scene's own mutex
  materials : MyMaterial[0..] gated(_.meshes)   // governed by the same mutex
  scratch : MyScratch gated()                   // no mutex attached: callers use their own
}
```

"Checked" matters when code grants with a lock it already holds:
`place->grant(lock)` compares the mutex the lock came from with the place's
governing mutex and panics on a mismatch. `grant place` cannot mismatch,
because it locks the governing mutex itself. With `gated()`, no governing
mutex is declared, so the declaration is a
[claim](safety-and-analysis.md#declaration-forms-that-are-claims) that every
`->grant(lock)` of the place uses the same mutex. Debug tooling may check the
claim; ordinary builds do not.

- **One mutex may govern many places.** Each place has exactly one governing
  mutex, and an alias of a gated place stays gated by the same mutex.
- **The holder chooses.** Code holding a value can gate its own place without
  the type author's help: `appTable : MyTable gated(appMutex)` works for any
  `MyTable`. A type gates its own members only when they need separate locks.
- **Gated references cannot be passed on ungranted.** A reference to a gated
  member or global does not carry its governing mutex, so code receiving it
  could not grant it. Pass the container, a pointer, or a granted path.
- **A shared pointer member has no gate of its own.** A pointer member's
  value, meaning which allocation it points at, is protected by its
  container's grant, while the pointee is governed by its own mutex. If the
  pointer value itself needs a lock separate from its container's, wrap the
  pointer in a small type and gate that type's member.

**When a member gate is active.** A member gate only matters when the
container can be reached from several threads:

```zax
owned : MyScene * unique = @
owned.meshes.append(myMesh)       // fine: only this thread can reach owned

local : MyScene * strong = @
local.meshes.append(myMesh)       // fine: a local family never leaves this thread

shared : MyScene * strong threaded(MyMutex) = @
shared.meshes.append(myMesh)      // error: shared's MyScene is gated, and so is meshes

scene : & = grant shared          // the control block's mutex: covers the MyScene
meshes : & = grant scene.meshes   // sceneLock: meshes has its own gate
meshes.append(myMesh)             // fine
```

### Globals

A global without a gate belongs to one thread. Whether code may touch it
depends on where threads start, as [entry points](#where-threads-start)
explains. A global that threads share declares how it is locked:

```zax
frameStats : MyStats gated(statsMutex)          // every access needs a grant if any thread entry point can reach it
assetCache : MyAssetCache threaded(assetMutex)  // always needs a grant, on every thread
```

- `gated(...)` on a global takes effect when the compiler finds, while
  compiling the whole program, that a thread entry point can reach the global.
  Then every access to it, on every thread, needs a grant. In a program where
  no entry point reaches it, code uses the global without a lock. Writing
  `grant` on it anyway is always allowed and takes the lock.
- `threaded(...)` on a global takes the same forms as `gated(...)` and is
  always in effect. `threaded()` means always locked, with the caller bringing
  the mutex under a claim.

### Stack values

A local value that another thread uses is declared `gated(...)` like a global.
The gate handles concurrent access. That the local outlives every use the other
thread makes of it is the programmer's responsibility, written as a
`safe<thread-outlives>{ ... }` claim around the code that gives the other
thread access. How a thread is started is not yet designed, so this page
shows no example of the handoff.

## Immutable data shared without a grant

Data that can never change again is read by every thread without a lock. The
compiler knows nothing can change it when the data became immutable while
exactly one owner held it:

```zax
submitConfig final : ()(config : MyConfig immutable * strong threaded() sendable) = { ... }

draft : MyConfig mutable * unique shareable = @
draft.load(path)
config : MyConfig immutable * strong threaded() = draft as last   // the only owner makes it immutable
submitConfig(config)                                              // fine: no thread can change it
```

`draft as last` requires that `draft` is the only owner and that no reference
into its value is still in use, so when `draft` became `config`, no writable
path to the value survived. Every later copy of `config` points at `immutable`
data, and turning `immutable` back into `mutable writable` already needs
`unsafe`. An
`immutable` reference to a value that is mutable elsewhere is different: it
only promises that nothing changes the value while the reference is held, so
it is not `sendable`.

Reading through immutable data needs no lock, even through its own local
`strong` members. Copying one of those members requires a write to bookkeeping,
so copying needs a write grant:

```zax
MyTheme :: type {
  palettes fuse : MyPalette * strong[0..]
  current fuse : MyPalette * strong
}

themeDraft : MyTheme mutable * unique shareable threaded(MyRwMutex) = @
themeDraft.load(path)
theme : MyTheme immutable * strong threaded(MyRwMutex) = themeDraft as last

colors := theme.current.colors        // no lock: reading through changes no count
{
  view : readonly & = grant theme
  mine := view.current                // error: copying a local strong pointer needs exclusive access
}
{
  exclusive : & = grant theme         // readonly, because theme is immutable, but exclusive
  mine := exclusive.current           // fine: mine ends before exclusive does
  usePalette(mine)
}

kept : MyPalette * strong = makePalette()
{
  exclusive : & = grant theme
  kept = exclusive.current            // error: kept would outlive the grant it was copied through
}
```

The copy and its end both change the count, so both must happen while the
lock is held. That is why a local `strong` copy taken through a grant cannot
outlive the grant, as the [rules every grant follows](#rules-every-grant-follows)
state.

## Functions and threads

### Functions callable without a grant: `concurrent`

Some types protect themselves: a concurrent queue or an atomic counter can be
used by many threads at once without an outside lock. A member function that is
safe to call that way is declared `concurrent`:

```zax
// MyAtomicInteger stands for a library atomic type whose increment and store are concurrent
MyCounter :: type {
  hits : MyAtomicInteger
  label : String

  record final : ()() concurrent = {
    _.hits.increment()            // allowed because increment is itself concurrent
  }

  rename final : ()(newLabel : String) concurrent = {
    _.label = newLabel            // error: label is ordinary state, and nothing locks it
  }

  reset final : ()() writable = {
    _.hits.store(0)
  }
}

counter : MyCounter * strong threaded() = @
counter.record()                  // fine: no grant needed
counter.reset()                   // error: reset is not concurrent, so it needs a grant
```

- `concurrent` is a promise in the function's declaration. The compiler checks
  the body: it may read `immutable` members, call other `concurrent` functions
  on members, and grant members that have their own gates, but it may not
  touch other members of `_`. Its own local variables and computation are
  ordinary.
- A `concurrent` function may also be called on a value only one thread can
  reach, as a `readonly` function may be called through a writable path.
- Finding a fixed (`final`) function needs no lock. Reading a varying callable
  member reads data, so it needs a grant.

### Functions that need a grant: `granted` receivers

A member function is called on a granted value the same way a granted value
is passed to a parameter. When the type has no separately gated part, an
ordinary member function works on a granted value. When it has one, the
function declares its receiver `_`, the value it is called on, `granted`, and
grants the gated part itself, as a `granted` parameter does:

```zax
MyStats :: type {
  name : String
  history : MyHistory gated(MyMutex)        // its own mutex

  rename final : ()(newName : String) writable granted = {
    _.name = newName
    past : & = grant _.history              // the gated part needs its own grant
    past.record(newName)
    _.touch()                               // _ is already granted, so no lock is taken
  }

  touch final : ()() writable granted = { ... }
}

stats : MyStats * strong threaded(MyMutex) = @
(grant stats).rename("totals")    // the caller takes stats' write lock for the call
stats.rename("totals")            // error: stats is gated; grant it first

owned : MyStats * unique = @
owned.rename("totals")            // no lock: only this thread can reach owned
```

Called on a value only one thread can reach, a `granted` function needs
nothing first. Calling a `granted` function never takes a lock by itself.

Leaving `granted` off such a function changes where it can be called. Code
inside a member function has no way to find out whether the value it was
called on is shared, and so whether `history`'s gate is in effect. Only a
function declared `granted` is written to handle that gate. So on a type with
separately gated parts, a member function without `granted` can be called on
values only one thread can reach, but calling it on a granted shared value is
a compile error, as passing that value to an ordinary parameter is.

For overload selection, this means a member function without `granted` is not
a candidate for a call on such a granted value, so the compiler looks for a
`granted` function instead of choosing one it would then reject. Two member
functions may not differ only by `granted`:

```zax
MyStats :: type {
  history : MyHistory gated(MyMutex)

  reset final : ()() writable = { ... }
  reset final : ()() writable granted = { ... }   // error: differs from reset above only by granted
}
```

On a value only one thread can reach, both would be candidates and neither
would be better, so every such call would be ambiguous.

Every lock in a program is visible in source: either `grant` locks the mutex,
or code calls a lock function such as `writeLock()` and passes the lock to
`->grant(lock)`. Inside the function, `_` is already granted, so further
`granted` calls on it take no lock. Reaching the same value again through a
different gated path inside the call would lock its mutex a second time. The
compiler rejects that where it can see it; otherwise the outcome depends on the
mutex type, as [the lock contract](#the-lock-contract) describes.

Taking the lock separately for each call can produce stale decisions, the
fourth failure at the top of this page. A value read in one call and written
back in a later call may be out of date:

```zax
angle := (grant shape).angle()
(grant shape).setAngle(angle + offset)   // another thread may have changed the angle in between
```

When several calls must see the same state, take one grant for all of them:

```zax
current : & = grant shape                 // one lock for both calls
current.setAngle(current.angle() + offset)
```

### Shared callbacks

A callable bound to a `threaded` receiver follows the same rules, because the
receiver, such as a lambda's captures, is gated:

```zax
counter := [[ total ]] ()() bound strong threaded(MyMutex) {
  total += 1
}
(grant counter)()        // takes the receiver's lock for the call
counter()                // error: the callable is not concurrent; grant it first

ticker := [[ hits ]] ()() bound strong threaded() concurrent {
  hits.increment()
}
ticker()                 // fine: a concurrent callable needs no grant
```

`threaded()` and `concurrent` answer different questions. `threaded` lets
several threads hold `ticker`, by making its receiver's count atomic; the empty
parentheses mean that no mutex is attached. `concurrent` means that calling it
needs no lock. A callable that is only ever called concurrently never needs a mutex, so
`threaded()` is the natural form for it, as for `counter` in
[functions callable without a grant](#functions-callable-without-a-grant-concurrent).

## Where threads start

### Entry points

A thread starts only at a function declared `threaded`:

```zax
loaderMain final : ()() threaded = { ... }
```

Calling `loaderMain` like any other function does not start a thread; a
separate start operation, not yet designed, runs it on a new thread. `threaded`
is part of the function's type, so a callable stored for that start operation
must have a `threaded` callable type. An entry point returns no values; a
thread that must report back does so through shared state or asynchronous
code.

The word `threaded` appears in three places, with related but different
meanings:

| Where | Example | Meaning |
| --- | --- | --- |
| A function's type | `loaderMain final : ()() threaded` | A thread may start here |
| A pointer or global | `cache : MyCache * strong threaded(MyMutex)` | Several threads may hold it, so it is gated |
| An exported function's directive | `lookup final [<threaded>] : ...` | Any thread may call it |

### The "fruit of the poison tree"

If the compiler finds that a thread entry point can reach a global, through
any chain of calls, that global needs a gate, and every access to it needs a
grant, on every thread. Such a global is called **poisoned**. The name comes
from the "fruit of the poison tree": the global is affected because of where it
is reached from, not because of anything in its own declaration.

```zax
frameCount : Integer = 0                       // no gate: belongs to one thread
assetCache : MyAssetCache gated(assetMutex)    // locked once poisoned

loadLevel final : ()() = {
  frameCount += 1                               // touches frameCount
  cache : & = grant assetCache
}

loaderMain final : ()() threaded = {
  loadLevel()   // error: loadLevel touches frameCount, which has no gate; reached from loaderMain
}
```

- **A poisoned global without a gate** is an error. The diagnostic shows the
  chain of calls from the entry point to the global.
- **A poisoned `gated(...)` global** must be granted everywhere, including in
  code no thread reaches.
- **A `threaded(...)` global** is always gated, poisoned or not.
- **Callables passed to an entry point** are followed too. If `loaderMain`
  receives a callback and calls it, the compiler treats the function the
  callback holds as reachable from `loaderMain`. Callables that never reach an
  entry point are not affected. Calls whose target the compiler cannot
  determine are not yet covered by these rules; see
  [boundaries and maturity](#boundaries-and-maturity).
- **Asynchronous code is not threaded by itself.** Work run on one thread's
  event loop poisons nothing; it poisons only where it crosses into a
  `threaded` entry point.

Source modules are compiled together, so the compiler sees every entry point.
A library that touches ungated globals from code a thread can reach does not
compile when a program reaches that code from a thread; the diagnostic names
the global that needs a gate.

### Libraries exported as binaries

The compiler cannot see who calls a function exported from a binary, so
exports declare it:

```zax
lookup final [<threaded>] : (result : MyEntry)(key : String) = { ... }   // callable from any thread
render final : ()() = { ... }                                            // one thread only
```

- An export marked `[<threaded>]` may be called from any thread. It counts as
  an entry point for the library's own checks, and, unlike a `threaded`
  function, it may return values.
- An unmarked export may be called from only one thread. An importer whose
  own entry point can reach it gets the compile error.
- A global that the library's own entry points poison is exported as always
  locked. A global they do not poison can only be reached from single-thread
  code; importer code that a thread reaches cannot touch it directly.
- Whether an exported global is locked depends on the library's own code, so a
  library change that newly poisons one changes its binary interface.

### `once` values and startup

A `once` value is built when it is first used. If a thread entry point can
reach it, two threads could use it first at the same moment, so the compiler
guards its construction. A `once` value no entry point can reach is built
without a guard. `[<lock-free>]` on a reachable `once` value promises that its
first use, and so its construction, still happens on one thread, for example
during startup. The compiler then removes the guard:

```zax
appConfig final : (result : MyConfig readonly &)() = {
  config once [<lock-free>] : MyConfig    // promise: first used during startup, on one thread
  return config
}
```

It is an
[unchecked promise](compiler-directives.md#what-a-directive-may-promise):
if two threads do construct it at once, the behavior is undefined.

No thread may start before global construction completes. A thread start the
compiler can reach from a global initializer, or from a startup `once`
constructor, is a compile error. A thread start the compiler cannot see causes a
panic at run time.

## Owners whose type is hidden

A contract owner, an interior `dynamic` owner, or an `OpaqueOwner` hides the
type that `sendable` needs to check. So the erased owner's type carries the
answer: writing `sendable` on it makes the compiler check the original type
when the owner is formed, while that type is still known:

```zax
submitShape final : ()(shape : Drawable loan sendable * dynamic unique) = { ... }

shapeOwner : Drawable loan sendable * dynamic unique =
  myCircleOwner.drawing as dynamic as last     // checked here: the whole Circle is sendable
submitShape(shapeOwner as move)                 // fine: checked when shapeOwner was formed

other : Drawable loan * dynamic unique = myWidgetOwner.drawing as dynamic as last
submitShape(other as move)                      // error: other was formed without the check
```

- For a `dynamic` owner that points inside an allocation, the check covers the
  whole allocation's type, which the compiler can see when the owner is formed,
  not just the member the pointer names.
- The same check covers the hidden destructor, which may run on whichever
  thread ends the last owner.
- Recovering a typed owner from an `OpaqueOwner` never gives more than the
  erased owner had. A recovery whose destination includes `sendable` gives a
  vacant owner when the erased owner did not include it.

## The lock contract

Zax does not define a mutex type. It relies on any mutex type providing:

- `readLock()` and `writeLock()`, which wait for the lock and return a lock
  token that records which mutex it came from. A grant compares that record
  with the place's governing mutex.
- `tryReadLock()` and `tryWriteLock()`, which try without waiting and return an
  optional lock token. They may fail even when the mutex is free, so a mutex
  that cannot try without waiting returns nothing every time.

A mutex type should also record which thread holds its lock, so that locking
it twice on one thread is a defined panic rather than a silent deadlock. Zax
cannot enforce that inside a library type, so it is a recommendation, not a
requirement. A recursive mutex deliberately allows the second lock instead.
Whatever the mutex type, the compiler rejects a second lock of the same place
wherever it can see one.

On a mutex that has only one kind of lock, `readLock()` takes it exclusively;
the grant is still `readonly`.

Gated places and `threaded` strong pointers offer the same operations through
`->`, using their governing mutex: `->readLock()`, `->writeLock()`,
`->tryReadLock()`, `->tryWriteLock()`, `->mutex()`, `->hasMutex()`, and
`->grant(lock)`. A place declared `gated()` names no mutex, so it offers only
`->grant(lock)`; the others are compile errors there. For pointers, including
what happens when a pointer is vacant or its form was erased, see the
[pointer questions](pointers-and-arenas.md#asking-about-a-pointer-with--).

## Costs and limits

| Choice | Cost |
| --- | --- |
| `sendable` | Checked while compiling; no run-time cost |
| `threaded` pointers | Atomic count updates; the control block records its mutex |
| `grant place` | Taking the governing mutex's lock |
| `->grant(lock)` on a place with a stored or named mutex | One address comparison; the caller already took the lock |
| `->grant(lock)` on `gated()` or `threaded()` | No comparison; the caller already took the lock |
| `concurrent` calls | No lock of their own; whatever atomic operations and explicit grants the body uses |
| Poisoning | Checked while compiling; a guarded `once` construction where a thread entry point can reach it |

Zax does not check:

- **deadlocks between locks taken in different places.** A single call orders
  its own locks; locks taken in separate statements or functions are the
  program's responsibility.
- **generational correctness.** A handle that outlives its row is the
  program's to detect, for example with generation-checked handles.
- **mutational correctness.** Holding one grant across every step that must
  see the same state is the program's design choice.

## Diagnostics

Representative errors:

- a value that is not `sendable`, naming the rejected part and why it cannot
  cross;
- access to a gated place without a grant;
- `grant` on a place whose mutex is brought by the caller, or on a path that is
  already granted;
- a grant or reference that would outlive its lock;
- a granted path passed to an ordinary parameter when the grant does not cover
  everything the function could reach;
- a `concurrent` function whose body touches state that is not protected;
- a poisoned global without a gate, with the chain of calls from the entry
  point;
- a thread start reachable from global construction;
- a copy that breaks a `fuse` claim.

Representative panics:

- a grant whose lock comes from a different mutex than the place's governing
  mutex;
- a grant or lock through a vacant pointer;
- locking where no mutex exists, through a pointer whose form was erased;
- a thread started before global construction completes;
- a second lock of the same mutex on one thread, from a mutex type that records
  its owning thread.

## Source stability

- Adding `fuse never` or a rejected member to a type breaks callers that pass
  values of that type to `sendable` parameters.
- Adding a thread entry point can poison globals in code that has not changed.
  The diagnostic names the entry point responsible.
- Changing an exported global from not poisoned to poisoned changes a binary
  interface.
- Removing `concurrent` from a function breaks callers that relied on calling
  it without a grant.

## Boundaries and maturity

This document is current conceptual design, not a runtime or scheduler
specification.

Still deferred:

- how a program starts a thread at a `threaded` function, how a thread is
  guaranteed to start only once, and what execution context it receives;
- parallel algorithms that let several threads borrow parts of one value at
  once;
- value-level atomic types and the memory model they follow;
- values and destructors that must stay on one thread, and how their
  destruction is scheduled;
- how threaded code calls a function the compiler cannot determine, such as a
  callable read from storage or one from a separately compiled module, given
  that the compiler must know which globals the call touches;
- the order in which a call evaluates its other arguments relative to taking
  the locks its `grant` arguments need;
- the shorter declaration forms for grants, such as which qualifiers may be
  written without a type;
- deadlock ordering beyond one call, and tools for generational and mutational
  correctness.
