# 043: Contracts

| Field | Value |
| --- | --- |
| Status | Historical / non-normative / audit-only; completed 2026-12-01 |
| Work Item | `043` |
| Created | 2026-11-28 |
| Owns | The bounded review of whole-type contracts: a `contract` declaration, the `satisfies` relation, how concrete and generic types satisfy a contract, and how `requires` names one |
| Does Not Own | Member-level `abstract` roles and their fulfillment, which keep their current meaning (composition); the design of dynamic contract references, which this item must keep possible but not design; current generic, composition, and structural behavior, which stays with its owners until a promotion is authorized; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `043` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Zax has no whole-type contract. Generic constraints are `Boolean` functions or
`requires` expressions, and `abstract` roles are member-level requirements that
an `own` member places on its immediate container. To settle:

- how a `contract` is declared, and what it may hold;
- what `satisfies` means between a type and a contract, and how a type comes to
  satisfy one;
- how a generic type or function satisfies a contract;
- how `requires` names a contract; and
- how contracts relate to `abstract` roles, structural shapes, and
  compatibility posture.

### Starting input

- The maintainer likes `contract` as a type-like declaration with limitations,
  and `satisfies` as the relation. Both are starting points to refine, not
  settled syntax.
- Generics must be able to satisfy contracts, not only concrete types.
- Representative, illustrative source from the discussion that raised this
  item:

  ```zax
  // Illustrative only; no contract or satisfies syntax exists.
  Drawable :: contract {
    draw abstract : ()() readonly
    label abstract : String
  }

  drawAll$ final : (Shape : type)()(shapes : Shape[]) requires Shape satisfies Drawable = {
  }
  ```

- The same contract is later meant to support an explicitly coerced dynamic
  reference. That form is a fat reference: a data pointer plus a generated
  dispatcher, with value roles read through an offset into the data. Its
  contents are never copied, and the caller always writes the coercion. The
  maintainer's direction for it is preserved in
  `project/raw/dynamic-contract-values.md`.

### Starting boundaries

- Member-level `abstract` roles keep their current meaning. A contract must not
  turn them into inheritance, runtime interface storage, a vtable, or implicit
  dynamic dispatch.
- Dynamic contract references are a follow-on. This item must not close off
  the direction in the raw input, but it does not design dynamic dispatch,
  dispatcher layout, or its coercion syntax.
- No ABI is promised.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the issues contracts raise, and present a workable set of
decisions the maintainer can act on, each with concrete Zax examples, the
realistic options, what each costs, and a recommendation. Supporting evidence
and tensions sit underneath the decisions.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, and the writing rules.
- [Zax generics](../../language/generics.md): "Constraints", including
  "The short form" and "`requires` clauses", and "What a failed constraint
  does" - the current constraint model that contracts must fit.
- [Zax composition](../../language/composition.md): "Abstract roles and
  explicit fulfillment" and its subsections - the member-level roles a
  contract must stay distinct from.
- [Zax structural shapes and compatibility](../../language/structural-shapes-and-compatibility.md):
  "Five questions that must remain separate" and "Compatibility posture" - the
  accepted meanings of identity, shape, operation permission, and whole-type
  conformance.
- [Type parameters and generics](../raw/type-parameters-and-generics.md),
  "Whole-type abstract-contract pressure" - the existing open questions.
- [Contracts and dynamic contract values](../raw/dynamic-contract-values.md) -
  the maintainer's direction and the follow-on this item must keep possible.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax generics](../../language/generics.md), specialization ranking and
  checking generic bodies, when a contract affects ranking or body checking.
- [Zax partials](../../language/partials.md), hooks, when a partial is asked to
  help a type satisfy a contract.
- [Zax function invocation](../../language/function-invocation.md), callable
  selection, when a contract changes which overload is viable.
- [Zax transfer stances](../../language/transfer-stances.md), when a contract
  role states a stance.
- [Reflection](../raw/reflection.md), when a contract must be reflected.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Generics came from
  `project/archive/work/036-generics.md`; composition and `abstract` roles came
  from `project/archive/work/020-own-and-composition.md`.

## Working record

This record holds the contract model reached in discussion with the language
maintainer from 2026-11-28 to 2026-11-30. Findings marked aligned are accepted
for this review scope but are not language design until a separately
authorized promotion places them in their owners. Every source form here is
illustrative; no `contract`, `static`, `dynamic`, or `satisfies` syntax exists
in current owners.

### How to read this record

- [Aligned model](#aligned-model) is what the maintainer and agent agreed,
  in teaching order, with examples.
- [Deliberate limits](#deliberate-limits) are restrictions that were chosen,
  not overlooked.
- [Decided after review](#decided-after-review) holds the items that were
  open in the first version of this record and are now aligned, each with
  its example.
- [Open decisions](#open-decisions) holds items still needing a decision.
  Each has examples, options, costs, and a recommendation.
- [Consequences for promotion](#consequences-for-promotion) lists what
  promotion must change in other owners and raw inputs.
- [Frame note](#frame-note) records where the discussion went past the fixed
  starting boundaries, and why.
- [Superseded](#superseded) explains what replaced the initial reconstruction.

### Aligned model

#### A type can declare roles but never uses them; a contract can use them

A `type` may declare `abstract` roles. Its own code never calls or reads
them. When the type is used on its own, or as a member that does not activate
it, its roles are simply dropped, and the type works as written.

A `contract` is a type-like declaration that is incomplete until a container
fulfills it. It may hold stored members, function bodies, and roles, and its
own code may use its roles. Because it can depend on its roles, a contract
never exists on its own: it is never a local, a parameter by value, a result
by value, or the target of an owning pointer, and it can never be copied.

```zax
// Illustrative only
WindowParts :: type {
  frame : Rect
  onClose abstract : ()()                    // WindowParts never calls onClose
}

Labelled :: contract {
  label : String
  rename final : ()(name : String) = {
    if _.validate(name) {                    // a contract may call its own role
      _.label = name
    }
  }
  validate abstract : (result : Boolean)(name : String) readonly
}

preview : WindowParts                        // fine: onClose is dropped
naming : Labelled                            // error: a contract cannot exist on its own
```

Inside a contract's own function, `_` is the contract's place inside its
container. `_.label` is the contract's stored member; `_.validate` is a role,
answered by the container's fulfillment. Nothing in a contract can reach a
member of its container that is not one of the contract's roles.

`outer` remains the spelling for the containing type in a role prototype, as
composition uses it today. A type with roles may use `outer` in a role
prototype, because nothing ever calls that role through the type. A contract
may not use `outer`, because a contract's code may be compiled once and shared
by containers of different types. A contract that needs the container's type
takes it as a parameter:

```zax
// Illustrative only
WindowParts :: type {
  handle abstract : (result self : outer &)()     // fine in a type
}

Comparable$(Other : type) :: contract {
  equals abstract : (result : Boolean)(other : Other readonly loan &) readonly
}
```

#### A member activates roles, because layout matters

A container takes on a type's or a contract's roles through a member
declaration, not through a clause on the container's own definition. A
contract can carry stored members, and the container decides where in its
layout those members sit.

`own` is no longer how roles are activated. `own` only publishes a member's
names into the container. Publishing and activating are independent choices.

#### The member forms

```zax
// Illustrative only
Dialog :: type {
  preview : WindowParts                      // a type, used as is: its roles are dropped
  window fulfill : WindowParts               // a type, activated: Dialog must fulfill onClose
  naming static fulfill : Labelled           // a contract, static binding
  history dynamic fulfill : Undoable         // a contract, dynamic binding

  onClose final fulfill window : ()() = { }
  validate final fulfill naming : (result : Boolean)(name : String) readonly = { }
  // ... fulfillments for history
}
```

| Member type | Written | Meaning |
| --- | --- | --- |
| Type with roles | nothing | Used as is; fulfilling one of its roles is an error |
| Type with roles | `fulfill` | Its roles must be fulfilled by the container |
| Type with roles | `static` or `dynamic` | Error: the type's code never calls its roles, so there is nothing to bind |
| Contract | `static fulfill` or `dynamic fulfill` | Its roles must be fulfilled; the binding is chosen |
| Contract | `fulfill` alone, or nothing | Error |

A container always chooses a contract member's binding in advance, even when
the contract's current code calls none of its roles. A contract is allowed to
start calling its roles at any time, so a change inside a contract body never
breaks a container.

"Used as is" needs no word. Dropping a type's roles cannot produce wrong
behavior, because the type never uses them, and adding a role to a library
type then breaks no container that did not ask to enforce it.

#### What the two bindings cost

The binding decides how a contract's own code reaches the container's
fulfillments:

- **`static`**: the contract's code is processed again for each container and
  calls the container's fulfillments directly. The cost is duplicated code.
- **`dynamic`**: the contract's code is compiled once and shared. Each call to
  a role goes through a dispatcher, one for each pair of container type and
  contract. The cost is an indirect call on every role use.

The same two costs apply when a contract is passed to a function; see
[passing a contract](#passing-a-contract-to-a-function).

#### Fulfilling a role

A declaration fulfills a role by writing `fulfill` and naming what it fulfills.
There is no implicit matching by name.

```zax
// Illustrative only
Dialog :: type {
  window fulfill : WindowParts               // roles: onClose, title
  log fulfill : LogParts                     // roles: title

  onClose final fulfill window : ()() = { }        // short form: the name equals the role
  heading fulfill window.title : String            // long form: a different name
  status fulfill log.title : String
}

Service :: type {
  primary fulfill : StartParts               // role: start
  backup fulfill : StartParts                // role: start

  start final fulfill primary, backup : ()() = { }   // one declaration fulfills both roles
}
```

- **Short form:** `onClose fulfill window` fulfills `window.onClose`, because
  the declaration's name is the role's name.
- **Long form:** `heading fulfill window.title` names the role's full path.
- **A list** fulfills several compatible roles with one declaration.

Implicit matching was rejected because it changes silently. If a library adds
a role `title`, an unrelated existing `title` member would quietly become its
fulfillment, and a lint warning that appears on one build could easily be
missed. With an explicit `fulfill`, adding a role produces an ordinary
"unfulfilled role" error until someone writes a fulfillment.

A path after `fulfill` names either a role or an activated member. A role and
a member cannot share a name in one type, so the last segment of the path
decides which form it is.

#### `fulfill` is written last

`fulfill` is the last word before `:`. The token after it tells a reader which
job it does:

```zax
// Illustrative only
window private fulfill : WindowParts             // followed by ':': this member activates roles
onClose final fulfill window : ()() = { }        // followed by a path: this declaration fulfills a role
naming own static fulfill : Labelled             // publishes names, binds statically, activates
```

Writing `fulfill` before other words would make `onClose fulfill final : ...`
ambiguous, because Zax keywords are contextual and `final` could be a member
name.

#### Nested roles always activate

When a fulfilled role's type itself declares roles, fulfilling the role
activates those roles too. The container must fulfill them; it cannot use that
value as is.

```zax
// Illustrative only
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
  frame fulfill window : FrameParts              // fulfills window.frame; activates FrameParts
  onResize final fulfill frame : ()() = { }      // path through Dialog's own member
  onClose final fulfill window : ()() = { }
}
```

When the nested role's type is a contract, the container also chooses its
binding: `frame static fulfill window : FrameContract`.

#### Routing a value role activates in the router

A value role can be fulfilled by routing to a stored place inside another
member. If that place's type declares roles and was used as is where it is
stored, the routing container fulfills them:

```zax
// Illustrative only
Buffer :: type {
  bytes : Byte[256]
  onFull abstract : ()()
}

PipelineParts :: type {
  buffer abstract : Buffer
  flush abstract : ()()
}

BufferedPipeline :: type {
  buffer : Buffer                                // used as is here
  flush final : ()() = { }
}

Pipeline :: type {
  parts fulfill : PipelineParts
  implementation : BufferedPipeline

  buffer fulfill parts via implementation.buffer
  onFull final fulfill buffer : ()() = { }       // Pipeline fulfills what BufferedPipeline never activated
  flush final fulfill parts : ()() = via implementation.flush
}
```

Depth does not matter for a type's roles, because no code inside the stored
type ever calls them.

If the routed place was already activated where it is stored, routing reuses
that activation and its fulfillments. The router does not fulfill those roles
again, so one stored value never has two answers for one role. A contract is
never used as is, so a routed contract place is always already activated and
always reused.

#### Generics inside a contract

- A contract itself may be generic, as `Comparable$(Other)` is.
- A role may not be generic. A dispatcher holds one entry per role, and a
  generic role would need a separate function for every type argument.
- A contract's own generic functions are allowed. Each instantiation calls
  roles through the same single entry or direct call.
- A role whose parameter is a contract reference must declare that reference
  `dynamic`. A container may bind the contract dynamically, and the role's
  fulfillment must then be one concrete function in the dispatcher.

```zax
// Illustrative only
Scene :: contract {
  visit$ abstract : (Node : type)()(node : Node readonly loan &)    // error: a role cannot be generic
  accept abstract : ()(visitor : Visitor readonly &)                // error: the caller would choose the binding
  acceptShared abstract : ()(visitor : Visitor readonly & dynamic)  // fine
}
```

A type's roles are never called through the type, so these restrictions apply
only to contracts.

#### Passing a contract to a function

A function can accept any value whose type activates a contract. The parameter
is always a loan: a reference or a non-owning pointer. A contract parameter
refers to the activating member's place inside the container, and role calls
reach the container's fulfillments.

The caller always writes the binding:

```zax
// Illustrative only
Circle :: type {
  radius : Float
  drawing static fulfill : Drawable
  draw final fulfill drawing : ()() readonly = { }
  label fulfill drawing : String
}

drawOne final : ()(shape : Drawable readonly &) = {
  shape.draw()
}

drawOne(myCircle as static)      // drawOne is processed for Circle: direct calls, more code
drawOne(myCircle as dynamic)     // one shared drawOne: wider reference, indirect calls
drawOne(myCircle)                // error: the caller must write static or dynamic
```

`myCircle as static` refers to the one member of `myCircle` that activates the
parameter's contract. When a type activates the same contract more than once,
the caller names the member:

```zax
// Illustrative only
Badge :: type {
  front static fulfill : Drawable
  back static fulfill : Drawable
  // ... fulfillments for front and back
}

drawOne(myBadge as static)       // error: Badge has two Drawable members; name one
drawOne(myBadge.back as static)  // fine
```

Rules:

- **Contracts only.** A type with roles cannot be passed as a contract. Its
  roles are a conformance check for its container, not something callers rely
  on.
- **Static can become dynamic, not the reverse.** Inside a static
  instantiation, the concrete type is known, so `shape` can be passed on with
  either binding. Inside the shared dynamic version, the concrete type is
  unknown, so `shape as static` is an error.
- **A caller-chooses body is checked once against the contract.** The same
  body must work when shared, so it can use only what the contract provides.
- **The member's binding and the caller's binding are separate.** A member's
  `static` or `dynamic` decides how the contract's own code reaches the
  container's fulfillments. The caller's `as static` or `as dynamic` decides
  how the called function reaches them.

#### The callee may restrict the binding

A binding written on a reference or pointer layer changes what kind of
reference it is. A dynamic reference or pointer is wider than an ordinary one,
and neither kind is interchangeable with an ordinary reference or with the
other kind. The word therefore follows the layer symbol, like pointer-layer
words such as `* unique` already do:

```zax
// Illustrative only
drawOne final : ()(shape : Drawable readonly &) = { }             // the caller chooses
paint final : ()(shape : Drawable readonly & dynamic) = { }       // dynamic only
measure final : ()(shape : Drawable readonly & static) = { }      // static only
watcher : Drawable readonly * dynamic = myCircle.drawing           // a non-owning pointer layer

paint(myCircle as dynamic)       // fine
paint(myCircle as static)        // error: paint accepts only dynamic
```

The caller still writes `as static` or `as dynamic` when the callee allows only
one, so the cost stays visible at every call.

Anything that must be one concrete function requires `& dynamic` in its
prototype: a callable value, a `varying` slot, a lambda capture, a callable
role fulfillment, and an exported function. The compiler does not infer it
from the use:

```zax
// Illustrative only
onPaint : ()(shape : Drawable readonly & dynamic) = paint    // fine
onPaint = drawOne     // error: drawOne's shape parameter must be declared dynamic to be used as a value
```

A `static` restriction does not unlock extra roles, because every contract role
works both ways. It only promises that the function never pays for dispatch.

#### Teaching the cost in one line

Static and dynamic both cost something: dynamic references and pointers are
wider and every role call is indirect, while static binding duplicates code for
each concrete type.

### Deliberate limits

- **A role cannot ask for a value used as is.** If `GalleryParts` declares
  `cover abstract : Thumbnail`, fulfilling `cover` activates `Thumbnail`'s
  roles, and the container must fulfill them even if nothing needs them. The
  workaround is a role whose type has no roles, such as an `Image`. If a real
  case appears, the fix belongs on the role declaration, because the role's
  author knows whether those roles matter.

  ```zax
  // Illustrative only
  Thumbnail :: type {
    pixels : Image
    onClick abstract : ()()
  }

  GalleryParts :: type {
    cover abstract : Thumbnail
  }

  Gallery :: type {
    gallery fulfill : GalleryParts
    cover fulfill gallery : Thumbnail
    onClick final fulfill cover : ()() = { }   // required, though Gallery never needs it
  }
  ```

- **A dynamic reference never becomes static.** Recovering the concrete type
  would need reflection and an unsafe cast, which is not a contract feature.
- **Types with roles are never contract parameters.** Only declared contracts
  can be passed with `as static` or `as dynamic`.

### Decided after review

These items were open in the first version of this record and were aligned
with the maintainer on 2026-11-30. Each keeps its example so promotion can
teach it. The O numbers are kept so earlier discussion can be traced.

#### O1. A type satisfies a contract when it has exactly one activation

Generic code over many values of one type works with those values as their
own type. An array of `Circle` holds `Circle` values, and inside `drawAll`,
`shape` is a `Circle` whose names are `Circle`'s own. The contract's names
apply only to the reference produced by `shape as static` or
`shape as dynamic`. A contract never adds its names to the satisfying type.

```zax
// Illustrative only
drawAll$ final : (Shape : Drawable)()(shapes : Shape[] readonly &) = {
  each shape : from shapes {
    drawOne(shape as static)        // the contract is reached only through a contract reference
  }
}

drawAll(myCircles)      // fine: Circle has exactly one Drawable activation
drawAll(myBadges)       // error at selection: Badge has two Drawable activations
```

- `Shape satisfies Drawable`, and the short form `Shape : Drawable`, is true
  when `Shape` has exactly one activation of `Drawable`. A `true` answer
  therefore guarantees that `shape as static` works, so a passing constraint
  never turns into an ambiguity error inside the body.
- Generic code reaches a contract only through a contract reference, never by
  calling a role by name on the value. A fulfillment may have another name
  (`paint fulfill drawing.draw`).
- A type with two activations is still usable by naming a member at the call.

**Nested activations count.** An activation inside an activated contract
member counts as an activation of the containing type. This is what makes
"`FancyDrawable` contains `Drawable`" mean that a type with a `FancyDrawable`
member satisfies `Drawable`.

```zax
// Illustrative only
Circle :: type {
  fancy static fulfill : FancyDrawable       // contains a Drawable member named drawing
  // ...
}

Sketch :: type {
  drawing static fulfill : Drawable
  fancy static fulfill : FancyDrawable       // a second Drawable, nested
  // ...
}

drawOne(myCircle as static)                  // fine: the one Drawable is fancy.drawing
drawOne(mySketch as static)                  // error: two Drawable activations; name one
drawOne(mySketch.fancy.drawing as static)    // fine
```

`Sketch` satisfies `FancyDrawable` but not `Drawable`, because it has two
`Drawable` activations.

#### O2. Containment ranks through the existing term rule

A `satisfies C` term also contributes the terms of every contract that `C`
contains, transitively. Containment is declared (O3), so the answer stays
decidable. The existing rule then applies unchanged: a declaration wins when
it has every term the other has, plus at least one more.

```zax
// Illustrative only
// ReallyFancy contains FancyDrawable; FancyDrawable contains Drawable;
// AltFancy contains Drawable
render$ final : (Shape : Drawable)()(shape : Shape readonly loan &) = { }       // terms: Drawable
render$ final : (Shape : FancyDrawable)()(shape : Shape readonly loan &) = { }  // terms: FancyDrawable, Drawable
render$ final : (Shape : ReallyFancy)()(shape : Shape readonly loan &) = { }    // terms: ReallyFancy, FancyDrawable, Drawable
render$ final : (Shape : AltFancy)()(shape : Shape readonly loan &) = { }       // terms: AltFancy, Drawable
```

- Along a straight line of containment, the most specific wins: `ReallyFancy`
  beats `FancyDrawable`, which beats `Drawable`.
- Two contracts that each contain `Drawable` but not each other are ambiguous:
  `FancyDrawable` against `AltFancy`.
- Other terms combine as before. `(Shape : FancyDrawable)` against
  `(Shape : Drawable) requires isSmall(Shape)` compares {FancyDrawable,
  Drawable} with {Drawable, isSmall}, and neither contains the other, so the
  use is ambiguous.
- Ranking compares only viable candidates. In the `Sketch` case above, the
  `Drawable` candidate is not viable, so it does not compete.
- A programmer can still separate candidates with a negated term such as
  `requires !(Shape satisfies FancyDrawable)`, but containment should make
  that rarely necessary.

A generic constrained with `satisfies` is still checked once per
instantiation, as generics are today. Only a function whose contract
parameter lets the caller choose the binding is checked once against the
contract.

#### O3. A contract inside a contract

A contract may activate another contract as a member. That member takes the
binding of the member that activates the outer contract, so the contract's
author writes no binding word. The containing contract must deal with every
role of the contained one: with its own body, or with a role of its own that
fulfills the contained role and passes the requirement outward.

```zax
// Illustrative only
Undoable :: contract {
  history : Step[16]
  undo final : ()() = { _.revert(_.history[0]) }
  revert abstract : ()(step : Step readonly loan &)
}

Document :: contract {
  undoing fulfill : Undoable                                        // binding comes from the outer member
  revert abstract fulfill undoing : ()(step : Step readonly loan &) // Editor must supply revert
  save abstract : ()()
}

Editor :: type {
  doc static fulfill : Document                                     // undoing is static too
  revert final fulfill doc : ()(step : Step readonly loan &) = { }
  save final fulfill doc : ()() = { }
}
```

A reader of `Document` sees every obligation that `Editor` takes on. A
contract that contains another this way is how containment is declared for
O1 and O2.

#### O4. A contract's constructor and destructor cannot use roles

A contract's stored members are part of the container's layout, so they are
constructed and destroyed with the container's other members, under the
existing whole-member construction rules. A contract may declare `+++` and
`---` for its own members. Neither may use a role, because the container's
fulfillment could read container members that are not yet constructed, or
are already destroyed.

```zax
// Illustrative only
Labelled :: contract {
  label : String

  +++ final : ()() = {
    _.label = "untitled"         // fine: the contract's own member
    _.validate(_.label)          // error: a role cannot be used during construction
  }

  validate abstract : (result : Boolean)(name : String) readonly
}
```

A contract that needs the container's help during setup provides a function
that the container calls from its own constructor. C++ has the same rule for
pure virtual functions during base construction, for the same reason.

#### O5. Hook points stay a separate activation on types

Hook points invert the usual direction: partials fulfill the roles, and the
container calls them, running every fulfillment. They keep `partial` as their
own activation word, written in the activation position (O7). A hook carrier
must be a type. A contract cannot be a hook carrier, because its own code
could call roles that zero or several partials fulfill.

Partial fulfillments use the new `fulfill` placement and the short form:

```zax
// Illustrative only
MyCatalogHooks :: type {
  changed : Boolean = false
  assign abstract : ()(rhs : MyCatalog readonly loan &) writable
}

MyCatalog :: type seal open storage {
  hooks partial : MyCatalogHooks
  // ...
}

MyTagging :: partial MyCatalog {
  assign private final fulfill hooks : ()(rhs : MyCatalog readonly loan &) writable = {
    _.hooks.changed = true
  }
}
```

**Stored members in a hook carrier are allowed, and this must be stated
explicitly rather than left implied.** The carrier is an ordinary type stored
once as a member of the container, and its stored members follow ordinary
visibility. Partials do not get their own copies. One possible use is state
that several partials share, such as the `changed` flag above. That is an
illustration, not the expected or the best pattern. Hook carriers keep their
existing rule against value roles.

#### O6. `own` publishes what a member supplies, never its roles

```zax
// Illustrative only
Account :: type {
  naming own static fulfill : Labelled       // supplied: label, rename; role: validate
  validate final fulfill naming : (result : Boolean)(name : String) readonly = { }
}

myAccount.rename("x")      // published from naming
myAccount.label            // published from naming
```

`own` publishes a member's supplied members, one level, under the existing
collision rules. Roles are never published. A role's fulfillment is already a
declaration of the container, so publishing the role's name would collide with
that fulfillment.

#### `own private` hides the path and still publishes

This reverses the current composition rule that a published name can never be
more visible than the path it abbreviates. Activation has moved from `own` to
`fulfill`, so the old rule's main use, activating the roles of a private
carrier, no longer exists. The new rule also fills a gap: a container can now
present members as its own while hiding how it is built.

```zax
// Illustrative only
Engine :: type {
  rpm : Integer
  start final : ()() = { }
  calibration private : Integer
}

Car :: type {
  engine own private : Engine
}

myCar.rpm            // fine: rpm is published, with Engine's own visibility for it
myCar.start()        // fine
myCar.engine.rpm     // error: the path through engine is private
myCar.calibration    // error: a private member of Engine is never published
```

- `private` on an `own` member hides only the path through that member.
- A published name takes the visibility of the inner member it names.
- A private member of the contained type is still never published. That part
  of the current rule stays.
- `own`, `expose`, and `via` still grant no access to private members.

#### O7. One enforced order for declaration words

On the declaration-name side, the words appear in this order:

1. composition words: `own preferred expose`;
2. visibility: `private`;
3. role form: `abstract optional relaxed`;
4. place replacement: `final` or `varying`;
5. `unsafe pliable` or `unpliable`;
6. binding: `static` or `dynamic`;
7. activation, last: `fulfill`, with its path when fulfilling a role, or
   `partial` for a hook point;
8. the declaration colon.

```zax
// Illustrative only
naming own private static fulfill : Labelled
assign private final fulfill hooks : ()(rhs : MyCatalog readonly loan &) writable = { }
revert abstract fulfill undoing : ()(step : Step readonly loan &)
hooks private partial : MyCatalogHooks
naming private own static fulfill : Labelled     // error: own comes before private
```

The compiler rejects words out of order, as the principle "One enforced order
for lists of modifiers and clauses" requires. A formatter may fix the order,
but no compiler is required to fix it.

On the type-use side, `dynamic` and `static` follow a reference or pointer
layer symbol, as pointer-layer words such as `* unique` already do. A
reference layer carrying a word is new.

#### O8. A dynamic member needs no stored dispatcher

A `dynamic` contract member adds no per-instance storage. Every way into a
contract's shared code already knows the dispatcher:

- the container calls the code, and the container knows its own type;
- a static contract reference is used only in code processed for a known
  type; or
- a dynamic contract reference or pointer carries the dispatcher.

```zax
// Illustrative only
Ledger :: type {
  naming dynamic fulfill : Labelled
  validate final fulfill naming : (result : Boolean)(name : String) readonly = { }
}

myLedger.naming.rename("x")           // the container's type is known: the dispatcher is passed in
relabel(myLedger as dynamic)          // the dynamic reference carries the dispatcher
```

Two rules make this true, and both are aligned:

1. **Every contract reference or pointer states its binding,** except a
   parameter that lets the caller choose, where the caller writes the binding.

   ```zax
   // Illustrative only
   ref : Labelled readonly & = myLedger.naming              // error: write static or dynamic
   ref : Labelled readonly & dynamic = myLedger.naming as dynamic   // fine
   ```

2. **A `static` reference or pointer exists only where the concrete type is
   known:** a parameter or local in code processed for that type. Keeping a
   contract reference in a member of an ordinary type requires `dynamic`.

   ```zax
   // Illustrative only
   Painter :: type {
     target : Drawable readonly * static        // error: no concrete type is known here
     shared : Drawable readonly * dynamic       // fine: carries the dispatcher
   }
   ```

Cost to teach: taking a supplied function of a `dynamic` member as a bound
callable value, such as `callback := myLedger.naming.rename`, makes that
callable value carry the dispatcher as well as the receiver, so it is wider.
This is the same cost a dynamic reference has, and it is why the binding is
written on the reference itself.

A reference to a type with roles never needs a dispatcher, because its roles
cannot be called through it.

#### O9. Overloads that accept different contracts: name the member

```zax
// Illustrative only
drawTwice final : ()(shape : Drawable readonly & dynamic) = { }
drawTwice final : ()(shape : Printable readonly & dynamic) = { }

drawTwice(myCircle as dynamic)              // ambiguous if Circle activates both contracts
drawTwice(myCircle.drawing as dynamic)      // fine: the member identifies one contract activation
```

The member path already identifies exactly one activation, so no syntax for
naming the contract at the call is needed.

#### O10. Returning a contract reference

```zax
// Illustrative only
pick final : (result : Drawable readonly & dynamic)(
  first : Drawable readonly & dynamic,
  second : Drawable readonly & dynamic
) = {
  return first
}
```

A contract reference may be a loan result under the existing result-origin
rules for references. A `& static` result is allowed only where the function
is itself processed for a known type.

#### O11. The activating member's visibility decides who can pass the contract

```zax
// Illustrative only
Circle :: type {
  drawing private static fulfill : Drawable
  draw private final fulfill drawing : ()() readonly = { }
}

drawOne(myCircle as static)     // error outside Circle: drawing is private
```

- Outside `Circle`, a contract reference to `drawing` cannot be formed,
  because `drawing` is private.
- A fulfillment chooses its own visibility. If `drawing` were public and
  `draw` private, callers could reach `draw` through the contract but could
  not call `myCircle.draw()` directly. A type can use this to require that a
  behavior is used only through its contract.

#### O12. A caller-chooses function is not a value for one concrete type

```zax
// Illustrative only
drawOne final : ()(shape : Drawable readonly &) = { }

onCirclePaint : ()(circle : Circle readonly &) = drawOne    // error in the first version
```

Converting automatically would need a binding choice that nobody wrote:
`static` or `dynamic`. A programmer declares the function `dynamic`, or writes
a small wrapper that takes a `Circle` and calls `drawOne(circle as static)`.

#### O13. What the dynamic follow-on keeps

The reference form, the caller-written coercion, which roles can be
dispatched, and the qualifiers on the reference are now designed here. The
raw dynamic input keeps only:

- dispatcher internals that are not visible to programmers;
- recovering a concrete type from a dynamic reference, which is a reflection
  question; and
- any further restrictions found while implementing dispatch.

### Open decisions

None are open at the moment. New questions will be added here, each with
examples, options, costs, and a recommendation.

### Consequences for promotion

These are not decisions. They record what promotion must change so that
nothing is lost.

- **A contracts owner.** Contract declaration, activation, fulfillment,
  bindings, contract parameters, and costs form one concept. A new
  `language/` owner is likely.
- **Composition:**
  - `own` no longer activates roles;
  - `contract own : WindowContract` examples become `window fulfill :
    WindowParts`;
  - `fulfill` moves to the end of the words;
  - add the short and long fulfillment forms;
  - add nested and routed activation;
  - `outer` in role prototypes is unchanged;
  - "Visibility follows the complete physical path" changes: `own private`
    hides only the path, and a published name takes the inner member's
    visibility (see "`own private` hides the path and still publishes");
  - `own` publishes supplied members only, never roles (O6);
  - the formatting section's open reference to "the wider declaration
    grammar" resolves to the O7 order;
  - update the boundaries list, which currently says no whole-type contract
    exists.
- **Declarations and bindings:**
  - the canonical word order for `fulfill` and binding words;
  - reference layers can carry a word after `&`, which no current reference
    layer does.
- **Qualifiers:** extend "Canonical ordering" with the O7 order. Its
  sentence calling canonical ordering "a formatting rule, not semantic
  precedence" conflicts with the principle "One enforced order for lists of
  modifiers and clauses" today. Promotion makes it agree with the principle:
  the compiler rejects out-of-order words, and a formatter may fix them.
- **Partials:** fulfillment examples move to the new word order and short form;
  hook points follow O5, including an explicit statement that stored members
  in a hook carrier are allowed.
- **Generics:** contract terms in the short form and `requires`, per O1, and
  containment-expanded terms in "Which declaration wins", per O2.
- **Function invocation:** `as static` and `as dynamic` at the call, naming a
  member, the callee restriction, and callable values requiring `dynamic`.
- **Lifetimes, transfer stances, and pointers:** contract references and
  pointers are loans only; a reference can be copied, its contents never; no
  owning pointer to a contract.
- **Structural shapes:** the fifth question, conformance, now has an owner to
  link.
- **Terms:**
  - "contract", "activate", and "static and dynamic binding";
  - avoid confusion with prose uses such as "dynamic allocation", "static
    analysis", "static type", "language contract", and "callable contract".
- **Example naming:** the conventional `contract` member name and
  `...Contract` type names in composition, declarations and bindings, and
  partials examples are renamed.
- **Raw inputs:**
  - in `project/raw/dynamic-contract-values.md`, `Drawable dynamic readonly &`
    becomes `Drawable readonly & dynamic`, and most questions are answered,
    per O13;
  - the "Whole-type abstract-contract pressure" section of
    `project/raw/type-parameters-and-generics.md` should retire. Promotion
    must confirm each of its questions has an answer: matching is explicit
    fulfillment; compatibility of names, qualifiers, stances, and labels
    follows composition's fulfillment rules; ranking is O2; body checking is
    O2's last paragraph; for evolution, a change inside a contract body
    breaks no container, while adding a required role still breaks
    containers, as it does in composition today.

### Frame note

The fixed initiating input set two boundaries that this discussion went past,
at the maintainer's direction:

- "Member-level `abstract` roles keep their current meaning." Roles still mean
  what they meant, but how they are activated changed: `own` no longer
  activates, `fulfill` activates, and fulfillment syntax gained a short form
  and a new word order.
- "This item ... does not design dynamic dispatch, dispatcher layout, or its
  coercion syntax." The coercion (`as dynamic`), the reference form
  (`& dynamic`), and which roles can be dispatched are now designed here,
  because passing a contract to a function needed them. Dispatcher layout
  remains undesigned, and no ABI is promised.

The concern itself, whole-type contracts, is unchanged, so this record stays
the right place for the work.

### Superseded

The initial reconstruction (2026-11-28) proposed `Circle :: type satisfies
Drawable { ... }`, contracts holding only roles, satisfaction by name inside a
`satisfies` clause, and `own` as the way roles are activated. Discussion
replaced all of it with the model above. Git history holds the earlier text.

## Dispositions and promotion dry run

### Dry run 1 (2026-11-30): FAIL

The aligned findings have a coherent owner structure, and almost every change
is mechanical. The run fails on four questions found while mapping the
findings into current owners. Each needs maintainer alignment before
promotion. They are listed first, with examples and a recommendation. The
ownership map, change set, and teaching plan below assume the recommendations
and need only small edits if a different answer is chosen.

#### F1. "Binding" is already a Zax term

The record calls the `static` and `dynamic` choice a "binding". Current owners
already use that word for three other things:

- **binding**: a source name associated with a declaration (terms, "Binding");
- **callable binding kind**: the mode installed in receiver-capable storage,
  such as unbound, borrowed bound, or strong (terms);
- **reference binding**: attaching a reference to a place (terms).

A sentence such as "the member's binding is static" would collide with all
three, and "a dynamic binding" could be read as a binding kind.

```zax
// Illustrative only
naming static fulfill : Labelled       // "static binding"? or "static dispatch"?
shape : Drawable readonly & dynamic     // "a dynamic binding"? or "a dynamic-dispatch reference"?
```

- **"Dispatch": static dispatch and dynamic dispatch.** These are widely
  understood, and "dispatch" is not yet a Zax term. Current owners already say
  "no implicit dynamic dispatch", which stays true: dynamic dispatch is now
  always written.
- **Keep "binding" and qualify it every time** ("contract binding"). Cost: a
  fourth meaning of a word readers already have to keep apart.

Only the teaching term changes. The source words stay `static` and `dynamic`.

**Recommendation:** "dispatch". A contract member and a contract reference
each have static or dynamic dispatch, and the caller "chooses the dispatch"
with `as static` or `as dynamic`.

#### F2. Can a private activation satisfy a contract?

O11 says the activating member's visibility decides who may form a contract
reference. O1 says `satisfies` counts activations. Together they leave a gap:

```zax
// Illustrative only
Circle :: type {
  drawing private static fulfill : Drawable
  // ...
}

drawAll(myCircles)    // outside Circle: does Circle satisfy Drawable?
```

A `requires` result is evaluated once for each argument set and reused
everywhere, so the answer cannot depend on where the question is asked.

- **Private activations count.** `drawAll$(Circle)` is selected, and then
  `shape as static` inside its body fails, because `drawAll$` cannot see
  `drawing`. That is an error inside a generic body, which O1 exists to
  prevent.
- **Only activations reachable everywhere the type is count.** An activation
  counts for `satisfies` when no member on its path, including an enclosing
  contract member for a nested activation, is private. Code that can see a
  private activation still uses it by naming the member.

**Recommendation:** only non-private activation paths count. "Circle
satisfies Drawable" then means "anyone can pass a Circle as a Drawable".

#### F3. Can a partial add an activation or a fulfillment?

Partials can add stored members to a type, from its own module or through an
import injection, and the storage exists in every instance. A partial could
therefore try to make an existing type satisfy a contract after the fact:

```zax
// Illustrative only
MyDrawing :: partial Library.MyCatalog {
  drawing static fulfill : Drawable                 // adds an activation to a type the partial does not own
  draw final fulfill drawing : ()() readonly = { }
  label fulfill drawing : String
}
```

This is "retroactive conformance", which some languages treat as a major
feature. It also raises questions that this item has not discussed. A
partial's names are invisible without a grant, so under F2 its activation
could not count for `satisfies`. Whether a partial may fulfill roles of the
type's own activations has not been decided either: today, partials fulfill
only hook roles.

- **Defer: in the first version, a partial cannot declare an activating
  member or fulfill a role of the type's activations.** Partials keep
  fulfilling hook roles only. Cost: no retroactive conformance yet. The
  workaround is an identity type of your own that activates the contract.
- **Allow it now under the existing `seal` rules,** with partial activations
  never counting for `satisfies` and reachable only by naming the member where
  the partial is granted. Cost: a subtle rule, designed without a use case in
  front of us.

**Recommendation:** defer. Record retroactive conformance as a raw input with
the example above, and name the pressure that reopens it: a library type that
callers need to pass as a contract its author did not activate.

#### F4. A contract is never the destination of a compatibility view or cast

A contract cannot exist without its container. Structural compatibility could
create one without a container:

```zax
// Illustrative only
myLabel : SomeLabelRecord = [{ .label = "x" }]
view : Labelled readonly & = myLabel as shape Labelled     // error: a contract cannot be a destination
asType := myAccount.naming as layout SomeLabelRecord       // allowed only under the ordinary posture rules
```

This follows from "a contract never exists on its own", but no current or
aligned text states it:

- a contract type is never the destination of a protected compatibility
  conversion, a posture-based conversion, or a same-storage view;
- `unsafe cast` to a contract type is an error. Making it allowed would need
  its own design.

Viewing a contract member's storage as an ordinary complete type stays under
the ordinary posture rules, which the container's author controls.

A related case is captured, not decided. `shape outer cast Circle.drawing` on a
dynamic contract reference would recover the concrete type. That belongs with
the deferred question of recovering a concrete type from a dynamic reference
(O13). Until then, `outer cast` from a contract reference is an error.

**Recommendation:** adopt both rules as stated.

### Ownership map

| Concern | Lasting owner |
| --- | --- |
| Contract declaration, type versus contract, `_` in contract code, contract construction rules, activation forms, static and dynamic dispatch and their costs, contract references and pointers, `as static` and `as dynamic`, callee restriction, callable values, `satisfies` and containment, nested and routed activation, visibility, deliberate limits | New `language/contracts.md` |
| Roles on types, `fulfill` placement and short form, `own` as name publication only, the reversed `own private` rule, routed value fulfillment | `language/composition.md` |
| Hook points as a separate activation, carriers are types, stored members in carriers, partial fulfillment syntax, F3 restriction | `language/partials.md` |
| `Shape : Contract`, `requires ... satisfies`, containment-expanded terms | `language/generics.md` |
| Declaration word order | `language/qualifiers.md` "Canonical ordering"; `declarations-and-bindings.md` routes to it |
| Contract parameters in calls, the caller's dispatch choice, member-path selection | `language/function-invocation.md` (contracts owner teaches the concept) |
| `as static` and `as dynamic` as language-owned `as` forms | `language/casting.md` table and `language/operator-catalog.md` protected forms |
| Loans only, reference copy versus contents, results | `language/lifetimes-and-references.md`; `language/pointers-and-arenas.md` for `* dynamic` and no owning pointers |
| F4 destination rule | `language/structural-shapes-and-compatibility.md` |
| Terms | `language/terms.md` |
| Dispatcher internals, concrete-type recovery including `outer cast` from a contract reference | `project/raw/dynamic-contract-values.md` (shrunk) |
| Retroactive conformance (F3) | New section in `project/raw/dynamic-contract-values.md`, renamed in its title to cover contract follow-ons, or a new raw file if the maintainer prefers |
| Reflection of contracts, activations, and dispatch | `project/raw/reflection.md` |

### Files affected

New:

- `language/contracts.md`

Current owners:

- `language/composition.md`: the abstract-roles section is rewritten around
  types with roles, `fulfill`, the short form, nested and routed activation;
  every `contract own : ...Contract` example migrates; "Visibility follows the
  complete physical path" is reversed for `own private`; "Formatting" points to
  the qualifiers order; "Source stability" and "Boundaries and maturity" are
  updated, including removing "a general interface, trait, concept" and "a
  whole-type `abstract` contract" from what it does not establish.
- `language/partials.md`: hook-point prose stops calling the carrier "a
  contract"; examples use the new `fulfill` order and short form; stored
  members in carriers are explicitly allowed; F3's restriction is stated.
- `language/declarations-and-bindings.md`: "Composition-facing member
  declarations" examples migrate; reference layers may carry a word after
  `&`.
- `language/qualifiers.md`: "Relaxed abstract-role matching" example
  migrates; "Canonical ordering" gains the O7 order and agrees with the
  enforced-order principle.
- `language/generics.md`: "The short form", "`requires` clauses", and "Which
  declaration wins" gain contract terms and containment.
- `language/function-invocation.md`: contract parameters, `as static`,
  `as dynamic`, member selection, callable values.
- `language/casting.md`: a row in "Which operation do I want?" and the list of
  language-owned `as` forms.
- `language/operator-catalog.md`: `as static` and `as dynamic` as protected
  forms.
- `language/lifetimes-and-references.md` and `language/pointers-and-arenas.md`:
  contract references and pointers are loans or non-owning; `* dynamic`.
- `language/structural-shapes-and-compatibility.md`: "Five questions" points
  conformance to contracts and keeps "no implicit dispatch"; F4 rule;
  "Boundaries and future pressure".
- `language/construction-and-destruction.md`: the sentence routing operation
  requirements to abstract roles also mentions contracts; a contract's `+++`
  and `---` cannot use roles (contracts owner teaches it; this is a pointer).
- `language/type-definitions.md`: route to the contract declaration.
- `language/terms.md`: new entries for contract, activation, fulfill short
  form, and static and dynamic dispatch; "Hook point" stops saying "contract
  of abstract roles"; "Published member path" mentions `own private`.
- `language/vision.md` (composition route, line 95) and `index.md` (owner
  lists): add the contracts owner.

Legacy:

- `faq.md`, "Are virtual functions supported?": keep the answer that virtual
  functions are not a first-class concept, and point to contracts for
  explicit dynamic dispatch.

Raw:

- `project/raw/dynamic-contract-values.md`: keeps only O13's remainder, the
  `outer cast` capture from F4, and F3 retroactive conformance; examples move
  to the new syntax.
- `project/raw/type-parameters-and-generics.md`: "Whole-type abstract-contract
  pressure" retires; its activation list stops mentioning whole-type contracts.
- `project/raw/mutability-indexed-type-families.md`: the
  `readable own : ReadableContract` examples migrate to `readable fulfill`.
- `project/raw/reflection.md`: add contracts, activations, and dispatch as
  reflection questions.
- `project/raw/callable-selection.md`: the composition mention stays accurate;
  check only.
- `project/raw/README.md`: update the two index rows.

Not affected: `project/README.md` changes at closure, not promotion. The
teaching-debt log has no entries in the rewritten sections.

### Structure proposal

- Add one owner, `language/contracts.md`. Readers would otherwise rebuild
  contracts from composition, generics, function invocation, and casting.
  Composition keeps roles on types, because those are a composition
  conformance check.
- No directory changes. Routers gain one entry each.
- Focused reading reaches the contracts owner from composition's
  abstract-roles section, generics' constraints, and casting's table.
- Raw material stays out of ordinary reading: the dynamic contract raw input
  is reachable only from the raw index.
- No file moves. The raw generics file stays, minus one section.

### Teaching plan

- **Contracts (new).** Readers arrive wanting one function for many types, or
  coming from composition. They know types, members, and `fulfill`. What
  changes: a contract is an incomplete type whose code uses its roles, a
  member activates it with a dispatch choice, and callers pass it as
  `as static` or `as dynamic`. Likely wrong guesses: declaring `x : Labelled`,
  expecting `satisfies` on the type definition, expecting contract names on the
  value, expecting a default dispatch. Order: one-function-many-types example,
  then contract versus type, activation, fulfillment, passing, costs, then
  generics, containment, nested and routed activation, and limits.
- **Composition, roles.** Readers know `own`. What changes: `own` only
  publishes, and `fulfill` activates. Likely wrong guess: `own` still
  activates. Lead with `window fulfill : WindowParts`, then the short form.
- **Composition, visibility.** What changes: `own private` hides the path and
  still publishes. Likely wrong guess: the old meaning. Lead with the `Car`
  example.
- **Partials, hooks.** What changes: syntax only, plus the stored-member
  allowance and the F3 restriction. Likely wrong guess: a carrier can be a
  contract.
- **Generics.** What changes: a contract name in the short form, and
  containment in ranking. Likely wrong guess: `shape.draw()` works inside the
  body.
- **Function invocation, casting, and the operator catalog.** What changes:
  two new `as` forms. Likely wrong guess: omitting the dispatch choice.
- **Qualifiers.** What changes: the order list grows and is enforced. Likely
  wrong guess: any order is accepted.
- **Structural shapes.** What changes: one rule (F4) and a route. Likely wrong
  guess: a shape-compatible record can be viewed as a contract.

### Next step after dry run 1

Align F1 to F4. Then rerun the dry run, which should pass if the
recommendations are taken, and wait for separate promotion authorization.

### Dispositions of F1 to F4 (aligned 2026-11-30)

**F1. Teach "static dispatch" and "dynamic dispatch".** The source words stay
`static` and `dynamic`. Where this record says "binding" for that choice,
promotion writes "dispatch": a contract member and a contract reference each
have static or dynamic dispatch, and the caller chooses the dispatch with
`as static` or `as dynamic`. "No implicit dynamic dispatch" stays true in
current owners.

**F2. Only activations visible everywhere count.** An activation counts for
`satisfies`, and for the `x as static` shorthand, only when no member on its
path is private, including an enclosing contract member for a nested
activation. Code that can see a private activation uses it by naming the
member. "Circle satisfies Drawable" means anyone can pass a `Circle` as a
`Drawable`.

**F3. A partial may add an activation, but it never counts for `satisfies`.**

1. A partial may declare an activating member and fulfill that member's roles,
   under the existing `seal` rules: storage open for the member, and callable
   open where the fulfillments need it.
2. A partial's activation never counts for `satisfies`, and the `x as static`
   shorthand never finds it. A generic's `requires` is evaluated once, in the
   generic's own context, and reused everywhere, so it cannot depend on which
   partials a module has granted. This is the same rule as F2.
3. Where the partial is granted, the programmer names the member.
4. A partial may fulfill roles only of activations it declares itself, and
   hook roles. It cannot fulfill roles of an activation the type itself
   declares, because a type must be complete in its own module.

```zax
// Illustrative only
MyDrawing :: partial Library.MyCatalog {
  drawing static fulfill : Drawable
  draw final fulfill drawing : ()() readonly = { }
  label fulfill drawing : String
}

// with MyDrawing granted here
drawOne(myCatalog.drawing as static)   // fine: static dispatch, processed for MyCatalog
drawOne(myCatalog as static)           // error: the shorthand uses only activations visible everywhere;
                                       // a partial's activation is visible only where granted, so name the member
drawAll(myCatalogs)                    // error: MyCatalog does not satisfy Drawable;
                                       // a partial's activation does not count, because satisfies must not depend on grants

// without the grant
drawOne(myCatalog.drawing as static)   // error: drawing is not visible here
```

The diagnostics should say why, as the comments do. What a programmer still
gets, wherever the partial is granted, is static or dynamic dispatch for the
type. What they cannot get is generic code over many values that relies on
`satisfies`.

**F4. A contract is never a destination of a compatibility view or cast.**

- A contract type is never the destination of a protected compatibility
  conversion, a posture-based conversion, or a same-storage view.
- `unsafe cast` to a contract type is an error.
- `outer cast` from a contract reference or pointer is an error.

Viewing a contract member's storage as an ordinary complete type stays under
the ordinary posture rules, which the container's author controls.

### Captures for raw destinations

These are possibilities the maintainer asked to preserve. None is a decision.
Each goes to the raw destination named in dry run 2.

#### Splitting a type's own implementation across partials

A type author may want to split a large type into segments, so that not every
fulfillment lives in one giant definition. F3 rule 4 prevents a partial from
fulfilling roles of the type's own activations. Partials in the type's own
module are included automatically, so a future design could relax rule 4 for
them.

```zax
// Illustrative only; rejected under the current rule
MyEditor :: type {
  doc static fulfill : Document
}

MyEditorSaving :: partial MyEditor {        // same module as MyEditor
  save final fulfill doc : ()() = { }       // error today: fulfills a role of MyEditor's own activation
}
```

Other designs might serve the same goal better, so the concern is the goal
(splitting a type's implementation), not this mechanism. Pressure that
reopens it: a type whose fulfillments are large enough that one definition
becomes hard to read or maintain.

#### Retroactive satisfaction that counts for `satisfies`

F3 lets a partial add an activation that never counts for `satisfies`. Making
it count needs the answer to be the same everywhere. One possibility, raised
by the maintainer and not endorsed as the right approach: a type names, up
front, the partials it expects, and the type is not complete until those
partials are resolved. Every use then sees the same type, so `satisfies` has
one answer.

```zax
// Illustrative only; the clause naming expected partials is invented
MyCatalog :: type seal open storage expects partial MyDrawing {
  // ...
}

MyDrawing :: partial MyCatalog {
  drawing static fulfill : Drawable
  // ... fulfillments
}

drawAll(myCatalogs)     // would be fine: MyCatalog is complete only with MyDrawing,
                        // so MyCatalog satisfies Drawable everywhere
```

Other possibilities include a program-wide, acknowledged exposure of the
partial, similar in spirit to `expose partial`. Pressure that reopens it: a
library type that callers need to use with a generic constrained by a
contract its author did not activate.

#### `outer cast` from a contract reference

F4 denies `outer cast` from a contract reference or pointer. Allowing it would
recover the concrete container from a contract reference, which for a dynamic
reference means going from dynamic back to static. That depends on the
tracking and exact-origin model in composition, which is complex, so it is
denied for now. A checked form and an `unsafe` form are both conceivable.

```zax
// Illustrative only
paint final : ()(shape : Drawable readonly & dynamic) = {
  circle : Circle readonly & = shape outer cast Circle.drawing          // error today
  circle : Circle readonly & = shape unsafe outer cast Circle.drawing   // a conceivable unsafe form; not designed
}
```

Pressure that reopens it: code holding a dynamic contract reference that
genuinely needs the concrete container, where passing the container
separately is impractical. This joins the deferred question of recovering a
concrete type from a dynamic reference (O13).

### Dry run 2 (2026-11-30): PASS

F1 to F4 are aligned, and every aligned finding now has one lasting owner or
a raw destination. Dry run 1's ownership map, file list, structure proposal,
and teaching plan stand, with these changes:

**Ownership map changes**

- Partials: hook points as before, plus partial activations under F3 rules 1
  to 4, including their diagnostics.
- Contracts owner: F2 and F3's counting rule (only activations visible
  everywhere count, for `satisfies` and the shorthand), F4's destination and
  cast rules, and "dispatch" as the teaching term.
- Raw: `project/raw/dynamic-contract-values.md` is renamed
  `project/raw/contract-follow-ons.md`, because after promotion most of its
  content is no longer about dynamic values. It holds:
  - the remainder from O13 (dispatcher internals and concrete-type recovery);
  - the three captures above;
  - representative examples in the new syntax.

  The renaming is part of the proposed change set and updates the raw index
  and every live link to the old path.

**File list changes**

- `language/partials.md`: in place of dry run 1's "F3's restriction is
  stated", it teaches partial activations, naming the member, the counting
  rule, and the limit on fulfilling the type's own activations.
- `language/composition.md` "Outer casting to an immediate container": add
  that a contract reference or pointer is never an `outer cast` operand.
- `language/casting.md`: `unsafe cast` to a contract type is an error.
- `language/terms.md`: "static dispatch" and "dynamic dispatch" in place of a
  "binding" entry.
- `project/raw/dynamic-contract-values.md` becomes
  `project/raw/contract-follow-ons.md`; `project/raw/README.md` updates its
  row.

**Teaching plan additions**

- Contracts owner: teach the counting rule next to private activations, with
  the reason (a generic's `requires` has one answer everywhere). Likely wrong
  guess: "I granted the partial, so `satisfies` should be true."
- Partials: likely wrong guess: a partial can finish an activation the type
  declared.

**Terminology check.** Use "dispatch", never "binding", for the static or
dynamic choice. Use "activation" for a member that takes on roles.
"Contract" stays narrow; prose such as "callable contract" and "language
contract" is reworded where it sits next to contract teaching.

PASS does not authorize promotion. Promotion needs separate discussion of
this result and explicit authorization.

### Promotion (2026-11-30)

Authorized and applied as dry run 2 describes, including the raw rename. A
cold-reader agent that had not read this record reviewed `contracts.md`, the
rewritten composition roles and visibility sections, the partials contract and
hook sections, and qualifiers' canonical ordering. Its findings were fixed in
the promoted text, except the items below.

**Needs maintainer confirmation (promoted as stated, easy to change):**

1. **`own` publishes only stored members.** Current composition publishes only
   stored instance-member names through `own`; functions need `expose`. O6's
   example showed `myAccount.rename("x")` as published by `own`. The promoted
   text uses `naming own expose static fulfill : Labelled`: `own` publishes
   `label`, `expose` makes `rename` callable, and roles are never published or
   exposed.
2. **A caller-chooses parameter can be passed on only as dynamic.** Two aligned
   statements conflicted: "a caller-chooses body is checked once against the
   contract" and "inside a static instantiation the parameter can be passed on
   either way". The promoted text keeps checking once, so inside a function
   whose parameter lets the caller choose, `shape as static` is always an
   error; a parameter declared `& static` can be passed on either way.
3. **Optional roles in a contract are not designed.** Nothing aligned says
   whether a contract may declare `abstract optional` roles, or what its code
   may do with a role no container fulfilled (hook points remove the call;
   that does not work for a role with a result). The promoted text lists this
   under "does not establish". It needs a decision or a raw capture in
   `project/raw/contract-follow-ons.md`.
4. **Smaller choices made while writing:** a dispatch word comes first after
   `*` on a pointer; "a lambda capture" was folded into "a callable value" in
   the list of functions that must declare `& dynamic`; a role whose type is a
   contract is listed as one of the places a contract may appear.

**Maintainer decisions on the items above (2026-11-30, aligned and applied):**

1. Confirmed: `own` publishes stored members, `expose` makes contract
   functions callable, and roles are never published or exposed.
2. Confirmed (a): a parameter that lets the caller choose can be passed on only
   as dynamic; `& static` parameters can be passed on either way. Generics are
   unaffected, because a generic's parameters are concrete in each
   instantiation.
3. Optional and relaxed roles in contracts, under either dispatch:
   - an optional role is called only inside a test that it is fulfilled;
     `if ... is fulfilled` works everywhere and checks the dispatcher at run
     time in shared code, which is part of dynamic dispatch's cost;
     `if compile ... is fulfilled` is valid only where the concrete type is
     known; the test reuses the hook-point spelling, which is not final;
   - a contract's own code may call a relaxed role; each container taking the
     contract on is checked to fulfill every qualification the contract's code
     uses, and the dispatcher holds entries for exactly those; outside callers
     with a dynamic reference, or a parameter that lets the caller choose,
     cannot call relaxed roles; `& static` callers can;
   - the record's earlier claim that "a change inside a contract's function
     bodies never breaks a container" overstated the aligned reasoning. The
     aligned guarantee is narrower: a contract that starts calling a role never
     forces a container to change its dispatch. Changing a contract is an
     interface change and may break containers.
4. Confirmed: a dispatch word comes first after `*`; storing a caller-chooses
   function, including in a lambda's captures, is an error; a contract role
   whose type is a contract is fulfilled by a container member that takes the
   dispatch of the containing contract's member and writes no `static` or
   `dynamic`, with no roles passed outward; a routed fulfillment whose dispatch
   differs is an error. A type's role whose type is a contract still has its
   fulfilling member write `static` or `dynamic`.

**Readability revision and review prompts (2026-12-01):**

- Applied: "take on" replaced by "fulfill" and **fulfill member**; `contracts.md`
  rewritten; composition's roles section rewritten, including the invalid
  `=` example (now `copy &` with `result self #`); "Partials keep their own
  scope" moved to a new top-level "Partials and published names"; the
  `casting.md` example removed; owning contract pointers changed from "never"
  to "not established", with a raw capture in `contract-follow-ons.md`;
  `project/review-prompt.md` created and linked from `documentation.md` and
  the project router.
- Three sentence-level reviews were run from `project/review-prompt.md` on
  the revised text. Verified systemic errors they found:
  - every reference or borrowing-pointer parameter, result, and member must
    write its stance (`transfer-stances.md`, "References that stand alone"),
    and the promoted contract text omits `loan` throughout, on contract
    references and on ordinary ones;
  - `drawAll$` uses `shapes : Shape[] readonly &` and `each ... : from`; a
    slice writes its element stance before `[]`, and direct traversal is
    `each ... : in`;
  - "Contract members" was inserted inside "Published paths and outer casts"
    in `lifetimes-and-references.md`; fixed by moving it after the outer-cast
    text.
- Decisions needed before the remaining fix pass:
  1. whether contract references and pointers write `loan` like every other
     reference (recommended, because future owning contract pointers will
     need stances), or are exempt because `loan` is their only stance;
  2. what a contract function does when called through a dynamic reference to
     a `static` fulfill member (recommended: the dispatcher's entry points at
     that container's static copy of the function).
- Remaining fix pass, after those decisions: the clear errors the reviews
  found in contracts, composition, partials, qualifiers, terms,
  declarations and bindings, function invocation, operator catalog,
  lifetimes, pointers, structural shapes, and type definitions. These are
  mostly missing exceptions in summaries elsewhere (for example "always
  writes `static` or `dynamic`"), a contradiction with structural shapes'
  "future no-storage requirement", "stored once, in the type" for hook-point
  members, calling `weak` an owning pointer, and "its visibility" listed as
  checked on a fulfillment.

**Decisions after the first reviews (2026-12-01, aligned and applied):**
contract references and pointers write `loan` like every other reference;
calling a contract's function through a dynamic reference to a `static`
fulfill member reaches that container's static copy through the dispatcher.

**Decisions on the items below (2026-12-01, aligned and applied):**

1. Words after a role's parameter list qualify the receiver, so
   `start abstract : ()() final` requires a final receiver, not a fixed
   function. A contract's callable roles must be fulfilled by `final`
   functions: a `varying` slot would need an extra indirection and might hold
   no function when called. A container that needs replaceable behavior
   fulfills the role with a private `final` function that calls a public
   `varying` slot and checks `if ?slot`. A role on a type still accepts either;
   requiring a fixed function there, and whether hook-point roles should follow
   the contract rule, are captured in `project/raw/contract-follow-ons.md`.
2. A generic contract function called through a dynamic reference runs one
   shared instantiation whose container-dependent work goes through the
   dispatcher, even for a `static` fulfill member. The maintainer noted that
   access to the contract's stored members would also go through the
   dispatcher when their offset depends on the container's layout; the
   promoted text says role uses go through the dispatcher and stored-member
   access may as well, because dynamic-reference layout is not established.

**Open after the second reviews (decided above):**

1. **What `()() final` means on a callable role.** Composition (inherited from
   the earlier text) uses `start abstract : ()() final` to require a fixed
   function, but qualifiers places receiver qualifiers after the parameter
   list, so `final` there may qualify the receiver instead. The promoted
   example keeps the earlier text's spelling; the spelling for "this callable
   role must be a fixed function" needs a decision.
2. **Generic contract functions under dynamic dispatch.** A contract's own
   functions may be generic. Through a dynamic reference, a dispatcher cannot
   hold every instantiation. Candidate: a generic contract function called
   through a dynamic reference is instantiated as shared code that reaches
   roles through the dispatcher, even when the fulfill member is `static`.

**Provisional teaching observations outside the rewritten text** (pre-existing
wording the cold reader stumbled on; candidates for the teaching-debt log at
closure):

- `composition.md` and `partials.md` call `final`/`varying` a "type-side
  stance", while `qualifiers.md` canonical ordering uses "stance" for transfer
  stances.
- `composition.md` routed-value rules say "checked outer cast" where nearby
  text says "tracked outer cast".
- The `MyCatalog` `=` example differs between `composition.md` (`result self`,
  `loan`) and `partials.md` (`result self #`, `copy`), and `#` is not explained
  in either section.
- `partials.md` hook order: "Fulfillments run in partial definition order ...
  Do not rely on either order" reads as both a guarantee and a warning.

### Closure (2026-12-01)

Dispositions of the provisional teaching observations above:

- "type-side stance" for `final` and `varying`: removed from the rewritten
  composition text; the remaining use in `partials.md` "Hooks" is logged in
  the teaching-debt log.
- "checked outer cast": removed in the composition rewrite (now "outer cast").
- The `MyCatalog` `=` example: resolved; composition now matches partials
  (`result self #`, `copy &`) and explains `#`.
- Hook order wording in `partials.md`: logged in the teaching-debt log.

Older passages flagged by the sentence-level reviews outside the rewritten
sections are logged under "Older passages found by the work-item 043 reviews".
The cross-cutting audit's canonical-order and unfinished-syntax entries were
updated. Open contract questions live in `project/raw/contract-follow-ons.md`.
The next work item is not yet aligned; it is proposed in chat after this
closure.
