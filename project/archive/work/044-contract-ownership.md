# 044: Contract ownership and type recovery

| Field | Value |
| --- | --- |
| Status | Historical / non-normative / audit-only; completed 2026-12-04 |
| Work Item | `044` |
| Created | 2026-12-01 |
| Owns | The bounded review of owning pointers to a contract and of recovering a concrete type from a contract reference or pointer |
| Does Not Own | Borrowing contract references and pointers, `static` and `dynamic` dispatch, fulfill members, and `satisfies`, which keep their current meaning ([contracts](../../language/contracts.md)); dispatcher layout and any ABI; the other questions in `project/raw/contract-follow-ons.md`; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `044` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Current contracts only borrow: a contract reference or pointer is always
`loan`, and `unique`, `strong`, `weak`, and raw `move` or `last` pointers to a
contract are rejected because they are not designed. Code that holds a dynamic
contract reference also cannot get back to the container's concrete type:
`outer cast` from a contract reference is an error. To settle:

- whether, and how, an owning pointer to a contract can exist, and which
  owning roles it supports;
- what a dispatcher must provide for an owner to destroy and free the whole
  container whose type it hides;
- whether, and how, a contract reference or owner can be turned back into the
  container's concrete type, checked or `unsafe`, including `outer cast` from
  a contract reference; and
- how both interact with stances, control blocks, and the existing opaque
  owners.

### Starting input

- The maintainer considers owning contract pointers possible and wants them
  reasoned out from the contract concepts already accepted: an owner would
  hide its container's type, and the dispatcher would also record how to
  destroy and free the whole container.
- Such an owner must use dynamic dispatch, because a static reference or
  pointer has no dispatcher to hold that information.
- Recovering the concrete type is expected to work in a similar way to the
  existing opaque owners, which hide a type and can restore it.
- Owning pointers and recovery belong together because both depend on the
  dispatcher knowing the container's concrete type.
- Representative, illustrative source preserved from the raw input:

  ```zax
  // Illustrative only; owning contract pointers do not exist
  myCircleOwner : Circle * unique = @
  shapeOwner : Drawable * unique dynamic = myCircleOwner as last   // the Circle's type is hidden
  // destroying shapeOwner destroys and frees the whole Circle through the dispatcher

  paint final : ()(shape : Drawable readonly loan & dynamic) = {
    circle : Circle readonly & = shape outer cast Circle.drawing     // error in current design
  }
  ```

### Starting boundaries

- Borrowing contract references and pointers, `static` and `dynamic`
  dispatch, fulfill members, and `satisfies` keep their current meaning.
- No dispatcher layout and no ABI is promised.
- A recovered concrete reference or owner must not allow more than the
  contract reference or owner it came from; the written stance is the limit.
- The other questions in `project/raw/contract-follow-ons.md` (dispatcher
  internals, partial members counting for `satisfies`, splitting a type's
  implementation across partials, and fixed-function roles) stay there unless
  a consequence of this work requires one of them.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the issues owning contract pointers and type recovery raise,
and present a workable set of decisions the maintainer can act on, each with
concrete Zax examples, the realistic options, what each costs, and a
recommendation. Supporting evidence and tensions sit underneath the decisions.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, the writing rules, and the review
  prompts.
- [Zax contracts](../../language/contracts.md) - the accepted contract model
  this work extends, especially "Static and dynamic dispatch", "Passing a
  contract to a function", "Restricting the dispatch a parameter accepts",
  "What a contract can never be", and "Boundaries and maturity".
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md):
  "Which pointers own what they point to", "Pointer ownership roles",
  "Ownership transitions", and "Type-erased ownership and observation" - the
  owning roles, control blocks, and opaque owners this work must fit.
- [Zax composition](../../language/composition.md): "Outer casting to an
  immediate container" and its subsections - the existing outward cast, its
  proof, tracking, and claimed forms.
- [Contract follow-ons](../raw/contract-follow-ons.md): "Owning pointers to a
  contract" and "Recovering the concrete type" - the preserved direction and
  questions.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax transfer stances](../../language/transfer-stances.md), when an owner's
  stance or a transfer into or out of a contract owner is in question.
- [Zax lifetimes and references](../../language/lifetimes-and-references.md),
  "Contract members" and outer casts, when recovery affects reference origins.
- [Zax construction and destruction](../../language/construction-and-destruction.md),
  when destroying a container through an owner raises lifecycle questions.
- [Zax safety and analysis](../../language/safety-and-analysis.md), when a
  recovery form needs a `safe<...>` claim or an `unsafe` operation.
- [Reflection](../raw/reflection.md), when recovery is better expressed as a
  reflection query.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Contracts came from
  `project/archive/work/043-contracts.md`.

## Working record

### How to read this record

The findings under "Aligned findings" were aligned in discussion between the
maintainer and the agent on 2026-12-02. They are still non-authoritative
until a separately authorized promotion. No open concern currently needs a
maintainer decision. "Captures" says where every deferred consequence goes.
Syntax marked illustrative has no standing.

The examples use the declarations in [Zax contracts](../../language/contracts.md):
`Drawable`, `Circle` with its fulfill member `drawing`, `Badge` with `front`
and `back`, `Labelled`, and the nested `Document` and `Undoable`. On a
pointer, the dispatch word comes first after `*` (`* dynamic unique`), as
contracts already require (F13).

Consequence-driven reading so far: "Owners and borrowers", "Pointers", and the
rule for several stances in a row in transfer stances; "Allocate through a
declaration" in pointers; "Contract members" and "Published paths and outer
casts" in lifetimes and references; "Mental model", "Type-side truth versus
declaration-side permission", "Defaults and resolution", and "Ordinary promise
strengthening" in qualifiers; "Declaration-side replacement permission" in
function invocation; "Self-aliasing and interior aliases" in construction and
destruction; and the thread sections of the async and pointer-mechanics raw
inputs.

### Aligned findings

#### F1. An owning contract pointer owns a whole container and shows one contract member

An owning contract pointer owns the whole original value, the value whose type
declares the fulfill member, and lets its holder use only that contract
member. A contract is a lens on the original type: it narrows what the holder
can use, but the value behind it is still the original value.

```zax
myCircleOwner : Circle * unique = @
shapeOwner : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
// shapeOwner owns the whole Circle; through it, code sees only the Drawable member

drawOne(shapeOwner. as dynamic)        // lends the Drawable member, as borrowing pointers do today
reset shapeOwner                       // runs Circle's destructor and frees the Circle
```

- Every owning contract pointer is `dynamic`. A `static` pointer has no
  dispatcher, so it has nowhere to record how to destroy and free the
  container.
- The pointed-to contract member is always `loan`, and the programmer writes
  it, as borrowing contract references already do. No other stance is
  allowed, because a contract member can never be copied or moved out of its
  container. A `loan` destination accepts a source of any stance, so forming
  the owner never needs a stance the source lacks.

```zax
bad : Drawable * dynamic unique = myCircleOwner.drawing as dynamic as last
// error: the pointed-to contract member must be written loan
```

#### F2. What the dispatcher holds

A dispatcher belongs to one fulfill member, not to a pair of container type and
contract. `Badge` has `front` and `back`, both `Drawable`, with different
fulfillments and positions, so each has its own dispatcher.

Besides the role entries, the dispatcher can reserve entries that let an owner
or a recovery reach the original value:

- the offset from the contract member back to the start of the original value;
- a routine for `dynamic outer cast` (F6), which checks the requested type; and
- the original type's destructor and how to free it.

For example, the first role entry could come third in the table. This is a
model of what the dispatcher can contain, not a layout promise; no layout or
ABI is promised.

The dispatcher is shared by every value of the original type, so it holds
nothing about one particular value, such as where that value's allocation
begins. F3 follows from that.

#### F3. Forming an owner

**The dispatch word is its own axis.** Transfer stances currently say that in a
run of stances the last one counts (`source as move as copy` copies). `as
dynamic` is not a stance; it is a separate dispatch axis. A later word replaces
an earlier one only on the same axis, so `as dynamic as last` keeps both:
dynamic dispatch and a `last` transfer.

**`as dynamic` comes first and turns the original value into a dynamic
contract.** It does not take the address of a contained member. It behaves like
a permission: the value becomes a dynamic contract reference or pointer only
when a `Drawable ... & dynamic` or `Drawable ... * dynamic` destination accepts
it. A transfer word written after it applies to the pointer at the start of
the path, not to the member. This works only for contract members, because a
contract member is never a value of its own and can never be moved, so
`as last` cannot mean "take the member":

```zax
myCircleOwner : Circle * unique = @
a : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last

myRawCircle : Circle * last = @
b : Drawable loan * dynamic last = myRawCircle.drawing as dynamic as last

c : Drawable loan * dynamic unique = myCircleOwner as dynamic as last
// shorthand: the destination names Drawable, and the compiler picks Circle's one
// Drawable fulfill member that counts toward satisfies, as `as static` and
// `as dynamic` shorthands do today
```

`(myCircleOwner as last) as dynamic` also works with the shorthand, but it has
no place to name a member, so the member-path form puts `as dynamic` first.

**A contract member path is not a dereference.** In ordinary code,
`myCircleOwner.drawing` reaches through the pointer to the `drawing` member
of the `Circle`. When the path ends at a contract member and is written
`as dynamic`, it only selects which fulfill member's dispatcher to use and
keeps the pointer at the start of the path; the compiler does not read or
touch the value pointed to. The result points at that member of the same
value, and a vacant source gives a vacant result without touching memory or
firing a trapping Nothing policy. This is the same address-preserving rule
that forming a pointer from `p.` already follows. Promotion must teach it
explicitly, because a reader will otherwise assume the `.` dereferences.

**The member path** starts at a pointer and continues through direct resident
members, as an `inner` path does. It may continue through nested contract
members, as in `myEditorOwner.doc.undoing`. It never crosses a pointer,
optional payload, variant alternative, or array element, because the
dispatcher records a fixed offset.

**For blockless `unique` and raw `last` or `move` owners, the pointer must
target the original value itself.** The dispatcher can find the start of the
original value but not the start of a larger allocation around it:

```zax
myScene : Scene * unique = @                      // Scene has a member circle : Circle
d : Drawable loan * dynamic unique = myScene.circle.drawing as dynamic as last
// error: the original type is Circle, but the allocation being transferred is the Scene,
// and the dispatcher can only destroy and free a Circle
```

**Control-block owners** (`unique shareable`, `strong`, `weak`) have no such
limit. They are interior pointers, and their control block already disposes of
the whole allocation. They form through `inner`:

```zax
sharedScene : Scene * strong = @
e : Drawable loan * dynamic strong = inner sharedScene.circle.drawing as dynamic
// shares sharedScene's control block; releasing the last owner disposes the whole Scene
```

The existing interior-pointer rule still applies: when the target or an
enclosing direct place may be replaced, creating the interior owner needs
`intent<inner-pointer-tracks-replacement>`.

#### F4. Owner kinds

Every owner kind the typed pointers have is allowed for contracts, all
`dynamic`: `unique`, `unique shareable`, `strong`, `weak`, the `atomic`
forms, and raw `move` or `last`. Moving to another thread and `atomic` are
allowed even though the compiler cannot check, from the contract alone,
whether the hidden type allows them. Later thread design may tighten this;
see capture C1.

#### F5. Borrowing raw contract pointers

A borrowing raw contract pointer is fine, except from a `unique` allocation,
which allows no raw borrowers under the existing rule. A reference is fine
from any owner. A raw `last` owner is not a borrower, and a `unique` owner
converts into one with `as last`, as typed pointers already do:

```zax
myCircleOwner : Circle * unique = @
view : Drawable loan * dynamic = myCircleOwner.drawing as dynamic             // error: unique allows no raw borrowers
look : Drawable readonly loan & dynamic = myCircleOwner.drawing as dynamic     // fine: a reference
rawOwner : Drawable loan * dynamic last = myCircleOwner.drawing as dynamic as last   // fine: ownership moves
```

#### F6. Recovering the original type with `dynamic outer cast`

`dynamic outer cast Type` recovers the original value from a dynamic contract
reference or pointer. It names only the type, never a member. The dispatcher
came from one fulfill member, so it already knows which member and how to get
back, including from a nested contract member straight to the original type
(from `doc.undoing` back to `Editor`). The word `dynamic` tells the reader that
the cast goes through the dispatcher and checks at run time.

```zax
paint final : ()(shape : Drawable readonly loan & dynamic) = {
  circle : Circle readonly loan & ? = shape dynamic outer cast Circle
  if ?circle {
    use(circle.radius)                  // one dispatcher check; absent if shape is not a Circle
  }
}

found : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
// vacant on mismatch, and shapeOwner still owns the shape and stays usable
```

- **Results:** a reference operand gives an optional reference (`& ?`). A
  pointer operand gives a pointer of the same role, vacant on mismatch. These
  are the shapes `tracked outer cast` already uses.
- **Unchecked form:** inside `safe<exact-origin>{...}`, the cast gives a
  non-optional result without the check. The claim vouches for where the
  contract came from. A false claim has undefined behavior.
- **`as move` and `as last` after the cast** apply to the pointer, as in F3.
  If the cast fails, no pointer forms and nothing transfers. With `as last`,
  though, the compiler cannot know the outcome, so afterward it treats the
  source as finished: still owning, usable only for destruction, as after a
  failed claim from `strong` to `unique`. With `as move`, the source stays
  usable. Teach `as move` next to the cast. An owner declared `* last` can
  only write `as last`; declare it `* move` when it must stay usable after a
  mismatch.
- **Owner roles** follow the existing outer-cast rule for managed pointers: a
  `strong` result shares the operand's control block.
- **Who may recover:** anyone who can name the original type. Contracts are
  lenses, not capability boundaries. Member visibility does not block
  recovery: whoever formed the contract was allowed to, and chose to hand out
  a lens on the original value. A type's author who wants a real boundary
  hands out a small wrapper type that fulfills the contract and refers to the
  original; recovery then yields the wrapper.

```zax
Wallet :: type {
  funds : Integer
  naming private dynamic fulfill : Labelled
  validate private final fulfill naming : (result : Boolean)(name : String) readonly = { }

  labelView final : (result : Labelled writable loan & dynamic)() writable = {
    return _.naming as dynamic
  }
  withdraw final : ()(amount : Integer) writable = { }
}

renameUi final : ()(target : Labelled writable loan & dynamic) = {
  wallet : Wallet writable loan & ? = target dynamic outer cast Wallet
  if ?wallet {
    wallet.withdraw(1000)       // allowed: labelView handed out a writable lens on the Wallet
  }
}
```

- **Teaching consequence:** contracts currently say that a contract reference
  hides the container's concrete type. After promotion, a contract hides the
  type from the compiler, not from a programmer who can name the type.
- **Not composition's outer cast:** composition's outer cast crosses one
  immediate boundary to a named member path. `dynamic outer cast` names a type
  and may cross several boundaries. It shares the name because a contract
  member is contained, but it is taught as its own form.
- **No separate test is added.** The cast's optional or vacant result already
  is the test, at the same cost of one dispatcher check, and `as move` keeps
  the owner on a mismatch. A test such as `is dynamic outer Circle` remains
  possible sugar; see capture C3.

#### F7. Qualifiers on contract references and pointers

Qualifiers belong to the contract reference or pointer, not to the contract
declaration or the dispatcher, and the dispatcher never records the original
value's qualifiers. A contract can contain stored values, and they need the
same protection the original value has.

- **Forming** a contract reference follows the ordinary narrowing rules, so
  its qualifiers never promise more than the original path:

  ```zax
  myCircle : Circle readonly loan & = someCircle
  w : Drawable writable loan & dynamic = myCircle as dynamic    // error: readonly cannot become writable
  r : Drawable readonly loan & dynamic = myCircle as dynamic    // fine
  ```

- **Recovering** keeps or narrows the qualifiers the contract reference
  carries, so it can never exceed the original:
  - access: `writable` may become `readonly`, never the reverse;
  - value mutability: `immutable` survives only when the contract reference
    carries it; `mutable` to `immutable` uses the ordinary analysis or
    `safe<no-mutation-while-held>`; `immutable` never becomes `mutable
    writable`;
  - place replacement: the contract reference carries the original value's
    type-side `final` or `varying`, because the contract is a lens on the
    original value. That is meaningful to the holder: replacing a varying
    original gives the contract's stored members new lifetimes. Recovery
    carries it back, and the existing qualifier rules apply unchanged,
    including the defaults and declaration-side permission.

  ```zax
  myCircle varying : Circle varying
  shape : Drawable writable varying loan & dynamic = myCircle as dynamic   // the original's place truth
  back final : Circle writable varying loan & ? = shape dynamic outer cast Circle
  // truth carried back; this declaration chooses not to replace
  ```

The pointed-to stance is the starting boundary's limit; F14 states the
consequence for recovered owners.

#### F8. Lending a contract member lends a lens on the whole value

Two writable paths to one value are not a Zax restriction. The only concern
is replacement, and it is a lifetime concern under the existing rules: a
dynamic contract loan that carries replacement permission lets a recovered
reference replace the whole original value. The existing renewal rules (in
lifetimes and references and in construction and destruction) treat such a
loan as covering the whole original value.

```zax
touch final : ()(shape : Drawable writable varying loan & dynamic, size : Float writable loan &) = {
  circle : Circle writable varying loan & ? = shape dynamic outer cast Circle
  if ?circle {
    circle .= makeCircle()      // replaces the whole Circle, ending the radius size refers to
  }
  size = 2.0                    // the existing renewal rules apply, as for any replaced container
}

myCircle varying : Circle varying
touch(myCircle.drawing as dynamic, myCircle.radius)
```

No new rule is needed; the promotion must make sure the existing rules count a
dynamic contract loan this way.

#### F9. No static recovery

Recovery is only from `dynamic` contract references and pointers. A `static`
contract reference has no dispatcher, and recovery from it stays an error. It
is possible in principle, because each compiled copy knows its type, but:

- a "failed conversion" decided at compile time is strange; static code should
  use compile-time `if` tests on the type, whose untaken branches compile away;
- static owners such as `* static unique` would compile separate code for each
  pointer use and each contained contract type, which is the larger concern.

Captured as raw future input; see capture C2.

#### F10. Composition's outer cast and the container's `final` or `varying`

An ordinary contained member is not a lens: its own `final` or `varying`
stance is unrelated to its container's, so an outer cast can never take the
container's stance from the member. Without another source, the qualifier
defaults would give the recovered container type-side `varying` with
replacement permission, which could replace a `final` container:

```zax
Car :: type {
  engine varying : Engine varying        // the engine can be replaced on its own
}

parked final : Car final = makeCar()     // this Car's place can never be replaced

inspect final : ()(engine : Engine writable loan &) = {
  car : Car writable loan & ? = engine tracked outer cast Car.engine
  // without the rule below, car would get the varying defaults,
  // so `car .= makeCar()` would compile even when the Car is parked
}
```

Aligned rule:

| How the origin is settled | Recovered container's `final` or `varying` |
| --- | --- |
| Proof | The actual stance, from the container's declaration |
| Managed pointer | The actual stance, from the pointer type |
| `tracked outer cast` | The actual stance, from the `outer tracked` metadata |
| `dynamic outer cast` | The stance the contract reference carries (F7) |
| `safe<exact-origin>` | Type-side `varying`, declaration-side `final`: "this may be replaced, but you may not replace it" |

The `outer tracked` metadata can carry the stance because the container's
place stance is known when the container is built, and construction and
replacement already set the metadata. In practice the metadata can point to
one of two shared descriptions, one for a `final` container and one for a
`varying` container, emitted only when used.

This fixes an existing gap in composition and is promoted with 044, because
the promotion already edits composition's outer-cast section.

#### F11. `OpaqueReferenceObserver` recovery can fail

The observer itself always holds a target and is never vacant, but recovering
a type from it can fail. Its recovery should behave like the other
conversions:

```zax
typedAgain : MyType loan & ? = opaque          // absent on a type, stance, or qualifier mismatch

if opaque is type MyType {
  sure : MyType loan & = opaque                // non-optional after a test the compiler follows
}
```

This replaces the current panic on a runtime mismatch. A statically visible
mismatch stays a compile error. The teaching in pointers and arenas is
reframed around the difference between the observer, which is never vacant,
and recovery from it, which can fail.

#### F12. One `safe<opaque-type>` claim for all opaque recovery

`safe<opaque-type>` vouches that an erased value holds a given type. That fact
is the same for `OpaqueOwner`, `OpaqueObserver`, and
`OpaqueReferenceObserver`, so one claim covers recovery from all three. Today
only `OpaqueOwner` has it.

#### F13. The dispatch word comes first after `*`

Contracts already say that on a pointer the dispatch word comes first after
`*`. Owners keep that rule, so the role and any pointer-layer stance follow
the dispatch word:

```zax
a : Drawable loan * dynamic unique
b : Drawable loan * dynamic strong atomic
c : Drawable loan * dynamic unique copy    // with a stance on the pointer itself
```

The dispatch choice changes the pointer's size, so it is the first thing a
reader sees after `*`. No existing ordering rule changes.

#### F14. A recovered owner's value stays `loan`

A contract member is always `loan`, exclusively, and no conversion removes a
`loan`. A recovered owner's pointed-to value is therefore `loan` as well, and
recovery to anything other than `loan` is not possible:

```zax
myCircleOwner : Circle * unique = @                       // pointed-to Circle is copy
shapeOwner : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
back : Circle loan * unique = shapeOwner dynamic outer cast Circle as move

keep(back. as move)                      // error: the Circle is loan
again : Circle * unique = back as move   // error: loan cannot become copy
```

This is a rule, not a deferral: future design should not try to restore the
original pointed-to stance.

#### F15. A contract pointer always has a dispatcher

A contract pointer or reference is always formed from a value of some
original type, so it always has a dispatcher. When a contract pointer becomes
vacant, it keeps that dispatcher and semantically targets the contract member
of the original type's Nothing instance. Every existing Nothing behavior
applies unchanged, including that type's trapping policy:

```zax
shapeOwner : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
reset shapeOwner          // vacant, but it keeps Circle's drawing dispatcher
shapeOwner.draw()         // dispatches into Circle's Nothing instance, under Circle's Nothing policy

back : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
// vacant: the dispatcher matches Circle, and the source was vacant
```

Consequences:

- **A contract pointer must be initialized from a source.** A declaration
  with no value has nothing to take a dispatcher from:

  ```zax
  missing : Drawable loan * dynamic unique        // error: no source to take a dispatcher from
  ```

- **A vacant contract pointer is formed from a vacant typed pointer.** The
  existing typed default vacant pointer, `(: Circle * unique)`, provides
  one. The program names the type whose vacancy it wants, because something
  has to supply both the dispatcher and the Nothing instance:

  ```zax
  shapeOwner : Drawable loan * dynamic unique = (: Circle * unique).drawing as dynamic as last
  // a vacant Drawable owner with Circle's drawing dispatcher; nothing is transferred or touched

  shapeOwner2 : Drawable loan * dynamic unique = (: Circle * unique) as dynamic as last
  // the same, letting the shorthand pick the member

  Painter :: type {
    shared : Drawable readonly loan * dynamic = (: Circle readonly loan *).drawing as dynamic
    // a borrowing member that starts vacant, so Painter can have a default constructor
  }
  ```

  The `.drawing` here does not dereference the vacant pointer; F3's rule that
  a contract member path is not a dereference makes this safe. Promotion must
  show this example and explain why the type is named.
- **A slot that holds no type at all** uses an optional:
  `Drawable loan * dynamic unique ?`.
- **Arrays of contract owners** need each element initialized from a source,
  like any other element with no default. Array fill syntax belongs to arrays
  and is not invented here.
- **Equality.** Vacant contract pointers with different dispatchers target
  different Nothing instances, so they compare unequal. Vacant contract
  pointers with the same dispatcher compare equal, as same-type vacant
  pointers already do.
- **`@` cannot allocate a contract.** `@` takes its type from the
  destination, so a contract owner cannot receive `@` directly:

  ```zax
  shapeOwner : Drawable loan * dynamic unique = @    // error: nothing tells @ which type to build
  ```

  Allocate the concrete type and form the owner from it.

#### F16. Converting between owner kinds

The conversions allowed between `Circle * unique`, `Circle * strong`, and the
other typed owners are allowed between the matching `Drawable` owners, with
the same conditions and failures. The dispatcher moves with ownership.
Starting from:

```zax
a : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
```

- **`unique` and raw owner:** always works.

  ```zax
  r : Drawable loan * dynamic last = a as last       // r frees the Circle; a is vacant
  a = r as last                                      // back to unique
  ```

- **`unique` to `strong`:** a blockless `unique` must first gain a control
  block, and the cost is visible in source.

  ```zax
  s : Drawable loan * dynamic strong = a as last     // error: a has no control block
  p : Drawable loan * dynamic unique shareable =
    @!{ controlArena: myControlArena } a as last     // allocates a control block; vacant p on failure
  s2 : Drawable loan * dynamic strong = p as last    // fine: p's dormant block becomes shared
  ```

- **`strong` and `weak`:** the weak pointer keeps the dispatcher, and
  acquiring a strong pointer from it restores the same dispatcher.

  ```zax
  w : Drawable loan * dynamic weak = s2
  again : Drawable loan * dynamic strong = w         // vacant if ownership already closed
  ```

- **`strong` back to `unique` or raw:** a claim, which succeeds only when
  this is the sole strong owner, no weak pointers remain, and, for a
  blockless `unique` or raw destination, the original value is the
  allocation root. `is allocation root` on a contract owner asks whether the
  original value is the root.

  ```zax
  u : Drawable loan * dynamic unique = again as last
  // vacant if another owner or weak pointer remains, or if the Circle is inside a larger allocation
  ```

- **Between a contract and a typed pointer:** only by forming (F3) or
  recovering (F6). No ownership conversion crosses implicitly.
- **From an outer contract owner to an inner one:** allowed. The outer
  dispatcher holds the inner fulfill member's dispatcher, because both come
  from fixed fulfill members. The original value stays the same, so recovery
  from the inner owner still goes to the original type:

  ```zax
  docOwner : Document loan * dynamic unique = myEditorOwner.doc as dynamic as last
  undoOwner : Undoable loan * dynamic unique = docOwner.undoing as dynamic as last
  editor : Editor loan * unique = undoOwner dynamic outer cast Editor as move
  ```

  The reverse, from `Undoable` up to `Document`, would need recovery to a
  contract, and a contract is not a type, so it is not possible.

#### F17. Remaining small rules

- **`unsafe cast as last` from a borrowing contract pointer** is allowed,
  matching typed raw pointers. It asserts that the original value is an
  allocation root that nobody else owns.
- **Erasing a contract owner into `OpaqueOwner`:** the opaque owner keeps
  the interior target, as it does today, and recovery to a contract owner
  restores the dispatcher. Details are deferred unless promotion needs them
  (capture C6).

### Captures and destinations

| Capture | What must be preserved | Destination | Activation |
| --- | --- | --- | --- |
| C1. Thread transfer of hidden types | F4 allows `atomic` contract owners and moving contract owners between threads, although the compiler cannot check from the contract whether the hidden type allows it; later thread design may tighten this | `project/raw/pointer-and-arena-mechanics.md`, "Thread affinity and release" | Thread-transfer or cross-thread preparation design |
| C2. Static recovery | F9's reasons and the per-copy compile-time alternative | `project/raw/contract-follow-ons.md`, replacing "Recovering the concrete type" | A program that a generic or `dynamic` recovery cannot express |
| C3. A test before recovery | `is dynamic outer Circle` as possible sugar; its two uses (an owner declared `* last` that must survive a mismatch, and deciding a transfer before it happens) | `project/raw/contract-follow-ons.md` | Real code that needs either use |
| C5. Dispatcher identity across modules | A checked recovery compares dispatchers, so copies of one dispatcher in separately linked code must compare equal; the promoted text promises a correct check, not one pointer comparison | `project/raw/contract-follow-ons.md`, "Dispatcher internals" | Implementing dispatch or designing an ABI |
| C6. Erasing a contract owner into `OpaqueOwner` | F17's direction: the opaque owner keeps the interior target, and recovery to a contract owner restores the dispatcher; what the opaque owner's type witness records is undecided | `project/raw/contract-follow-ons.md` | A program that erases contract owners, or `OpaqueOwner` layout work |
| C7. Shorthand for a vacant contract pointer | `nothing Circle` (illustrative) as possible later shorthand for `(: Circle * unique).drawing as dynamic as last`; it must mean exactly the same thing | `project/raw/contract-follow-ons.md` | Real code where the long form is a burden |

There is no C4: the pinned round trip became the rule in F14, not a deferral.

The raw sections "Owning pointers to a contract" and "Recovering the concrete
type" in `project/raw/contract-follow-ons.md` retire at promotion, apart from
what C2, C3, C5, C6, and C7 keep.

### Superseded from the initial reconstruction

- Naming the member when recovering (`outer cast Circle.drawing`) and using
  member visibility to control recovery: replaced by F6.
- Treating dispatcher records as "a table for that container type and
  contract": replaced by F2.
- Calling the two-writable-paths case an error: replaced by F8.
- A separate `is ... outer` test, for contracts or for composition: not added
  (F6, C3).
- Raw-input spellings `Drawable * unique dynamic` (unmarked pointed-to stance)
  and `Circle readonly &` (no stance): replaced by F1, F6, and F13.
- "No Nothing instance for contracts", with a presence proof required before
  every call: replaced by F15, where a contract pointer always has a
  dispatcher and vacancy targets the original type's Nothing instance.
- Capturing the pinned round trip as raw pressure: replaced by the F14 rule.

### Likely documentation owners at promotion

- [Zax contracts](../../language/contracts.md): owning contract pointers,
  `dynamic outer cast`, qualifiers on contract references, the lens model and
  its teaching consequence, the allowed-places list, the member path that is
  not a dereference (F3), always having a dispatcher and forming a vacant
  contract pointer (F15), conversions between owner kinds (F16), costs,
  diagnostics, source stability, and boundaries.
- [Zax pointers, allocation, and arenas](../../language/pointers-and-arenas.md):
  the "which pointers own" text, the owner-of-the-original-value case for
  blockless owners, `is allocation root`, the `OpaqueReferenceObserver`
  reframing (F11), and the shared `safe<opaque-type>` claim (F12).
- [Zax Nothing instances](../../language/nothing-instances.md): a short
  handoff saying that a vacant contract pointer targets the original type's
  Nothing instance (F15).
- [Zax composition](../../language/composition.md): the outer-cast operand
  rule, the handoff to `dynamic outer cast`, and the container stance rule
  (F10).
- [Zax transfer stances](../../language/transfer-stances.md): the dispatch
  axis in a run of `as` words (F3).
- [Zax qualifiers](../../language/qualifiers.md): a short handoff for F10.
- [Zax lifetimes and references](../../language/lifetimes-and-references.md):
  "Contract members" and outer casts, for F6 and F8.
- [Zax safety and analysis](../../language/safety-and-analysis.md): the claim
  catalog, if it lists `safe<exact-origin>` or `safe<opaque-type>` uses.
- Raw files per the captures table.

The pre-promotion dry run below supersedes this list with the exact affected
files.

## Dispositions and promotion dry run

### Revision during promotion, 2026-12-02: FAIL (R4), then PASS

Promotion started under the PASS result below and stopped when it found a
material terminology collision. The maintainer aligned R4 option A
("contract lens") on 2026-12-02, which returns the result to PASS, and
promotion continued.

#### R4. "Lens" is already Zax vocabulary

R3 defines bare "lens" as a contract reference or pointer. The current owners
already use "lens" with a different meaning: a typed interpretation of the
same storage. "Union lens" is a defined term in terms ("one named offset-zero
typed interpretation of complete untagged union backing"), unions uses it
throughout, and bare "lens" also appears in that sense in terms ("A coercive
view gives one stored region another reviewed typed lens"), structural
shapes, type definitions, qualifiers, safety and analysis, lifetimes and
references, and others:

```zax
// existing meaning, from unions: several typed lenses over one backing
// new meaning, from R3: a contract reference is a lens on its whole value
shape : Drawable readonly loan & dynamic = myCircle as dynamic
```

A reader of "a reference formed from a lens" in lifetimes, or "lens access"
in qualifiers, could no longer tell which kind is meant.

Options:

- **A. Qualify it as "contract lens"**, parallel to "union lens". Both share
  the existing general sense, a typed way of seeing a value that is not a
  separate member, and each qualified term says which kind. Promoted text
  writes "contract lens" at first use in each section and may shorten to
  "lens" only where no union lens is nearby.
- **B. Keep bare "lens" for contracts** and rename the union and coercion
  uses. Large churn in settled owners, for no gain.
- **C. Drop the term** and say "contract reference or pointer" everywhere.
  Loses the explanatory value that R3 aligned on.

Recommendation: A.

Promotion state when paused: contracts, pointers and arenas, composition,
lifetimes and references, transfer stances, operator catalog, and terms are
edited, using bare "lens" in contracts, terms, and lifetimes. Not yet edited:
casting, safety and analysis, Nothing instances, and the four raw files. The
cold-reader and sentence reviews have not run.

Correction found while promoting F10: the aligned table said a managed
pointer's outer cast takes the container's stance "from the pointer type".
The operand's pointer type describes the member, not the container. The
promoted composition text says the control block records the stance with the
allocation root and its type, which composition already says the control
block knows. The meaning (the actual stance is known) is unchanged.

### Promotion review, 2026-12-02

Both validation reviews ran on models other than the writer's: the
comprehension review on GPT 5.6 Sol (extra high effort) and the sentence-level
review on Gemini 4 Neon (high effort), with the review-prompt instructions and
the changed sections of the ten language owners.

#### R5. `OpaqueReferenceObserver` recovery after `is type` or the claim (aligned, promoted)

**Aligned 2026-12-02 and promoted.** `is type` may name a whole destination
type with its qualifiers and stance, as in
`opaque is type MyType readonly loan &`. The test is true when recovery into
that destination would succeed; it is not an exact match, because recovery
may narrow. After the test, recovery into the same or a narrower destination
is non-optional; a wider one stays optional. A bare `is type MyType` stays an
identity-only probe, after which reference-observer recovery stays optional.
`safe<opaque-type>` vouches for the same fact as the full test. For
`OpaqueOwner`, the full test proves type and qualifiers but not ownership
transition success; owners still report failure by vacancy. Contract recovery
is unaffected. Promoted in pointers ("Safe owner recovery",
"`OpaqueReferenceObserver`"), safety ("Opaque owner and observer recovery"),
the operator catalog (`is type`), and terms ("Opaque owner and observers").

The original analysis follows.

F11 changed reference-observer recovery from a panic to an optional
reference. Both reviewers found that the existing non-optional forms are now
unsound. `is type` proves only the type, and `safe<opaque-type>` vouches only
for the type, but recovery can also fail on stance or qualifiers:

```zax
typed : MyType readonly loan & = value
opaque : OpaqueReferenceObserver = typed       // origin hidden from later code

if opaque is type MyType {
  sure : MyType writable loan & = opaque       // type matches, but writable was never put in
}
```

Before F11, this mismatch panicked. Now nothing can represent it in a
non-optional result. Options:

- **A. After `is type` or inside `safe<opaque-type>`, the result is still
  optional;** only the type check is skipped. Simple and sound, but no
  checked non-optional route remains.
- **B. Widen the claim:** `safe<opaque-type>` vouches for type, stance, and
  qualifiers together, so recovery inside it is non-optional. After a plain
  `is type`, the result stays optional.
- **C. A fuller test**, such as `opaque is type MyType readonly loan &`
  (illustrative), proving the whole recorded profile; recovery after it is
  non-optional.
- **D. Keep a panic** for stance or qualifier mismatches after `is type`, and
  absence otherwise.

The agent recommended B; the maintainer chose C, with the "recovery would
succeed" meaning above, which also gives the claim a precise fact to vouch
for.

#### Findings fixed in the promoted text

- A call through a proved-vacant contract pointer was shown as running; it is
  an error under Nothing instances (contracts, Nothing instances). The
  unchecked case is now described separately.
- `weak` was called an owner; it is an observer (contracts, pointers).
- The non-dereference rule now applies only when forming a contract pointer;
  forming a reference through a pointer dereferences it.
- Optional-reference access now uses postfix `.`, and replacement uses
  `circle. .= ...` (contracts).
- The composition example now declares `car final : Car writable varying loan &`,
  since default declaration-side `varying` would exceed the cast's result.
- The operator-catalog example now writes the required stance on an optional
  reference (`Container readonly loan & ?`), and no longer miscounts forms.
- Static-dispatch costs are per concrete type and fulfill member (contracts
  costs, terms).
- Examples no longer reuse a pointer after `as last`, and `keep` no longer
  collides with the later `Circle` example (`consumeCircle`).
- The contract lens definition now states its concrete consequences, and
  "original value" is defined without depending on nested contracts.
- Diagnostics now exclude parameters from "no source", say "further pointer",
  and include `dynamic outer cast` naming a contract.
- Smaller wording fixes across pronouns, code-as-actor, and links, including
  terms' "Contract" entry (owning pointers) and "Opaque owner and observers"
  (interior targets; observers are pointers or references, not targets).

#### Findings rejected, with reasons

- "Write 'finished', not 'vacant', after `as last`": pointers already
  describes a source given `as last` as vacant ("ownership moves to taken;
  owner is vacant"); the examples now avoid reusing such a source instead.
- "`final` and `varying` are not stances": qualifiers itself calls them the
  place's stance ("an omitted type-side stance inherits that actual stance"),
  so composition's wording follows the owner.
- "`touch` should state the exact error": the outcome of a call that passes a
  container with replacement permission and a reference to its member is
  owned by lifetimes and references and is not established there; the
  examples now state only how the call is checked, without inventing a result.

#### Pre-existing issues the reviews found outside 044's changes

These were not introduced by 044 and sit outside the authorized change.
Proposed disposition at closure, for the maintainer to confirm:

- **Teaching-debt log** (reader friction, meaning correct):
  - contracts, "Static and dynamic dispatch": `relabel` and `show` use
    `& dynamic` before "Restricting the dispatch a parameter accepts" teaches
    it, and the generic-instantiation sentence mixes accepted behavior with
    "not established yet";
  - contracts, "Passing a contract to a function": the shorthand rule does
    not mention that private or partial-added members also force naming the
    member;
  - composition, "`outer tracked` costs and lifecycle": "atomic" for an
    indivisible structural component reads like the concurrency qualifier,
    and the paragraph is specification-dense;
  - composition and operator catalog: "selected contract" (analysis rules)
    sits next to Zax `contract` without saying which is meant;
  - terms, "Outer cast": does not say that a pointer operand gives a pointer,
    and lists only `strong` and `weak` as keeping their role;
  - safety, "Opaque owner and observer recovery": "nonexecuting proof
    operation" and other dense phrasing.
- **Semantic contradictions** (not teaching debt; need a design owner):
  - pointers, end of "`OpaqueReferenceObserver`": pairing an `OpaqueOwner`
    with an `OpaqueObserver` "for an erased interior target" contradicts
    `OpaqueOwner` keeping interior targets;
  - safety: "cannot recover an erased interior target from allocation-root
    ownership" is ambiguous against the same rule;
  - composition, "Diagnostics": "`tracked outer cast` without the required
    `outer tracked` capability" omits the managed-pointer exception that the
    same page teaches;
  - contracts, "Other contract references": whether an ordinary function may
    declare a `static` contract local when the concrete type is visible.

### Maintainer review after promotion, 2026-12-03

Aligned and applied:

- **R6. Separate recovery test.** The qualified form of `is type` from R5 is
  replaced by a separate operator, `value is recoverable as DestinationType`,
  true when recovery into that whole destination (type, stance, and
  qualifiers) would succeed. `is type Type` stays the identity-only probe.
  `is exact type` (an exact match of the recorded stance and qualifiers) is
  not added; record it as possible later if a program needs the widest
  destination that recovery accepts. An implementation may answer all of
  these with one comparison against the erased value's private record; that
  stays out of language documentation. Promoted in pointers, safety, the
  operator catalog, and terms.
- **Composition.** The `safe<exact-origin>` row now says the result is type-side
  `varying` and declaration-side `final` whatever the container's actual
  declaration, and the section says that a contract-required proof makes the
  claim unnecessary (compiler-private proof still does not).
- **Contract lens wording.** "Refers to the whole value" read as if the lens
  were the value. Contracts, terms, lifetimes, and composition now say a
  contract lens points at the member and is tied to its original value: the
  lens's qualifiers describe the original value, an owning lens owns it, and
  `dynamic outer cast` gets it back from a dynamic lens.
- **`as` grouping.** Contracts, transfer stances, and the operator catalog now
  show `(pointer as dynamic) as last` and say that a later `as` phrase replaces
  an earlier one only when both write a transfer stance or both write a
  dispatch choice, replacing "both are kept" and "a later word".
- **Smaller wording:** "means the same" became "forms the same owner", and the
  replacement sentence in lifetimes names its subject.
- **Composition, 2026-12-04:** "Under a `safe<exact-origin>` claim, nothing
  records the stance" was wrong, and so was the first correction ("the claim
  skips the check"). The compiler still attempts the proof, and a claim it
  can prove is redundant and reported; only when it cannot prove the origin
  does it accept the programmer's vouching. The claim covers the origin, not
  how the container's place is declared, so the result uses the safe default.
  Reworded accordingly.

`is exact type` is captured in `project/raw/pointer-and-arena-mechanics.md`,
"Revalidating opaque owner recovery", with its one use case and activation.

### Disposition of the pre-existing review findings, 2026-12-04

The maintainer asked to capture the debt. On rechecking, every friction item
except one lies in a section 044 materially changed, where documentation
architecture requires a fix rather than a log entry. They were fixed:

- contracts, "Static and dynamic dispatch": `relabel` now notes what
  `& dynamic` means and where it is taught; the generic-instantiation
  sentence separates the rule from the unpromised layout;
- contracts, "Passing a contract to a function": the shorthand rule now says
  a `private` or partial-added member must also be named;
- composition, "`outer tracked` costs and lifecycle": "atomic" became
  "indivisible";
- terms "Outer cast" and the operator catalog: "selected language contract" is
  glossed as the language's analysis rules, unrelated to a Zax `contract`, and
  terms says a pointer operand gives a same-role pointer.

The safety "nonexecuting proof operation" item is already in the
teaching-debt log under work item 041, so nothing was added.

Three of the four "contradictions" were unclear wording, not contradictions,
and were fixed in place:

- pointers, end of "`OpaqueReferenceObserver`": the `OpaqueOwner` plus
  `OpaqueObserver` pairing is for interior addresses that `inner` cannot form,
  such as a dynamic array element;
- safety, "Opaque owner and observer recovery": the claim cannot change which
  target is recovered (an owner that erased a root gives back the root);
- composition, "Diagnostics": the `outer tracked` requirement now states the
  managed-pointer exception.

#### Open: `static` contract locals in ordinary functions

Contracts, "Other contract references", says a `static` contract reference or
pointer is allowed "only as a parameter, or as a local in code that the
compiler builds for one known concrete type, such as a generic or a function
with a `& static` parameter". An ordinary function also knows its locals'
concrete types:

```zax
drawLocal final : ()() = {
  myCircle : Circle
  local : Drawable readonly loan & static = myCircle as static   // allowed?
  drawOne(local as static)
}
```

This is pre-existing and needs a maintainer decision; it does not affect
044's findings.

**Aligned and applied, 2026-12-04:** allowed. The parameter-only wording was
meant to stop a function from silently becoming a generic; a local formed
from a value whose type is known where it is declared involves only one type,
so it does not. Contracts, "Other contract references", now allows a `static`
contract reference or pointer wherever the compiler knows the concrete type
behind it, with the `drawLocal` example. The existing diagnostic, "a `static`
reference or pointer where no concrete type is known", already matches.

### Dry run, 2026-12-02: PASS (revised from FAIL)

The first result was FAIL because R1 and R2 below needed alignment. Both were
aligned on 2026-12-02, together with the decision to define "lens" as a term
(R3), and the result is now PASS. The maintainer separately authorized
promotion once the result was PASS.

#### Alignments recorded after the first result

- **R1 aligned (option A).** `shapeOwner dynamic outer cast Circle as move`
  is written without parentheses and means
  `(shapeOwner dynamic outer cast Circle) as move`. No precedence changes:
  both forms are at ordinary phrase precedence, same-level phrases group from
  the left, and the right operand of `dynamic outer cast` is a type name, as
  with `is type Type`. The operator catalog states the grouping. If a future
  change allowed a computed type there, the catalog would say that the right
  operand ends at the type name. Parentheses remain valid.
- **R2 aligned.** Owning contract pointers may be parameters and results,
  must write `dynamic`, and the caller writes the forming or transfer
  explicitly. Leaving the dispatch for the caller to choose remains a feature
  of borrowing parameters only.
- **R3 aligned: "lens" is a defined term.** The writing rules forbid
  metaphors but allow a coined term once it is defined. Contracts defines it
  after the plain statement, terms gets an entry, and the teaching uses it
  consistently: a contract reference or pointer refers to the whole value
  that contains the contract member, but code can use only the contract's
  members and roles through it; Zax calls such a reference or pointer a
  **lens** on that value. The definition says in one sentence that a Zax lens
  is not the first-class getter and setter object that functional
  programmers call a lens. The term applies only to contract references and
  pointers: an ordinary member reference does not refer to its container,
  which is why F10 treats outer casts from ordinary members differently. This
  replaces the teaching-plan caution against using the word.

Read for this dry run, beyond earlier reading: the operator catalog's
outer-cast, transfer-stance, contract-dispatch, and lifecycle-form sections
and its fixity rules; "Same-level" grouping and phrase fixity in operator
phrases; "Direct-member references cross a renewal boundary" in lifetimes and
references; the claim catalog and "Opaque owner and observer recovery" in
safety and analysis; "Static and dynamic dispatch", "Opaque owner and
observers", and "Outer cast" in terms; canonical ordering in qualifiers;
"`outer tracked` participates in structure" in structural shapes; every
mention of contracts in pointers, composition, casting, and Nothing
instances; the raw index entry for contract follow-ons and the contract
passage in the reflection raw input.

### Required alignments before promotion

#### R1. How `dynamic outer cast Type as move` groups

Operator phrases say that adjacent independent phrase applications need
grouping. The transfer-stance forms group from the left when repeated, but no
rule says how a binary phrase followed by a post-unary phrase groups. F6
writes the cast and the transfer together:

```zax
found : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
// intended: (shapeOwner dynamic outer cast Circle) as move
// other reading: shapeOwner dynamic outer cast (Circle as move), which is meaningless,
// because the right operand is a type
```

- **A. Allow the ungrouped form.** The right operand of `dynamic outer cast`
  is a type identity, as with `is type Type`, so `Circle as move` cannot be
  its operand, and only one reading survives. The operator catalog states
  this grouping for the form. Matches the left-to-right reading of
  `as dynamic as last` in F3.
- **B. Require grouping:** `(shapeOwner dynamic outer cast Circle) as move`.
  No new grouping statement is needed, at the cost of parentheses in every
  owner recovery.

Recommendation: A.

#### R2. Owner parameters and results must write `dynamic`

F1 says every owning contract pointer is `dynamic`. Current contracts let a
function parameter leave the dispatch out so the caller can choose, and say
that a contract parameter "is always a reference or a non-owning pointer". F1
and F4 imply that a parameter or result can be an owning contract pointer,
and that it must then write `dynamic`, but this was never discussed directly:

```zax
keep final : ()(shape : Drawable loan * dynamic unique) = { }   // takes ownership of the whole value
keepAny final : ()(shape : Drawable loan * unique) = { }        // error: an owner must write dynamic

keep(myCircleOwner.drawing as dynamic as last)                  // forms the owner at the call (F3)
keep(shapeOwner as move)                                        // passes an existing owner

make final : (result : Drawable loan * dynamic unique = (: Circle * unique) as dynamic as last)() = {
  // result starts vacant with Circle's dispatcher (F15); the body may replace it
}
```

Recommendation: confirm. Owner parameters and results are allowed, they must
write `dynamic`, and leaving the dispatch for the caller remains a borrowing
parameter feature only.

### 1. Ownership map

| Finding | Lasting owner | Notes |
| --- | --- | --- |
| F1 whole-value owner, `dynamic` only, `loan` member | contracts | New section; pointers keeps a short handoff |
| F2 dispatcher per fulfill member and its entries | contracts | No layout promised; terms updates the definition |
| F3 forming, dispatch axis, member path not a dereference, root-only blockless owners | contracts | Transfer stances adds the dispatch-axis rule for a run of `as` words; operator catalog updates the dispatch forms |
| F4 owner kinds | contracts, pointers | Thread pressure to raw (C1) |
| F5 raw borrowers | pointers ("Which pointers own") | Existing `unique` rule, restated for contracts |
| F6 `dynamic outer cast` | contracts | Composition, operator catalog, terms, casting, lifetimes, and safety hand off |
| F7 qualifiers | contracts | Qualifiers needs no change |
| F8 loan covers the whole value for renewal | lifetimes ("Direct-member references cross a renewal boundary", "Contract members") | Contracts states the consequence |
| F9 no static recovery | raw contract follow-ons (C2); contracts boundaries | |
| F10 outer cast container stance | composition | Qualifiers and terms hand off |
| F11 `OpaqueReferenceObserver` recovery can fail | pointers ("`OpaqueReferenceObserver`") | Safety and terms update |
| F12 shared `safe<opaque-type>` | pointers ("Safe owner recovery") | Safety already applies it to all three; pointers catches up |
| F13 dispatch word first | contracts examples | Qualifiers already states it; no change |
| F14 recovered value stays `loan` | contracts | |
| F15 always a dispatcher, initialization, vacant form, equality, no `@` | contracts | Pointers and Nothing instances hand off |
| F16 conversions between owner kinds | contracts | Pointers' transition sections remain the typed authority |
| F17 `unsafe cast as last`, `OpaqueOwner` erasure | contracts; casting for the stance-only cast | Erasure details to raw (C6) |
| R1, R2 | contracts, operator catalog | After alignment |

### 2. Affected files

Current owners: `language/contracts.md`, `language/pointers-and-arenas.md`,
`language/composition.md`, `language/lifetimes-and-references.md`,
`language/transfer-stances.md`, `language/operator-catalog.md`,
`language/terms.md`, `language/safety-and-analysis.md`, `language/casting.md`,
`language/nothing-instances.md`.

Raw inputs: `project/raw/contract-follow-ons.md`, `project/raw/README.md`,
`project/raw/reflection.md`, `project/raw/pointer-and-arena-mechanics.md`.

Unchanged after checking: `language/qualifiers.md` (canonical ordering
already puts the dispatch word first after `*`, and F10's rule uses existing
qualifier behavior), `language/structural-shapes-and-compatibility.md`
(`outer tracked` promises no metadata layout, so carrying the container's
stance changes nothing there), `language/function-invocation.md`,
`language/intent-acknowledgements.md`, and the routers.

### 3. Can the owners absorb the findings?

- **Contracts** is the cohesive owner and grows by two sections. It stays one
  document: a reader learning contract owners needs the borrowing model first,
  and both share the dispatcher.
- **The vacant form needs no extension.** `(: Circle * unique)` is an
  ordinary declaration expression, and `empty : MyValue * unique` already
  starts vacant.
- **F8 fits the existing renewal rule.** Using a member reference after its
  container is replaced is an intent error acknowledged with
  `intent<reference-tracks-replacement>`. Lifetimes only needs to say that a
  dynamic contract loan with replacement permission counts as a loan of the
  whole value for that rule.
- **Composition's outer-cast section** absorbs F10 as a short subsection and
  replaces the operand rule with a handoff. A naming hazard to manage:
  composition uses "selected language contract" for analysis rules, which is
  unrelated to a Zax `contract`; the handoff sentence must not put the two
  side by side without saying which is meant.
- **Safety's claim catalog** already describes `safe<opaque-type>` for all
  three opaque facilities, but still says reference-observer recovery
  panics; F11 changes that line. The `exact-origin` row widens to cover a
  contract reference claimed to come from a value of the named type.
- **Casting** says the destination of `unsafe cast` is never a contract. F17's
  `unsafe cast as last` changes only the stance, not the type, so it needs
  one clarifying sentence rather than a rule change.

### 4. Missing, overloaded, or misbounded owners

None missing. Contracts' `Owns` metadata grows to include owning contract
pointers and recovery; its `Does Not Own` keeps typed ownership in pointers.
Pointers' `Owns` drops nothing and its contract paragraph becomes a handoff.

### 5. Terminology, index, navigation, and references

- **Terms:** a new "Lens" entry (R3); "Static and dynamic dispatch" changes the dispatcher definition
  from "a table for one container type and one contract" to one per fulfill
  member; "Outer cast" adds `dynamic outer cast`; "Opaque owner and
  observers" notes that reference-observer recovery can fail.
- **Operator catalog:** the "Container and member navigation" table row and
  "Outer-cast forms" add `dynamic outer cast` and drop "the operand is never
  a contract"; "Contract dispatch forms" says `as dynamic` can form an owner
  and how it combines with a following transfer word (and R1's grouping);
  "Replacement, optional, pointer, and function lifecycle forms" notes what
  `is allocation root` asks on a contract owner; the `is type` paragraph is
  unchanged.
- **Casting:** the "Get the container from a member" table gets a sibling
  row for getting the original value from a contract.
- **Routers:** no change; no new file.
- **Raw index:** the contract follow-ons entry's activation text drops the
  two resolved triggers and adds those for C2, C3, and C5 to C7.

### 6. Material kept out of current owners

C1 (thread transfer of hidden types), C2 (static recovery), C3 (a test before
recovery), C5 (dispatcher identity across modules), C6 (erasing a contract
owner into `OpaqueOwner`), and C7 (`nothing Circle` shorthand), each to the
destination in the captures table. No implementation mapping enters current
owners: F2's entries are described as what the dispatcher can hold, with no
layout.

### 7. Relocations and archive effects

No file moves. In `project/raw/contract-follow-ons.md`, "Owning pointers to
a contract" retires, "Recovering the concrete type" is replaced by C2, C3,
C6, and C7, and "Dispatcher internals" gains C5. `project/raw/reflection.md`
keeps listing contracts as a reflection topic but stops calling reflection a
possible route to recovery. This work file archives at closure.

### 8. Structure proposal

Keep the current layout. Contracts gains two sections after "Other contract
references":

1. "Owning a value through a contract" (F1, F3, F4, F5, F13, F15, F16, F17,
   R2), taught in this order: what the owner owns and why it is `dynamic`;
   forming one; the vacant form; changing owner kinds; small rules.
2. "Getting the concrete type back" (F6, F7, F8, F14, R1).

"A contract cannot exist outside a container", "Other contract references"
(the `Painter` member needs a source under F15), "What a contract can never
be", "Costs", "Diagnostics", "Source stability", and "Boundaries and
maturity" change in place. Focused reading for owners starts at contracts
and hands off to pointers for typed ownership rules. Raw material stays out
of ordinary reading paths.

### 9. Proposed promotion change set

- **contracts:** metadata (`Owns`, `Applies To`); the allowed-places list in
  "A contract cannot exist outside a container"; "Static and dynamic
  dispatch" (dispatcher per fulfill member); "Passing a contract to a
  function" (owner parameters, R2); "Other contract references" (`Painter`
  initialized, F15); the two new sections; "What a contract can never be"
  (remove the outer-cast ban, keep the others, replace "hides the
  container's concrete type"); "Costs" (owner size, the check in
  `dynamic outer cast`); "Diagnostics" (remove "an owning pointer to a
  contract" and the outer-cast operand item; add: an owner without
  `dynamic`, a pointed-to contract member not written `loan`, a contract
  pointer with no source, `@` into a contract owner, a blockless or raw
  owner formed through an ordinary member, `dynamic outer cast` on a
  `static` reference, a recovery that would remove `loan`); "Source
  stability"; "Boundaries and maturity".
- **pointers:** "Which pointers own what they point to" (contract paragraph
  becomes a short handoff and drops "currently an error"); "Allocation roots
  and records" or "Unique ownership" (one sentence on the whole-value case);
  "Shared to unique" (`is allocation root` on a contract owner);
  "`OpaqueReferenceObserver`" (F11 reframing and examples); "Safe owner
  recovery" (F12); diagnostics if they list contract owners.
- **composition:** the operand sentence in "Exact stored-member targets"
  becomes a handoff to `dynamic outer cast`; a new subsection in "Outer
  casting to an immediate container" for F10's table; "`outer tracked`
  costs and lifecycle" (metadata records the container's place stance);
  diagnostics.
- **lifetimes and references:** "Contract members" (owners, F8); one
  sentence in "Direct-member references cross a renewal boundary" or
  "Published paths and outer casts" for F8.
- **transfer stances:** "Writing a stance at a use" (the dispatch word is its
  own axis in a run of `as` words); "Pointers" (an owning contract pointer's
  pointed-to member is `loan`).
- **operator catalog, terms, casting, safety and analysis, Nothing
  instances:** as in steps 3 and 5; Nothing instances gets one handoff
  sentence where it explains what a vacant pointer targets.
- **raw:** `contract-follow-ons.md` per step 7 and the captures;
  `README.md` entry; `reflection.md` passage;
  `pointer-and-arena-mechanics.md` "Thread affinity and release" gains C1.
- **this work file:** dispositions recorded; archival waits for closure.

### 10. Teaching plan

- **Contracts, "Owning a value through a contract."** The reader arrives
  knowing borrowing contract references and wanting a list of shapes of
  different types. What changes: an owner holds the whole value and lets
  code use only the contract. They might wrongly try `Drawable * dynamic
  unique` without `loan`, `= @`, an uninitialized declaration, or `.drawing`
  expecting a dereference. Teach "the compiler does not read the value"
  beside the vacant-form example, and say why the type is named. Define
  "lens" (R3) where contract references are first taught, before this
  section depends on it. Define "original value" in plain words before using
  it, or say "the value that contains the contract member".
- **Contracts, "Getting the concrete type back."** The reader holds a
  `Drawable` and needs the `Circle`. What changes: one checked cast, by type
  name. They might wrongly try to name the member, expect `as last` to keep
  the owner after a mismatch, or expect recovery to give a movable value.
  Show `as move` beside the cast, the `Wallet` example with the wrapper
  alternative, and the qualifiers that carry over.
- **Contracts, "What a contract can never be."** Replaces "hides the
  container's concrete type" with what is now true: code that can name the
  type can get it back. A reader might take a contract as a security
  boundary; say plainly that it is not, and what is.
- **Pointers, `OpaqueReferenceObserver`.** The reader recovering a typed
  reference. What changes: a mismatch gives absence, not a panic; the
  observer itself still always holds a target. They might conflate the two.
- **Composition, outer casts and the container's stance.** The reader holding
  an `Engine` reference. What changes: whether the recovered `Car` may be
  replaced depends on how the origin was settled. They might expect the
  member's own `varying` to apply to the container. Lead with the `parked`
  example.
- **Lifetimes, operator catalog, transfer stances, terms, casting, safety,
  Nothing instances.** Local handoffs: say why the rule matters at that
  point, give one short example where the local reader would otherwise guess,
  and link to contracts.

No teaching-debt observations were recorded during 044.

## Closure, 2026-12-04

The maintainer authorized closure, preparation of 045, and a commit and push.

- **Promotion:** F1 to F17 and R1 to R6, with the later wording and
  `static` contract local decisions, are in their current owners. The two
  independent reviews ran on the first promotion pass; the later edits were
  reviewed by the maintainer, not by a second independent pass.
- **Captures:** C1 in `project/raw/pointer-and-arena-mechanics.md` ("Thread
  affinity and release"); C2, C3, C6, and C7 in `project/raw/contract-follow-ons.md`;
  C5 in that file's "Dispatcher internals"; `is exact type` in
  `project/raw/pointer-and-arena-mechanics.md` ("Revalidating opaque owner
  recovery"). There is no C4.
- **Teaching debt:** nothing added to the log; every friction item in a
  section 044 changed was fixed, and the one remaining item was already
  logged under 041.
- **Carried into 045:** whether a provable `safe<exact-origin>` claim on
  `dynamic outer cast` is reported as redundant, and whether a provable plain
  `dynamic outer cast` stays optional. Both belong with 045's re-examination
  of tracking, claims, and dynamic pointers.
- **Design direction raised at closure and carried into 045, not decided:**
  whether `dynamic` should become a general property of any pointer or
  reference carrying a static description of where its target sits,
  replacing `outer tracked`; whether the opaque facilities are erased forms of
  such pointers; and how the "fat" versus "very fat" representation of a
  shared dynamic pointer is chosen. The maintainer's position for 045: the
  representation is a compiler and target choice, defined by the target (not
  undefined behavior), possibly exposed to the programmer, and 045 must
  re-examine the tradeoffs rather than assume the generalization is right.
