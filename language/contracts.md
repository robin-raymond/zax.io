# Zax contracts

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers writing one function that works with many types, and type authors deciding how their types take part |
| Applies To | `contract` declarations; fulfill members; static and dynamic dispatch; passing a contract to a function; owning a value through a contract; getting the concrete type back; `satisfies` for generics; contracts inside contracts; not a formal grammar, ABI, or compiler mapping |
| Implementation State | Not established by this repository |
| Owns | The contract mental model; the difference between a contract and a type with roles; `_` and roles in a contract's own functions; contract fulfill members and their dispatch; static and dynamic dispatch and their costs; what a dispatcher can hold; construction rules for contract members; contract references and pointers, contract lenses, `as static`, `as dynamic`, and `as dispatched`, member selection, restricting a parameter's dispatch, and the `is static` and `is dynamic` queries; owning contract pointers, how they are formed, their vacant form, and changes between owner kinds; `dynamic outer cast` and the qualifiers a recovered value keeps; callable values with contract parameters; optional and relaxed roles in contracts and the `is fulfilled` test; contract roles whose type is a contract; visibility of contract members; which members count for `satisfies`; contracts inside contracts; generics inside a contract; what a contract can never be |
| Does Not Own | Roles on types, the short and long `fulfill` forms, and routed fulfillment ([composition](composition.md#abstract-roles-and-explicit-fulfillment)); constraint and ranking rules in general ([generics](generics.md#constraints)); hook points and partials ([partials](partials.md)); the order of declaration words ([qualifiers](qualifiers.md#canonical-ordering)); reference origins ([lifetimes and references](lifetimes-and-references.md)) |
| Source / Provenance | Maintainer direction for contracts and explicitly chosen dispatch, reconciled with current composition, generics, partials, and invocation design |

## One function for many types

When you write one function that works with many types, the compiler can build
it in one of two ways. It can compile a separate copy of the function for each
type, which costs code size but makes every call inside the copy direct. Or it
can compile the function once and look up each type's declarations in a table,
which keeps one copy of the code but makes each of those lookups an indirect
call or read. With a contract, you write the function once, and each caller chooses
which of the two the compiler builds:

```zax
Drawable :: contract {
  draw abstract : ()() readonly
  label abstract : String
}

Circle :: type {
  radius : Float
  drawing static fulfill : Drawable      // Circle fulfills Drawable through its member drawing

  draw final fulfill drawing : ()() readonly = {
  }

  label fulfill drawing : String
}

drawOne final : ()(shape : Drawable readonly loan &) = {
  shape.draw()
}

myCircle : Circle

drawOne(myCircle as static)      // the compiler builds a copy of drawOne for Circle; the call to draw is direct
drawOne(myCircle as dynamic)     // the single shared drawOne runs; the call to draw goes through a table for Circle
drawOne(myCircle)                // error: write `as static` or `as dynamic`
```

`Drawable` declares two **roles**: abstract declarations that any type using
`Drawable` must supply, here a `draw` function and a `label` string. `Circle`
declares the member `drawing` with `fulfill`, which makes `drawing` a
**fulfill member**: `Circle` must then supply each role, which it does with the
declarations `draw` and `label` (the `fulfill` forms are described in
[composition](composition.md#writing-a-fulfillment)). `drawOne` accepts any
value whose type has a `Drawable` fulfill member. Because the caller writes
`as static` or `as dynamic` at every call, a reader of the call can see whether
it duplicates code or goes through a table.

The `static` on `drawing` is a separate choice: it controls how `Drawable`'s
own functions call or read `Circle`'s fulfillments. `Drawable` declares no
functions of its own in this example.
[Static and dynamic dispatch](#static-and-dynamic-dispatch) explains that
choice.

A contract is not a base class. `Circle` is not a `Drawable`: `Circle` contains
a `Drawable` member, and a function written for `Drawable` can use `Circle`'s
declarations only through the roles that `Drawable` declares.

Later examples reuse `Drawable`, `Circle`, and `drawOne` from this section,
`Labelled` from the next section, the first `Account` and `Ledger` from
[fulfilling a contract](#fulfilling-a-contract), and `Badge` from
[passing a contract to a function](#passing-a-contract-to-a-function), unless a
block declares its own. A name
starting with `my`, such as `myCircle`, is a value of the matching type, and a
plural such as `myCircles` is an array of them.

## A contract cannot exist outside a container

A contract looks like a type. It can hold stored members, functions with
bodies, and roles:

```zax
Labelled :: contract {
  label : String

  rename final : ()(name : String) = {
    if _.validate(name) {      // calls a role: the container's fulfilling function runs
      _.label = name as last   // a member the contract stores
    }
  }

  validate abstract : (result : Boolean)(name : String) readonly
}
```

Inside a contract's own function, `_` is the contract member inside its
containing value. `_.label` is a member that `Labelled` stores, and
`_.validate` is one of `Labelled`'s roles: calling it runs the function that
the container declared to fulfill `validate`.

A [type can declare roles too](composition.md#abstract-roles-and-explicit-fulfillment),
but a type's own functions never call or read them. On a type, roles list what
a container supplies through a fulfill member, or what partials supply through
a [hook point](composition.md#hook-points-for-partials). So you can declare a
variable of such a type on its own.

A contract is different: a contract's functions can call or read the
contract's roles, as `rename` calls `validate`, and only a container can supply
those roles. So you can never declare a contract value on its own:

```zax
showLabel final : ()() = {
  naming : Labelled                   // error: a local cannot have a contract type
}
```

As a type, a contract can appear in only three places: as the type of a
fulfill member, as the type of an abstract role (see
[a contract role whose type is a contract](#a-contract-role-whose-type-is-a-contract)),
and as the target of a reference or pointer to a fulfill member, including an
[owning pointer](#owning-a-value-through-a-contract). A
contract name can also be a generic constraint, as described in
[generic code over many values](#generic-code-over-many-values).

A contract's functions can use the containing value only through the
contract's roles. Inside `rename`, you cannot name any other member of the
container, because `Labelled` works with any container type that fulfills it.
For the same reason, a role in a contract cannot use `outer` to mean the
container's type, as a [role in a type](composition.md#what-a-role-creates)
can. When a contract's roles need to mention the container's type, give the
contract a generic type parameter instead:

```zax
Comparable$(Other : type) :: contract {
  equals abstract : (result : Boolean)(other : Other readonly loan &) readonly
}

Point :: type {
  x : Float
  y : Float
  comparing static fulfill : Comparable$(Point)

  equals final fulfill comparing : (result : Boolean)(other : Point readonly loan &) readonly = {
  }
}
```

## Fulfilling a contract

A type fulfills a contract by declaring a fulfill member of that contract,
with `static` or `dynamic` written before `fulfill`:

```zax
Account :: type {
  naming static fulfill : Labelled

  validate final fulfill naming : (result : Boolean)(name : String) readonly = {
  }
}

Ledger :: type {
  naming dynamic fulfill : Labelled

  validate final fulfill naming : (result : Boolean)(name : String) readonly = {
  }
}

Broken :: type {
  naming fulfill : Labelled            // error: write static or dynamic before fulfill
  other : Labelled                     // error: a contract member must be a fulfill member
}
```

The compiler places the contract's stored members, such as `label`, in the
container at the position of the fulfill member, so the container's author
decides where the contract's data sits.

The container must fulfill every required role of the contract.
[Optional roles](#optional-and-relaxed-roles) may be left unfulfilled. When the
fulfilling declaration has the role's name, write only the member name, as in
`validate final fulfill naming`. When it has another name, write the role's
full path, as in `check final fulfill naming.validate`. Both forms are
described in [composition](composition.md#writing-a-fulfillment).

A contract's callable roles must be fulfilled by fixed `final` functions. A
`varying` fulfillment would leave a replaceable slot that might hold no
function when the contract's code calls the role, and every call would need an
extra indirection to find the slot's current function. When a container needs
replaceable behavior, it fulfills the role with a private `final` function that
calls a public `varying` slot and decides what to do when the slot is empty:

```zax
Account :: type {
  naming static fulfill : Labelled

  validate private final fulfill naming : (result : Boolean)(name : String) readonly = {
    if ?_.validator {
      return _.validator(name)
    }
    return true                  // no validator installed: accept every name
  }

  validator : (result : Boolean)(name : String) readonly   // a public, replaceable slot
}

Broken :: type {
  naming static fulfill : Labelled
  validate varying fulfill naming : (result : Boolean)(name : String) readonly   // error: a contract's role needs a final fulfillment
}
```

You must write `static` or `dynamic` even when the contract's functions do not
call any roles yet. If the contract's author later changes a function to call
a role, existing containers still compile, because each container already
chose how those calls are made. Other changes to a contract can still break
containers, as with any interface: adding a required role, or calling a
[relaxed role](#optional-and-relaxed-roles) with qualifiers that some
container did not fulfill.

In two cases, a fulfill member uses the dispatch already chosen for an outer
contract's fulfill member, so you write neither `static` nor `dynamic` on it.
Both are described under
[contracts inside contracts](#contracts-inside-contracts):

- a contract member declared inside another contract; and
- a member that fulfills a contract's role whose type is itself a contract.

`own` and `expose` work on a fulfill member as on any member. `own` publishes
the contract's stored members, and `expose` makes the contract's functions
that are [eligible for exposure](composition.md#exposing-behavior) callable on
the container. Neither adds the contract's roles to the container: each role
is a requirement on the container, and the container's own fulfilling
declaration is already one of the container's members:

```zax
Account :: type {
  naming own expose static fulfill : Labelled

  validate final fulfill naming : (result : Boolean)(name : String) readonly = {
  }
}

myAccount.label           // published by own
myAccount.rename("x")     // exposed by expose
myAccount.validate("x")   // Account's own fulfilling function
```

These words follow [canonical ordering](qualifiers.md#canonical-ordering): the
composition words (`own`, `preferred`, `expose`), then `private`, then words
such as `final` or `varying`, then `static` or `dynamic`, and `fulfill` after
all of them.

## Static and dynamic dispatch

**Dispatch** is how code written for a contract calls or reads a container's
fulfillments. The programmer chooses it in two separate places: on a fulfill
member, for the contract's own functions such as `rename`, and at a call, for a
function that takes a contract parameter (see
[passing a contract to a function](#passing-a-contract-to-a-function)).
Writing `static` or `dynamic` on a fulfill member chooses dispatch for the
contract's own functions:

- **Static dispatch.** The compiler builds a separate copy of the contract's
  functions for each `static` fulfill member's container type and member, and
  each copy calls or reads that member's fulfillments directly. The cost is one
  copy of the contract's code for each `static` fulfill member.
- **Dynamic dispatch.** The compiler builds the contract's functions once, and
  every container type shares that copy. Each call or read of a role goes
  through a table of the container type's fulfillments, called a
  **dispatcher**. The cost is an indirect call or read on every use of a role.

The compiler builds one dispatcher for each fulfill member, not one for each
container type and contract. A type can declare two fulfill members of the
same contract with different fulfillments, as `Badge` does in
[passing a contract to a function](#passing-a-contract-to-a-function), and
each of those members has its own dispatcher.

Dynamic dispatch adds no storage to the container. The compiler passes the
right dispatcher wherever the shared code is called. When you call a contract
function on a value whose type the compiler knows, as in
`myLedger.naming.rename("x")`, the compiler passes `Ledger`'s dispatcher. When
you call through a dynamic contract reference, described in
[passing a contract to a function](#passing-a-contract-to-a-function), the
reference holds the dispatcher as well as the address.

The words `static` and `dynamic` are a reference's **dispatch** wherever they
are written: they say whether what the reference needs beyond its address is
built into each compiled copy or carried at run time. For a contract
reference, that is how to reach the container's fulfillments. A reference or
pointer to an ordinary type can have a dispatch too, and for it the dispatch
decides how its containment path is known, as
[containment paths](containment-paths.md#dispatch-on-references-and-pointers)
explains.

The two choices stay separate. When code holding a dynamic reference to a
`static` fulfill member calls one of the contract's functions, the dispatcher
leads to that container's static copy of the function, and inside that copy
the role calls are direct:

```zax
// & dynamic accepts only dynamic dispatch; see "Restricting the dispatch a parameter accepts"
relabel final : ()(item : Labelled writable loan & dynamic) = {
  item.rename("x")      // through the dispatcher of Account's naming member, to Account's static copy of rename
}

relabel(myAccount as dynamic)   // Account declares naming static fulfill : Labelled
```

A generic contract function is the exception. A dispatcher cannot hold a copy
for every type argument that callers might use, so when code holding a dynamic
reference calls a generic contract function, the compiler builds one shared
instantiation for that call's type arguments. Inside that shared
instantiation, every call or read of a role goes through the dispatcher, even
when the fulfill member is `static`. Whether reading the contract's stored
members also goes through the dispatcher depends on the layout of a dynamic
reference, which Zax does not promise (see
[boundaries and maturity](#boundaries-and-maturity)).

```zax
// suppose Labelled also declares:
//   describe$ final : (Format : type)(result : String)(format : Format readonly loan &) readonly
show final : ()(item : Labelled readonly loan & dynamic) = {
  text := item.describe(myJsonFormat)   // a shared instantiation of describe$; role uses go through the dispatcher
}
```

A callable value bound to a contract function of a dynamically dispatched
member, such as `callback := myLedger.naming.rename`, holds the dispatcher as
well as the receiver, so it takes more space than a callable value bound to a
statically dispatched member's function.

## Construction and destruction

A contract's stored members are members of the container, so the compiler
constructs and destroys them with the container's other members, under the
ordinary [construction rules](construction-and-destruction.md). A contract may
declare its own constructor (`+++`) and destructor (`---`) for those members.
Neither may call or read a role: during construction the container's
fulfillment could use container members that are not constructed yet, and
during destruction it could use members that are already destroyed.

```zax
Labelled :: contract {
  label : String

  +++ final : ()() = {
    _.label = "untitled"         // fine: a member Labelled stores
    if _.validate(_.label) { }   // error: a role cannot be used during construction
  }

  validate abstract : (result : Boolean)(name : String) readonly
}
```

When setting up a contract needs a role, write an ordinary function on the
contract and call it from the container's constructor.

## Passing a contract to a function

A function parameter whose type is a contract is a reference or a pointer. It
accepts any value whose type has a fulfill member of that contract. The
function never copies the contract member, because the contract member cannot
exist outside its container. The parameters in this section borrow the
member; a parameter that takes ownership is described in
[owning a value through a contract](#owning-a-value-through-a-contract).

The caller writes how the function reaches the container's fulfillments:

- With `as static`, the compiler builds a separate copy of the called function
  for the argument's type, and every call or read of a role inside that copy is
  direct.
- With `as dynamic`, the single shared copy of the function runs. The reference
  passed to it holds the dispatcher as well as the address, so it takes more
  space than an ordinary reference, and every call or read of a role is
  indirect.

Inside the called function, only the contract's members and roles are
available, whichever dispatch the caller chose. For a parameter that lets the
caller choose, the compiler checks the function's body once, against the
contract. (A parameter restricted to `static`, described in the next section,
also sees only the contract's names, but the compiler builds and checks a copy
for each concrete type.)

```zax
drawOne final : ()(shape : Drawable readonly loan &) = {
  shape.draw()           // fine: draw is a role of Drawable
  shape.radius           // error: Drawable has no member radius, even when the argument is a Circle
}
```

Even so, `shape` is tied to the whole `Circle`, not only to its `Drawable`
member, although it points at that member. That matters in three ways, each
described later in this document:
the qualifiers written on `shape` describe the whole `Circle`, code that can
name `Circle` can get the `Circle` back from a dynamic `shape`, and an owning
pointer of this kind destroys and frees the whole `Circle`.

Zax calls a contract reference or pointer a **contract lens**. A contract lens
points at a contract member, and code using it can access only the contract's
members and roles. The value that contains the member, here the `Circle`, is
the lens's **original value**, and its type is the **original type**: the
lens's qualifiers describe the original value, an owning lens owns it, and
`dynamic outer cast` gets it back from a dynamic lens. Zax also uses "lens"
for other typed ways of seeing a value, such as a [union lens](unions.md), and
a Zax lens is not the getter and setter object that some functional languages
call a lens. The original value always has a type, never a contract type; for
a contract member nested inside another contract member, see
[contracts inside contracts](#owners-and-contract-lenses-on-nested-contracts).

Writing `myCircle as static`, without naming a member, is a **shorthand**: the
compiler looks for the one fulfill member of `Circle` for the parameter's
contract that is visible everywhere `Circle` is, meaning it is not `private`
and was not added by a [partial](partials.md#contract-fulfill-members-in-a-partial).
When the type has more than one such member, or when the member the caller
wants is `private` or added by a partial, the caller names the member:

```zax
Badge :: type {
  front static fulfill : Drawable
  back static fulfill : Drawable
  // ... fulfillments for front and back
}

myBadge : Badge

drawOne(myBadge as static)          // error: Badge has two Drawable fulfill members; name one
drawOne(myBadge.back as static)     // fine
```

Naming the member also chooses between overloads that accept different
contracts:

```zax
Printable :: contract {
  print abstract : ()() readonly
}

Poster :: type {
  drawing static fulfill : Drawable
  printing static fulfill : Printable
  // ... fulfillments for drawing and printing
}

show final : ()(shape : Drawable readonly loan &) = { }
show final : ()(document : Printable readonly loan &) = { }

myPoster : Poster

show(myPoster as dynamic)            // error: ambiguous; both overloads accept a Poster
show(myPoster.drawing as dynamic)    // fine: drawing is a Drawable fulfill member
```

## Restricting the dispatch a parameter accepts

A function's author can restrict a contract parameter to one dispatch by
writing `static` or `dynamic` right after `&` or `*`:

```zax
drawOne final : ()(shape : Drawable readonly loan &) = { }             // the caller chooses
paint final : ()(shape : Drawable readonly loan & dynamic) = { }       // dynamic only
measure final : ()(shape : Drawable readonly loan & static) = { }      // static only
trace final : ()(shape : Drawable readonly loan * dynamic) = { }       // a non-owning pointer, dynamic only

paint(myCircle as dynamic)       // fine
paint(myCircle as static)        // error: paint accepts only dynamic
```

The dispatch is part of the reference or pointer's type: a dynamic one holds a
dispatcher and a static one does not, so neither can be used where the other
is expected. `static` and `dynamic` are the only words written after `&`. On a
pointer, the dispatch word comes first after `*`.

The caller still writes `as static` or `as dynamic` when only one is allowed,
so the choice stays visible at every call. Inside a function whose parameter is
restricted to `static`, every call or read of that parameter's roles is
direct, at the cost of a separate copy of the function for each argument type.

Some functions must compile to exactly one body: a function stored as a
callable value or in a replaceable `varying` slot, a function that fulfills a
contract's role, and an exported function. Each contract
parameter of such a function must be declared `& dynamic` or `* dynamic`. The
compiler never adds `dynamic` because of how a function is used:

```zax
onPaint : ()(shape : Drawable readonly loan & dynamic) = paint      // fine
onDraw : ()(shape : Drawable readonly loan & dynamic) = drawOne     // error: drawOne's shape parameter is not declared & dynamic
```

The same rule applies to a `& static` or `* static` parameter to an ordinary
type, which builds a copy of the function for each containment path, as
[containment paths](containment-paths.md#static-dispatch-for-ordinary-types)
explains.

For the same reason, you cannot store a function whose parameter lets the
caller choose as a value for one concrete type:

```zax
onCircle : ()(circle : Circle readonly loan &) = drawOne   // error: no dispatch was chosen for drawOne's shape parameter
```

Instead, write a small function that takes a `Circle` and calls
`drawOne(circle as static)`.

### Passing a parameter on

When a function's contract parameter lets the caller choose the dispatch, the
compiler checks the function body once, and that body must also work when a
caller writes `as dynamic`, where the concrete type is unknown. So such a
parameter cannot be passed on with `as static`, except inside a branch that
`if compile shape is static` (shown below) builds only into static copies. It
can be passed on with `as dynamic`, or with `as dispatched`, which passes on
whichever dispatch the caller chose:

```zax
drawTwice final : ()(shape : Drawable readonly loan &) = {
  drawOne(shape as dispatched)   // static copies pass as static; the shared copy passes as dynamic
  drawOne(shape as dynamic)      // fine, but static copies now call drawOne's shared copy
  drawOne(shape as static)       // error: shape's concrete type is unknown when drawTwice is called with as dynamic
}

measureTwice final : ()(shape : Drawable readonly loan & static) = {
  drawOne(shape as static)       // fine: each copy of measureTwice knows its concrete type
  drawOne(shape as dynamic)      // fine
}
```

`as dispatched` passes on the dispatch your caller chose, static or dynamic.
It never forces dynamic dispatch. A `& dynamic` parameter can be passed on
only with `as dynamic`.

Each compiled body knows which dispatch it was built for, including the shared
copy. `if compile shape is static` and `if compile shape is dynamic` ask that
question, so a branch can use forms that need the concrete type:

```zax
drawCircleFast final : ()(shape : Drawable readonly loan &) = {
  if compile shape is static {
    // built only into static copies: the concrete type is known here
    drawOne(shape as static)       // fine in this branch
    if compile shape is recoverable as Circle readonly loan & {
      circle : Circle readonly loan & = shape outer cast Circle   // proved in this copy
    }
  } else {
    // the shared copy: run-time forms only
  }
}
```

[Getting the concrete type back](#getting-the-concrete-type-back) explains
`is recoverable as` and the outer cast.

`is static` and `is dynamic` are allowed only with `if compile`, because the
compiler knows which dispatch it is building each body for, including the
shared copy. `as dispatched` concerns contract dispatch only: it is not
written on a `& static` or `& dynamic` parameter, and a reference to an
ordinary type never takes it. A generic's body follows the same rules as a parameter that lets
the caller choose, because a type parameter may be a contract whose dispatch
the caller chose. Inside a generic, `as dispatched` passes on the dispatch
the value has in each instantiation. For a parameter with no dispatch written,
that is static in an instantiation for a concrete type, and whatever the
caller chose in one for a contract. A generic parameter declared `& static` or
`& dynamic` is passed on with that word, as for any such parameter.

### Other contract references

On a contract reference or pointer that is not a parameter, the programmer
must also write the dispatch (and an owning contract pointer, described
[later](#owning-a-value-through-a-contract), always writes `dynamic`, even as
a parameter):

```zax
missing : Labelled readonly loan & = myLedger.naming as dynamic           // error: write static or dynamic after &
named : Labelled readonly loan & dynamic = myLedger.naming as dynamic     // fine
```

A `static` contract reference or pointer is allowed wherever the compiler
knows the concrete type behind it: as a parameter, as a local in code the
compiler builds for one concrete type (a generic, or a function with a
`& static` parameter), or as a local formed from a value whose type is known
where the local is declared. The last case does not make the function a
generic, because only one type is involved:

```zax
drawLocal final : ()() = {
  myCircle : Circle
  local : Drawable readonly loan & static = myCircle as static   // fine: Circle is known here
  drawOne(local as static)                                       // uses drawOne's copy for Circle
}
```

A member of a type can point at containers of different types over its life,
so a contract pointer stored as a member must be `dynamic`:

```zax
Painter :: type {
  target : Drawable readonly loan * static        // error: a contract pointer member must be dynamic
  shared : Drawable readonly loan * dynamic       // fine: the pointer holds its dispatcher
}
```

Every contract pointer needs a source to take its dispatcher from, so every
`Painter` constructor must initialize `shared`, or the declaration of `shared`
must give it a vacant default, as
[every contract pointer has a dispatcher](#every-contract-pointer-has-a-dispatcher)
shows.

A function may return a contract reference as a borrowed result, under the
ordinary [result-origin rules](lifetimes-and-references.md#returned-references):

```zax
pick final : (result : Drawable readonly loan & dynamic)(
  first : Drawable readonly loan & dynamic,
  second : Drawable readonly loan & dynamic
) = {
  return first
}
```

## Owning a value through a contract

A program that keeps shapes of several types in one list needs to own each
shape without knowing its type. An **owning contract pointer** does that: it
is a contract lens that owns its original value.

```zax
myCircleOwner : Circle * unique = @
shapeOwner : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last
// shapeOwner now owns the whole Circle; myCircleOwner is vacant

drawOne(shapeOwner. as dynamic)   // lends the Drawable member, as a borrowing pointer would
reset shapeOwner                  // runs Circle's destructor and frees the whole Circle
```

When `shapeOwner` ends or is reset, the program destroys and frees the whole
`Circle` through the dispatcher, not just its `Drawable` member. Code that
holds `shapeOwner` can still use only `Drawable`'s members and roles.

Three things are always true of an owning contract pointer:

- **It is `dynamic`.** Code holding an owning contract pointer does not know
  the original type, so only the dispatcher knows how to destroy and free the
  original value. A `static` contract pointer has no dispatcher.
- **The pointed-to contract member is written `loan`**, as in
  `Drawable loan * dynamic unique`. A contract member can never be copied or
  moved out of its container, so no other stance is allowed on it. A `loan`
  pointed-to value accepts a source with any pointed-to stance, so even a
  pinned `Circle loan * unique` can become a `Drawable loan * dynamic unique`.
- **The dispatch word comes first after `*`**, then the ownership role, as in
  `* dynamic unique` or `* dynamic strong threaded`.

```zax
broken : Drawable * dynamic unique = myCircleOwner.drawing as dynamic as last
// error: write loan on the pointed-to contract member
```

Every pointer role that an ordinary pointer has is available for contract
pointers, all of them `dynamic`: the owners `unique`, `unique shareable`,
`strong`, and owning raw `move` and `last`; the `weak` observer, which owns
nothing until a `strong` pointer is acquired from it; and the `threaded` forms.
[Pointer ownership roles](pointers-and-arenas.md#pointer-ownership-roles)
describes each role.

Nothing in the contract shows whether the original type may move to another
thread. For an owner that will cross threads, the programmer writes `sendable`
on the contract member, and the compiler checks the original type when the
owner is formed, while that type is still known:

```zax
submitShape final : ()(shape : Drawable loan sendable * dynamic unique) = { ... }

circleOwner : Circle * unique = @
shapeOwner : Drawable loan sendable * dynamic unique =
  circleOwner.drawing as dynamic as last       // checked here: the whole Circle is sendable
submitShape(shapeOwner as move)                 // fine: checked when shapeOwner was formed
```

The same check covers where the original type's destructor may run. See
[owners whose type is hidden](threading.md#owners-whose-type-is-hidden).

Besides the role entries, a dispatcher can hold what an owner needs: where the
original value starts relative to the contract member, and how to destroy and
free the original value. A dispatcher can also hold the type check that
[`dynamic outer cast`](#getting-the-concrete-type-back) uses. Every value of a
type shares the dispatcher of each of that type's fulfill members, so a
dispatcher never holds anything about one particular value. Zax promises no
dispatcher layout.

### Forming an owner

Write `as dynamic`, then the transfer:

```zax
myCircleOwner : Circle * unique = @
first : Drawable loan * dynamic unique = myCircleOwner.drawing as dynamic as last

myRawCircle : Circle * last = @
second : Drawable loan * dynamic last = myRawCircle.drawing as dynamic as last
```

Read `myCircleOwner.drawing as dynamic as last` from left to right:

- `myCircleOwner.drawing` names the `drawing` fulfill member of the `Circle`
  that `myCircleOwner` points to. When the result is a contract pointer, the
  path ends at a contract member, and `as dynamic` follows it, the `.` does
  not dereference `myCircleOwner`, and the program does not read the
  `Circle`. The path only chooses which fulfill member's dispatcher to use,
  and `myCircleOwner` remains the pointer that the transfer applies to. If
  `myCircleOwner` is vacant, the result is vacant: no memory is read and no
  trapping Nothing policy fires, just as when
  [making a pointer from `p.`](nothing-instances.md#making-a-pointer-from-p-is-not-a-dereference).
  Forming a contract *reference* from the same path does dereference the
  pointer, as forming any reference through a pointer does.
- `as dynamic` chooses dynamic dispatch. A dispatch choice is not a
  [transfer stance](transfer-stances.md#writing-a-stance-at-a-use), so `as last`
  written after `as dynamic` adds a transfer instead of replacing the dispatch
  choice: the expression groups as `(myCircleOwner.drawing as dynamic) as last`,
  and the owner is formed with dynamic dispatch while `myCircleOwner`'s
  ownership is transferred.
- `as last` hands over `myCircleOwner`'s ownership. The transfer applies to
  the pointer at the start of the path, never to the contract member, because
  a contract member can never be moved.

When the original type has exactly one fulfill member of the destination's
contract that counts toward [`satisfies`](#generic-code-over-many-values), you
can leave out the member, as with the `as static` and `as dynamic` shorthands:

```zax
anotherCircleOwner : Circle * unique = @
third : Drawable loan * dynamic unique = anotherCircleOwner as dynamic as last
```

`(anotherCircleOwner as last) as dynamic` forms the same owner, but it has no
place to name a member. Writing `as dynamic` first works both with a member name
and without one.

The path starts at a pointer. It may continue through
[nested contract members](#owners-and-contract-lenses-on-nested-contracts)
without anything more. It cannot cross another pointer, an optional payload, a
variant alternative, or an array element, because the dispatcher records a
fixed position.

When the path also goes through an ordinary member, write
[`inner`](pointers-and-arenas.md#inner-takes-a-path) at the start of the
path. Without
`inner`, `myScene.circle` would name the `circle` member itself, and `as last`
would move it out of the `Scene`. With `inner`, the owner keeps ownership of
the whole allocation and points through the member. It also records the
[containment path](containment-paths.md) from the allocation root down to the
original value, so even a blockless `unique` or an owning raw contract owner,
which has no control block, can destroy and free the whole allocation:

```zax
myScene : Scene * unique = @          // Scene has a member circle : Circle
fourth : Drawable loan * dynamic unique = inner myScene.circle.drawing as dynamic as last
// fourth owns the whole Scene (the allocation root); its original value is the Circle,
// and it points at that Circle's Drawable member; myScene is vacant

otherScene : Scene * unique = @
wrong : Drawable loan * dynamic unique = otherScene.circle.drawing as dynamic as last
// error: the path goes through the ordinary member circle; write inner
```

A contract pointer with a control block (`unique shareable`, `strong`, or
`weak`) shares that block. Form a `strong` or `weak` contract pointer into a
shared allocation with `inner`, as for any
[interior pointer](pointers-and-arenas.md#interior-pointers):

```zax
sharedScene : Scene final * strong = @   // this Scene's place can never be replaced
fifth : Drawable loan * dynamic strong = inner sharedScene.circle.drawing as dynamic
// shares sharedScene's control block; releasing the last owner destroys and frees the whole Scene
```

`fifth` is an interior pointer. This `Scene`'s place is `final`, so it can
never be replaced. Had it been replaceable, `fifth` would reach the new
`Circle` in the same place after a replacement, and forming `fifth` would need
`intent<inner-pointer-tracks-replacement>`, as
[when the container can be replaced](pointers-and-arenas.md#when-the-container-can-be-replaced)
explains.

A borrowing raw contract pointer follows the rule that a `unique` allocation
allows no raw borrowers. A reference is fine:

```zax
viewedCircleOwner : Circle * unique = @
view : Drawable loan * dynamic = viewedCircleOwner.drawing as dynamic            // error: unique allows no raw borrowers
look : Drawable readonly loan & dynamic = viewedCircleOwner.drawing as dynamic   // fine: a reference
```

A function can take or return an owning contract pointer. Write `dynamic` on
that parameter or result, because letting the caller choose the dispatch
works only for borrowing parameters. At the call, the caller either forms the
owner or transfers an existing one:

```zax
keep final : ()(shape : Drawable loan * dynamic unique) = {
}

keepAny final : ()(shape : Drawable loan * unique) = {   // error: write dynamic on an owning contract pointer
}

yetAnotherCircleOwner : Circle * unique = @
keep(yetAnotherCircleOwner.drawing as dynamic as last)  // forms the owner at the call
keep(third as move)                                     // passes an existing owner
```

### Every contract pointer has a dispatcher

A contract pointer is always formed from a value or a typed pointer of some
original type, so it always holds the dispatcher of one of that type's
fulfill members, even when it is vacant. A vacant contract pointer keeps its
dispatcher and semantically targets the contract member of the original
type's [Nothing instance](nothing-instances.md). Every rule for a vacant
pointer of the original type still applies: an access the compiler proves
vacant is an error, and an unchecked access reaches the original type's
Nothing instance under that type's Nothing policy:

```zax
circleForShape : Circle * unique = @
shapeOwner : Drawable loan * dynamic unique = circleForShape.drawing as dynamic as last
reset shapeOwner     // vacant, but still holds the dispatcher of Circle's drawing member
shapeOwner.draw()    // error: shapeOwner is proved vacant here
```

So a contract pointer must always be initialized from a source:

```zax
missing : Drawable loan * dynamic unique   // error: there is no source to take a dispatcher from
```

To start with a vacant contract pointer, form it from a vacant typed pointer.
The typed default `(: Circle * unique)` is a vacant `Circle * unique`:

```zax
emptyShape : Drawable loan * dynamic unique = (: Circle * unique).drawing as dynamic as last
// vacant, with the dispatcher of Circle's drawing member; nothing is transferred or read
```

You name `Circle` because the pointer still needs a dispatcher and a Nothing
instance. `emptyShape` behaves like a vacant `Circle` owner seen through
`Drawable`: an unchecked access through it reaches `Circle`'s Nothing
instance, and [`dynamic outer cast Circle`](#getting-the-concrete-type-back)
gives a vacant `Circle` pointer. When a variable or member must be able to
hold no type at all, use an optional, `Drawable loan * dynamic unique ?`.

A contract pointer stored as a member needs an initializer from every
constructor, or a vacant default of the same form:

```zax
Painter :: type {
  shared : Drawable readonly loan * dynamic = (: Circle readonly loan *).drawing as dynamic
}
```

An array of contract pointers likewise needs a source for each element.

`@` cannot allocate a contract, because it takes the type to build from its
destination:

```zax
madeShape : Drawable loan * dynamic unique = @   // error: @ cannot tell which type to build
```

Allocate the concrete type, then form the owner from it.

Two vacant contract pointers compare equal only when they hold the same
dispatcher. Vacant pointers with different dispatchers target different
members or different types' Nothing instances, so they compare unequal:

```zax
firstEmpty : Drawable loan * dynamic unique = (: Circle * unique) as dynamic as last
secondEmpty : Drawable loan * dynamic unique = (: Circle * unique) as dynamic as last
frontEmpty : Drawable loan * dynamic unique = (: Badge * unique).front as dynamic as last

firstEmpty == secondEmpty   // true: both hold the dispatcher of Circle's drawing member
firstEmpty == frontEmpty    // false: different dispatchers
```

### Changing an owner's role

A contract owner changes role under the same rules as a typed owner, with the
same conditions and failures, described in
[ownership transitions](pointers-and-arenas.md#ownership-transitions). The
dispatcher moves with the ownership. Starting from this owner:

```zax
circleToShare : Circle * unique = @
owner : Drawable loan * dynamic unique = circleToShare.drawing as dynamic as last
```

Moving between `unique` and an owning raw pointer always works:

```zax
rawOwner : Drawable loan * dynamic last = owner as move    // rawOwner now frees the Circle; owner is vacant
owner = rawOwner as last                                   // back to unique
```

A blockless `unique` owner has no control block, so the program must allocate
one before the owner can become `strong`:

```zax
shared : Drawable loan * dynamic strong = owner as last   // error: owner has no control block

prepared : Drawable loan * dynamic unique shareable =
  @!{ controlArena: myControlArena } owner as last        // allocates a control block in myControlArena, an arena
                                                          // the program provides; prepared is vacant on failure
sharedAgain : Drawable loan * dynamic strong = prepared as last   // fine: prepared's control block now counts shared owners
```

A `weak` contract pointer keeps the dispatcher, and a `strong` pointer
acquired from it holds the same dispatcher:

```zax
observer : Drawable loan * dynamic weak = sharedAgain
acquired : Drawable loan * dynamic strong = observer   // vacant if every strong owner was already released
```

Converting a `strong` contract pointer back to a blockless `unique` or an
owning raw pointer succeeds only when the source is the only `strong` owner and
no `weak` pointer remains. Otherwise the destination is vacant. The original
value does not have to be the allocation root: a contract owner formed through
an ordinary member with `inner` records the containment path from the root, so
the blockless owner can still free the whole allocation.

```zax
sole : Drawable loan * dynamic unique = acquired as last
// vacant if another strong owner or a weak pointer remains
```

On a contract pointer, `->isAllocationRoot()` reports whether the original value
is the allocation root: true for a `Circle` allocated on its own, false for a
`Circle` stored as a member of an allocated `Scene`.

Zax never converts between a contract owner and a typed owner implicitly: you
form a contract owner explicitly, and you get a typed owner back with
[`dynamic outer cast`](#getting-the-concrete-type-back).

`unsafe cast as last` on a borrowing contract pointer changes only the
pointer's own stance, as it does for a typed raw pointer; the pointed-to
contract member stays `loan`. Writing it asserts that the original value is an
allocation root that nobody else owns. A managed contract owner (`unique`,
`unique shareable`, `strong`, or `weak`) can also be erased into an
[`OpaqueOwner`](pointers-and-arenas.md#opaqueowner), which keeps the interior
target as it does for any interior pointer. What else the `OpaqueOwner`
records, and how code gets the contract owner back from it, are listed under
[boundaries and maturity](#boundaries-and-maturity).

## Getting the concrete type back

Code that holds a dynamic contract lens can get its original value back with
`dynamic outer cast`, naming only the original type:

```zax
paint final : ()(shape : Drawable readonly loan & dynamic) = {
  circle : Circle readonly loan & ? = shape dynamic outer cast Circle
  if ?circle {
    found : Circle readonly loan & = circle.
    use(found.radius)           // shape was a contract lens on this Circle
  }
}
```

The dispatcher belongs to one fulfill member, so it records which member the
lens points at and where the original value starts. You never name the
member. Writing `dynamic` marks that the cast checks the type at run time
through the dispatcher, which costs one comparison.

- A reference operand gives an optional reference, absent when the original
  type is a different type.
- A pointer operand gives a pointer of the same ownership role, vacant when
  the type differs. A `unique shareable`, `strong`, or `weak` result keeps
  the operand's control block.

Only a dynamic contract lens has a dispatcher, so a `static` contract lens
cannot be cast this way:

```zax
measureAgain final : ()(shape : Drawable readonly loan & static) = {
  circle : Circle readonly loan & ? = shape dynamic outer cast Circle   // error: shape has no dispatcher
}
```

In code built separately for each concrete type, test with
`if compile ... is recoverable as` instead. Each copy decides the test while
compiling, and inside the branch that remains, a plain `outer cast` naming the
type is proved:

```zax
measureOnce final : ()(shape : Drawable readonly loan & static) = {
  if compile shape is recoverable as Circle readonly loan & {
    circle : Circle readonly loan & = shape outer cast Circle   // proved in this copy
  }
}
```

When code needs to act on the concrete type throughout, write a
[generic](#generic-code-over-many-values) instead: inside a generic, the
concrete type is a type parameter.

`dynamic outer cast` is one of the outer-cast forms taught in
[containment paths](containment-paths.md#outer-casts). On a contract lens it
names the original type and may go back across
[several contract members at once](#owners-and-contract-lenses-on-nested-contracts).
When the selected language contract (the analysis rules every compiler must
apply, unrelated to a Zax `contract` declaration) proves which type lies
behind a lens, the plain form `shape outer cast Circle` gives a non-optional
result. Keeping `dynamic outer cast` there needs
`intent<redundant-outer-check>`, and a `safe<exact-origin>` claim around
either form is a redundant-claim error.

### Taking ownership back

On an owner, write the transfer after the cast:

```zax
shapeOwner : Drawable loan * dynamic unique = takeShape()   // takeShape returns some owned shape
found : Circle loan * unique = shapeOwner dynamic outer cast Circle as move
if ?found {
  // found owns the Circle; shapeOwner is vacant
} else {
  drawOne(shapeOwner. as dynamic)   // the shape was not a Circle; shapeOwner still owns it
}
```

The right operand of `dynamic outer cast` is a type name, so `as move` applies
to the whole cast, as if written `(shapeOwner dynamic outer cast Circle) as move`.
As when forming an owner, the transfer applies to the source pointer. When
the type does not match, nothing is transferred.

With `as last` instead of `as move`, the compiler cannot know whether the cast
will fail, so the compiler treats `shapeOwner` as finished either way. After a
failed cast, `shapeOwner` still owns the shape and destroys it at the end of
`shapeOwner`'s scope, but code can no longer use `shapeOwner`, just as after a
failed [conversion from `strong` to `unique`](pointers-and-arenas.md#shared-to-unique).
Write `as move` when code must keep using the source after a mismatch. An
owning raw pointer declared `* last` can only be transferred with `as last`;
declare it `* move` if it must stay usable after a failed cast.

The recovered pointed-to value stays `loan`, as in `Circle loan * unique`,
because the contract member it came through was `loan` and no conversion
removes a `loan`:

```zax
consumeCircle final : ()(circle : Circle) = {
}

consumeCircle(found. as move)                 // error: the Circle is loan
copyOwner : Circle * unique = found as move   // error: loan cannot become copy
```

### What a recovered reference may do

A contract lens carries qualifiers like any reference or pointer, and those
qualifiers describe the lens's whole original value, not only the contract
member it points at. Forming a lens follows the ordinary narrowing rules, so a lens never
promises more than the path it was formed from:

```zax
myView : Circle readonly loan & = myCircle
writer : Drawable writable loan & dynamic = myView as dynamic    // error: readonly cannot become writable
reader : Drawable readonly loan & dynamic = myView as dynamic    // fine
```

`dynamic outer cast` keeps the lens's qualifiers or narrows them, so the
recovered reference or pointer can never do more than the original path
allowed:

- `writable` may become `readonly`, never the reverse;
- `immutable` survives only when the lens carries it, and `mutable` becomes
  `immutable` only under the ordinary
  [promise-strengthening rules](qualifiers.md#ordinary-promise-strengthening);
- the type-side `final` or `varying` on a lens describes the original value's
  place, and the cast keeps it. That qualifier matters to the lens's holder
  too: if some path replaces a `varying` original value, the contract's
  stored members get new lifetimes.

```zax
replaceableCircle varying : Circle varying
shape : Drawable writable varying loan & dynamic = replaceableCircle as dynamic
back final : Circle writable varying loan & ? = shape dynamic outer cast Circle
// type-side varying: some path may replace replaceableCircle
// declaration-side final: replaceableCircle cannot be replaced through back
```

A lens with replacement permission lets code that recovers the original value
replace all of it. So for the rules about using a member reference after its
container is replaced, in
[lifetimes and references](lifetimes-and-references.md#direct-member-references-cross-a-renewal-boundary),
such a lens counts as a loan of the whole original value:

```zax
touch final : ()(shape : Drawable writable varying loan & dynamic, size : Float writable loan &) = {
  circle : Circle writable varying loan & ? = shape dynamic outer cast Circle
  if ?circle {
    circle. .= makeCircle()     // replaces the whole Circle, including the radius that size refers to
  }
}

replaceableCircle varying : Circle varying
touch(replaceableCircle.drawing as dynamic, replaceableCircle.radius)
// checked like a call that passes replaceableCircle itself with replacement permission,
// together with a reference to its radius member
```

### Who can get the type back

Any code that can name the original type can get it back from a dynamic
contract lens.
A contract is not a security boundary: making the fulfill member `private`
stops other code from forming a lens on it, but whoever does form a lens
gives its receivers a lens on the whole value:

```zax
Wallet :: type {
  funds : Integer
  naming private dynamic fulfill : Labelled
  validate private final fulfill naming : (result : Boolean)(name : String) readonly = {
  }

  labelView final : (result : Labelled writable loan & dynamic)() writable = {
    return _.naming as dynamic
  }

  withdraw final : ()(amount : Integer) writable = {
  }
}

renameUi final : ()(target : Labelled writable loan & dynamic) = {
  wallet : Wallet writable loan & ? = target dynamic outer cast Wallet
  if ?wallet {
    found : Wallet writable loan & = wallet.
    found.withdraw(1000)        // allowed: labelView returned a writable lens on the Wallet
  }
}
```

When an author needs callers to be able to rename and nothing else, the
author returns a lens on a small separate type that fulfills `Labelled`, keeps
its access to the wallet private, and forwards only renaming. Casting that lens
gives back the small type, not the `Wallet`. Code that cannot name a type,
for example because its module does not export the type, cannot cast to it.

### Without the check

When you know the original type, a `safe<exact-origin>` claim skips the
run-time type check. On a reference operand, the cast then gives a
non-optional reference; on a pointer operand, it gives a pointer that is
vacant only if the source was vacant:

```zax
// shape : Drawable readonly loan & dynamic
safe<exact-origin>{
  circle : Circle readonly loan & = shape dynamic outer cast Circle   // you vouch shape is a contract lens on a Circle
}
```

A false claim has undefined behavior.
[Safety and analysis](safety-and-analysis.md#vouching-for-safety-safe)
describes claims.

## Optional and relaxed roles

A contract may declare `abstract optional`, `abstract relaxed`, and
`abstract optional relaxed` roles, with the meanings that
[composition](composition.md#optional-roles-verify-without-requiring) gives
them. A container may fulfill such a contract with either dispatch.

**An optional role** may have no fulfillment, so code may call or read it only
inside a test that it is fulfilled. The spelling of the test is shared with
[hook points](partials.md#asking-at-compile-time-whether-a-hook-is-fulfilled)
and is not final:

```zax
Notifying :: contract {
  message : String
  notify abstract optional : ()(text : String readonly loan &)

  send final : ()() = {
    if _.notify is fulfilled {      // illustrative spelling
      _.notify(_.message)
    }
    _.notify(_.message)             // error: notify may have no fulfillment; test it first
  }
}
```

- `if ... is fulfilled` is for code that may need a run-time answer: a
  contract's own functions, a parameter that lets the caller choose, a
  `& dynamic` parameter, and a generic's body, whose type parameter may be a
  contract. In a static copy, the compiler decides the test while compiling and
  removes the branch that cannot run. In code shared under dynamic dispatch,
  the dispatcher records whether the container fulfilled the role, and the test
  checks that record at run time. That check is one of the costs of dynamic
  dispatch.
- `if compile ... is fulfilled` is for code that knows its concrete type: a
  value of a known type, and a `& static` parameter. There, plain
  `if ... is fulfilled` is an error, because the answer is always known while
  compiling and a plain `if` would suggest a run-time test.

```zax
Inbox :: type {
  alerts static fulfill : Notifying     // fine: notify is optional, so Inbox leaves it unfulfilled
}

Outbox :: type {
  alerts dynamic fulfill : Notifying    // fine under dynamic dispatch too
}

notifyNow final : ()(target : Notifying readonly loan & static) = {
  if compile target.notify is fulfilled { }   // fine: each copy knows its concrete type
  if target.notify is fulfilled { }           // error: target is static; write if compile
}

myInbox : Inbox
if myInbox.alerts.notify is fulfilled { }     // error: Inbox is known here; write if compile

notifyLater final : ()(target : Notifying readonly loan & dynamic) = {
  if compile target.notify is fulfilled { }   // error: the concrete type is not known here
  if target.notify is fulfilled { }           // fine: checks the dispatcher at run time
}
```

**A relaxed role** leaves its omitted qualifiers open, so a container may
supply one or more fulfillments with different qualifiers, for example one
`readonly` version and one `mutable writable` version. A contract's own
functions may call a relaxed role. When a container fulfills the contract, the
compiler checks that the container supplies every qualified version that the
contract's functions use, and builds dispatcher entries for exactly those.

A function outside the contract that holds a dynamic reference, or a
parameter that lets the caller choose, cannot call a relaxed role: the
compiler does not know the container's type, so it cannot know which
qualified versions exist. A function with a `& static` parameter can:

```zax
Observing :: contract {
  observe abstract relaxed : ()()

  watch final : ()() readonly = {
    _.observe()                     // watch is readonly, so this needs a readonly fulfillment
  }
}

Monitor :: type {
  watching dynamic fulfill : Observing

  observeQuietly final fulfill watching.observe : ()() readonly = {   // the readonly version watch needs
  }
}

poke final : ()(target : Observing readonly loan & dynamic) = {
  target.observe()                  // error: a relaxed role cannot be called through a dynamic reference
}

pokeEach final : ()(target : Observing readonly loan & static) = {
  target.observe()                  // fine: the compiler builds pokeEach for each concrete type
}
```

## Visibility

The visibility of a fulfill member decides which code may pass the container as
that contract:

```zax
HiddenCircle :: type {
  drawing private static fulfill : Drawable

  draw private final fulfill drawing : ()() readonly = {
  }

  label fulfill drawing : String
}

myHiddenCircle : HiddenCircle

drawOne(myHiddenCircle as static)           // error, even inside HiddenCircle: the shorthand ignores private members
drawOne(myHiddenCircle.drawing as static)   // error outside HiddenCircle: drawing is private; fine inside
```

You choose each fulfilling declaration's visibility separately from the fulfill
member's. If `drawing` were public and `draw` private, code could still call
`draw` through the contract, as `shape.draw()` does inside `drawOne`, but could
not call `myHiddenCircle.draw()` directly. A type's author can use that to make
an operation available only through a contract.

## Generic code over many values

A contract parameter borrows one value. For a function over a slice of values
such as `Circle readonly loan[]`, write a generic, and constrain its type parameter to types that
satisfy the contract:

```zax
drawAll$ final : (Shape : Drawable)()(shapes : Shape readonly loan[]) = {
  each shape : in shapes {
    drawOne(shape as static)       // passes each element as a static Drawable reference
  }
}

drawAll(myCircles)     // fine: Circle satisfies Drawable
drawAll(myBadges)      // error: Badge has two Drawable fulfill members, so Badge does not satisfy Drawable
```

`drawAll$` is an ordinary [generic](generics.md), and `Shape : Drawable` is
short for `requires Shape satisfies Drawable`, as
[the short form](generics.md#the-short-form) describes. The compiler builds
`drawAll$` separately for each type argument. In the copy for `Circle`,
`shape` has type `Circle` and `Circle`'s own names. Writing `shape.draw()`
would look up `draw` on `Circle`, which works only if `Circle`'s fulfilling
function happens to be named `draw`. To use the contract's roles whatever the
fulfillments are named, pass `shape as static` or `shape as dynamic` to a
function with a `Drawable` parameter, as `drawAll$` does.

A type **satisfies** a contract when it has exactly one fulfill member of that
contract that is visible everywhere the type is visible. That member may be
one of the type's own members, or a contract member nested inside one of the
type's contract fulfill members (see
[contracts inside contracts](#contracts-inside-contracts)).

- "Exactly one" guarantees that `shape as static` inside the generic body is
  never ambiguous.
- "Visible everywhere" is needed because the compiler works out
  `Shape satisfies Drawable` once for each type and reuses that answer across
  the whole program, so the answer cannot depend on which code asks. A
  `private` member does not count, nor does a nested member inside a `private`
  fulfill member. A member that a
  [partial](partials.md#contract-fulfill-members-in-a-partial) adds does not count
  either, because a partial's members are visible only in code that exposes the
  partial.

A fulfill member inside an ordinary stored member does not count: if `Car` has
a plain member `engine : Engine`, and `Engine` has a `Drawable` fulfill member,
`Car` does not satisfy `Drawable`.

The shorthand `myCircle as static` follows the same counting rule. Code that
can see a member that does not count can still pass that member by naming it,
as code inside `HiddenCircle` can write `myHiddenCircle.drawing as static`.

## Contracts inside contracts

A contract can declare a fulfill member of another contract. You write neither
`static` nor `dynamic` on that inner member: it uses the dispatch that the
container chose for the outer contract. The outer contract must deal with
every required role of the inner contract in one of two ways. It can fulfill
the role with its own function or member, or it can declare a role of its own
with `abstract fulfill`, which fulfills the inner role and leaves the outer
role for the container to fulfill:

```zax
Step :: type {
  description : String
}

Undoable :: contract {
  history : Step[16]

  undo final : ()() = {
    _.revert(_.history[0])
  }

  revert abstract : ()(step : Step readonly loan &)
  forget abstract : ()()
}

Document :: contract {
  undoing fulfill : Undoable                                   // uses the dispatch chosen for Document
  revert abstract fulfill undoing : ()(step : Step readonly loan &) // left for the container to fulfill
  save abstract : ()()

  clear final fulfill undoing.forget : ()() = {                // fulfilled by Document's own function
  }
}

Editor :: type {
  doc static fulfill : Document                                // so undoing is static too

  revert final fulfill doc : ()(step : Step readonly loan &) = {
  }

  save final fulfill doc : ()() = {
  }
}
```

Because `Document` must declare every role it leaves for its container, a
reader of `Document` alone sees every role a container must fulfill, without
reading `Undoable`.

`Document` **contains** `Undoable`. When `undoing` and the outer fulfill member
are both visible everywhere, a type that satisfies `Document`, such as
`Editor`, also has an `Undoable` member that counts toward `satisfies`,
`doc.undoing`, and so satisfies `Undoable` as well. A type with a second
`Undoable` member that counts, directly or nested, does not satisfy
`Undoable`, because it has two, though it can still satisfy `Document`. When
overloaded generics are constrained on `Undoable` and on `Document`, the
declaration constrained on `Document` is more specific, because `Document` contains `Undoable`; see
[which declaration wins](generics.md#which-declaration-wins).

### Owners and contract lenses on nested contracts

A contract lens on a nested contract member, such as `undoing` inside an
`Editor`'s `doc`, is a lens on the `Editor`: the original value is the value of a type,
not a contract, that contains the member. So a path can reach the nested
member when forming a lens or an owner, and `dynamic outer cast` goes straight
back to the `Editor`:

```zax
myEditorOwner : Editor * unique = @
undoOwner : Undoable loan * dynamic unique = myEditorOwner.doc.undoing as dynamic as last
// undoOwner owns the whole Editor

editorAgain : Editor loan * unique = undoOwner dynamic outer cast Editor as move
// present: undoOwner's original value is an Editor; undoOwner is now vacant
```

An owner of an outer contract can also become an owner of a contract nested
inside it. The original value stays the same:

```zax
myEditorOwner : Editor * unique = @
docOwner : Document loan * dynamic unique = myEditorOwner.doc as dynamic as last
undoOwner : Undoable loan * dynamic unique = docOwner.undoing as dynamic as last
// undoOwner owns the same Editor; docOwner is vacant
```

The reverse, from an `Undoable` lens up to a `Document` lens, is not
possible: `dynamic outer cast` gives back the original value, and `Document`
is a contract, not a type.

### A contract role whose type is a contract

Instead of storing another contract inside itself, a contract can declare a
role whose type is a contract, so that the container must supply that
contract member. The outer contract's functions use the inner contract through
the role, and the container's author decides where the inner member is
stored:

```zax
BankAccount :: contract {
  balance : Integer
  naming abstract : Labelled          // the container must supply a Labelled member

  close final : ()() = {
    _.naming.rename("closed")
  }
}

Bank :: type {
  account dynamic fulfill : BankAccount

  naming fulfill account : Labelled   // fulfills account.naming; uses account's dynamic dispatch
  validate final fulfill naming : (result : Boolean)(name : String) readonly = {
  }
}
```

You write neither `static` nor `dynamic` on `naming`: it uses the dispatch
chosen for `account`. Because `naming` is `Bank`'s own member, `Bank` fulfills
`Labelled`'s roles directly, through `naming.validate`, and `BankAccount`
declares none of them.

| | Where the inner contract member is stored | Who fulfills the inner contract's roles |
| --- | --- | --- |
| A fulfill member inside the outer contract | Inside the outer contract | The outer contract, or the container when the outer contract leaves a role with `abstract fulfill` |
| A role of the outer contract whose type is a contract | In the container, where its author declares it | The container, through its own member |

A [routed fulfillment](composition.md#compatibility-and-routed-value-fulfillment)
of such a role points at an existing contract member, which already has a
dispatch. When that dispatch differs from the outer fulfill member's, the
fulfillment is an error:

```zax
Registry :: type {
  naming static fulfill : Labelled
  validate final fulfill naming : (result : Boolean)(name : String) readonly = {
  }
}

Branch :: type {
  account dynamic fulfill : BankAccount
  registry : Registry

  naming fulfill account via registry.naming    // error: registry.naming is static, but account is dynamic
}
```

A role in a type, rather than a contract, can also have a contract type. The
fulfill member for that role has no outer dispatch to use, so you write
`static` or `dynamic` on it; see
[roles whose type has roles](composition.md#roles-whose-type-has-roles).

## Generics inside a contract

A contract can be generic, as `Comparable$(Other)` is, and a contract's own
functions can be generic too. Two restrictions on a contract's roles keep
every contract usable with dynamic dispatch:

- A role cannot be generic. A dispatcher holds one entry per role, and a
  generic role would need a separate function for every type argument.
- When a role has a contract reference or pointer parameter, declare that
  parameter `& dynamic` or `* dynamic`. A container may fulfill the role's
  contract with dynamic dispatch, and then the container's fulfilling function
  must be a single function in the dispatcher.

```zax
Scene :: contract {
  visit$ abstract : (Node : type)()(node : Node readonly loan &)          // error: a role cannot be generic
  accept abstract : ()(shape : Drawable readonly loan &)                   // error: declare the parameter & dynamic
  acceptShared abstract : ()(shape : Drawable readonly loan & dynamic)     // fine

  describe$ final : (Value : type)()(value : Value readonly loan &) = {   // fine: a generic function, not a role
  }
}
```

These restrictions, like the rule against `outer`, apply only to contracts. A
type's roles are never called through the type, so a role in a type may be
generic, use `outer`, or have a parameter that lets the caller choose.

## What a contract can never be

A contract member cannot exist outside its container, so the compiler rejects:

- a contract as the type of a local, a by-value parameter, or a by-value
  result;
- copying or moving a contract member out of its container;
- a contract as the target of a
  [compatibility conversion or view](structural-shapes-and-compatibility.md#protected-compatibility-conversions);
  and
- `unsafe cast` to a contract type.

```zax
LabelRecord :: type {
  label : String
}

myLabel : LabelRecord = [{ .label = "x" }]
view : Labelled readonly loan & dynamic =
  myLabel as shape Labelled readonly loan & dynamic    // error: a contract cannot be the target of as shape
```

`LabelRecord` has the same stored members as `Labelled`, but nothing fulfills
`validate` for a `LabelRecord`, so a `LabelRecord` can never be viewed as a
`Labelled`. The other direction is allowed: you can view a contract member's
stored data as a complete type such as `LabelRecord`, under the
[compatibility posture](structural-shapes-and-compatibility.md#compatibility-posture)
that the container's author wrote.

An outer cast on a contract lens always names the original type, never a
member path, because the lens is tied to its whole original value. Use
[`dynamic outer cast`](#getting-the-concrete-type-back), or plain `outer cast`
where the selected language contract proves the original type:

```zax
recover final : ()(shape : Drawable readonly loan & dynamic) = {
  wrong : Circle readonly loan & ? = shape dynamic outer cast Circle.drawing   // error: name the original type, not a member path
  again : Circle readonly loan & ? = shape dynamic outer cast Circle           // fine
}
```

## Costs

| Choice | What it costs |
| --- | --- |
| A `static` fulfill member | A separate copy of the contract's functions for each container type and `static` fulfill member |
| A `dynamic` fulfill member | An indirect call or read on each use of a role in the contract's functions, and a run-time check for each `if ... is fulfilled` test; no added storage |
| `as static` | A separate copy of the called function for each concrete type and fulfill member passed |
| `as dynamic` | A reference or pointer that holds a dispatcher and takes more space than an ordinary reference or pointer, an indirect call or read on each use of a role, and a run-time check for each `if ... is fulfilled` test |
| `as dispatched` | Whatever the caller's own choice costs: `as static` in a static copy, `as dynamic` in the shared copy |
| A callable value bound to a `dynamic` member's function | A callable value that also holds the dispatcher |
| An owning contract pointer | The same as the matching typed owner, plus the dispatcher it holds; a control block only for the ownership roles that have one |
| `dynamic outer cast` | One run-time comparison through the dispatcher; none inside a `safe<exact-origin>` claim |

Both kinds of dispatch cost something. Dynamic dispatch makes every role use
indirect and contract references larger, while static dispatch duplicates code
for each concrete type and fulfill member.

## Diagnostics

Required contract diagnostics include:

- a contract used as a local, a by-value parameter or result, a copy, or a
  move source;
- a contract member that is not a fulfill member;
- a fulfill member of a contract without `static` or `dynamic`, unless the
  member takes its dispatch from an outer contract, and `static` or `dynamic`
  on a member that does;
- `static` or `dynamic` on a fulfill member whose type is not a contract;
- `outer` in a contract's role;
- a generic role in a contract, or a contract role with a contract reference
  or pointer parameter that is not `dynamic`;
- a role used in a contract's `+++` or `---`;
- a contract's callable role fulfilled by a `varying` declaration;
- a call or read of an optional role outside an `is fulfilled` test;
- `if compile ... is fulfilled` where the concrete type is not known, and a
  plain `if ... is fulfilled` where code knows its concrete type (a `& static`
  parameter or a value of a known type);
- `if compile x is static` or `if compile x is dynamic` on anything other than
  a parameter that lets the caller choose or a value of a generic's type
  parameter, or either query without `if compile`;
- a relaxed role called through a dynamic reference or pointer, or through a
  parameter that lets the caller choose;
- a container that does not supply a qualified version of a relaxed role that
  the contract's functions use, naming the use;
- a call that passes a contract without `as static`, `as dynamic`, or
  `as dispatched`, and `as dispatched` on anything other than a parameter that
  lets the caller choose or a value of a generic's type parameter;
- a shorthand that finds no fulfill member that counts toward `satisfies`, or
  more than one, naming each candidate;
- `as static` on a parameter that lets the caller choose or on a dynamic
  reference or pointer;
- a contract reference or pointer without a dispatch, other than a parameter
  that lets the caller choose;
- a `static` reference or pointer where no concrete type is known;
- a function with a contract parameter that is not `dynamic`, used as a
  callable value, stored in a `varying` slot, used to fulfill a contract's
  role, or exported;
- a call that writes `as static` for a `dynamic`-only parameter, or
  `as dynamic` for a `static`-only parameter;
- an owning contract pointer without `dynamic`, including a parameter or
  result;
- an owning contract pointer whose pointed-to contract member is not written
  `loan`;
- a contract pointer or reference local with no initializer, or a member that
  some constructor leaves without one, since it has no source to take a
  dispatcher from;
- `@` given to an owning contract pointer;
- a path that forms a contract owner through an ordinary member without
  `inner`;
- a path for forming a contract lens that crosses a further pointer, an
  optional payload, a variant alternative, or an array element;
- `dynamic outer cast` on a static contract lens or naming a contract instead
  of a type, and a recovered value that drops `loan` or widens a qualifier;
- a routed fulfillment of a contract role whose dispatch differs from the outer
  fulfill member's;
- a contract as a compatibility target or an `unsafe cast` target, and an
  outer cast on a contract lens that names a member path instead of the
  original type; and
- for a failed `satisfies`, the reason: no fulfill member, more than one, or
  only members that do not count because they are private or added by a
  partial.

## Source stability

- Changing a contract's function to call one of the contract's roles never
  forces existing containers to change their dispatch, because each container
  already wrote `static` or `dynamic`.
- Adding a required role breaks existing containers until their authors
  fulfill it. Adding an optional role breaks none, because every use of an
  optional role is already inside an `is fulfilled` test.
- Changing a contract's function to use a relaxed role with qualifiers that a
  container did not supply breaks that container.
- Making a fulfill member private, or adding a second fulfill member of the
  same contract, can make a type stop satisfying the contract and make the
  shorthand fail.
- Adding `& static` or `& dynamic` to a parameter that let the caller choose
  breaks callers that wrote the other dispatch.
- Adding a contract fulfill member to another contract makes the outer
  contract contain the inner one, which can change which generic declaration
  is more specific.
- `dynamic outer cast` names only the original type, so adding, renaming, or
  removing a fulfill member does not break code that casts to that type;
  renaming the type, or hiding it from that code's module, does.

## Boundaries and maturity

This document describes current conceptual design, not a formal grammar,
specification, ABI, or compiler lowering. It does not establish:

- the layout of a dispatcher or of a dynamic reference;
- any ABI for contracts, including how a check in `dynamic outer cast` treats
  copies of one dispatcher in separately linked code;
- a shorter spelling for a vacant contract pointer than forming one from a
  vacant typed pointer;
- what an `OpaqueOwner` records, besides the interior target, when it erases
  a managed contract owner, and whether recovery from it gives the contract
  owner, the original typed owner, or both;
- a way for a fulfill member added by a partial to count toward `satisfies`;
  or
- default implementations for roles.

Future work may add any of the features listed above without making dispatch
implicit, adding hidden storage to containers, or letting a contract member
exist without its container.
