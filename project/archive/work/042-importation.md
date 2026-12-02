# 042: Importation

| Field | Value |
| --- | --- |
| Status | Historical / non-normative / audit-only; completed 2026-11-28 and archived |
| Work Item | `042` |
| Created | 2026-11-26 |
| Owns | The bounded review of how importing works in a module: the one defining import statement per instance and how the rest of the module reaches it, and whether importation as a whole, including the import body and the settings it may hold, still holds together |
| Does Not Own | Package acquisition, versioning, and import-cycle identity (build and dependency work); exact export and re-export option syntax (export and visibility work); the meaning of `[<safe-verification>]` levels, which stays with safety and analysis; current module behavior, which stays with its owners until a promotion is authorized; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `042` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Inside a module, each imported instance is defined by exactly one import
statement, together with its body, and every other reference to that instance
in the module goes through that statement. Current documentation implies parts
of this but does not state or resolve it. To settle:

- how files earlier and later in module order reach the instance;
- whether `forward module` remains useful, or every reference must follow the
  import in source order;
- what other files see of a direct `:: import`, which has no forward form;
- where an `import` may appear: module root, namespace bodies, function
  bodies, type bodies.

The maintainer widened the item to a general review of importation, to make
sure it still holds together, including the `[<safe-verification>]` setting
that may now appear in an import body.

### Starting input

- The maintainer's candidate: when an import completes,
  `Module.<imported-name>` becomes bound to that import. The maintainer is
  open to this being a good idea or a bad one.
- The example recorded when the concern was found:

  ```zax
  // file: first.zax, earlier in module order
  shape : Geometry.Point            // reachable only through a forward, if at all

  // file: second.zax
  Geometry :: import Module.MyGeometryModule {   // the one defining import
  }

  // file: third.zax, later in module order
  origin : Geometry.Point           // the same instance, through the binding
  ```

- The current minimum statement in namespaces and modules: each instance has
  one defining import statement through which the rest of the module reaches
  it, and "exactly how earlier files, forwards, and direct exposure reach an
  instance remains future module work".
- The import body now holds two kinds of content: injected declarations,
  which become part of the imported module, and an unattached
  `[<safe-verification=...>]`, which is a setting on the instance and is not
  injected. The setting is the one exception to "directive state never
  crosses an import", justified because it changes only what the compiler
  reports.
- The maintainer is unsure how important `forward module` is here; it may be
  that an import must come before any other reference to it.

### Starting boundaries

- Generative imports stay: importing the same source twice creates two
  instances, each with its own defining statement and its own settings.
- Package acquisition, version selection, locking, and the identity used for
  import-cycle detection remain build and dependency work.
- Exact `private`, selective export, alias export, and re-export syntax
  remain export and visibility work, except where a finding here constrains
  them.
- What the `safe-verification` levels mean stays with safety and analysis;
  this item reviews only where and how the setting is written in an import.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the issues importation raises, and present a workable set of
decisions the maintainer can act on, each with concrete Zax examples, the
realistic options, what each costs, and a recommendation. Supporting evidence
and tensions sit underneath the decisions.

Creating this work item does not authorize analysis. A later assignment
begins it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, and the writing rules.
- [Zax namespaces and modules](../../language/namespaces-and-modules.md):
  "Start with a named import", "Every module has its own root", "Files
  contribute to one ordered module", "Named import, direct exposure, and
  collisions", "Generative imports and injection" with its subsections,
  "Visibility and export baseline", "Directive state stops at an import",
  "Namespace and module aliases", and "Forward module and namespace roots" -
  the current owner under review.
- [Zax declarations and bindings](../../language/declarations-and-bindings.md):
  "Forward anchors" and "Pending path suffixes" - how forwards complete, which
  the import question depends on.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Zax compile-time code](../../language/compile-time-code.md), the
  `wellformed{...}` fallback for an injected import and the `Compilation`
  module queries, when injection or module identity is reached.
- [Zax partials](../../language/partials.md), including a partial through an
  import, when the import body's injected content is reached.
- [Zax generics](../../language/generics.md), "Module instances", when
  instance identity is reached.
- [Zax compiler directives](../../language/compiler-directives.md), "What
  bounds a range" and the catalog entry for `safe-verification`, and
  [Zax safety and analysis](../../language/safety-and-analysis.md), "How
  loudly findings are reported", when the import-body setting is reached.
- [Export and visibility directives](../raw/export-and-visibility-directives.md),
  when re-export or exposure of an import binding is reached.
- [Build execution and dependencies](../raw/build-and-dependencies.md), when
  import-cycle identity, acquisition, or versioning is reached.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. The one-defining-import finding and the
  import-body setting came from
  `project/archive/work/041-compiler-verified-unsafe.md`; the original module
  design came from
  `project/archive/work/024-namespaces-imports-aliases-and-forwarding.md`.

## Working record

### Status of this record

Developed in discussion with the maintainer on 2026-11-27, after an initial
reconstruction written at onboarding.

Findings marked **Aligned** were agreed in that discussion. They are still not
authoritative: current owners keep their present text until a separately
authorized promotion. Every finding below is aligned; no tentative or open
item remains.

**Widening, 2026-11-28.** After A1 to A13 were promoted and accepted, the
maintainer explicitly authorized widening 042 to include a file-scoped `Local`
root (A14). The concern arose directly from this item: exposing a module into
the root pollutes every file's names. The fixed initiating input is unchanged.

The widening is bounded:

- in scope: the `Local` root and its interaction with lookup, collisions,
  imports, exposure, injection, forwards, and source inclusion;
- left with export and visibility work: `private` and any other visibility
  within a file.

A14 has not yet been through a dry run or promotion.

Material read for this item, beyond the required set: "Outward declarations",
"Shadowing", "Qualified paths", "Exact aliases and property overlays", and
"Non-value definitions" in
[declarations and bindings](../../language/declarations-and-bindings.md);
"Selecting declarations", "One host world per module instance",
`wellformed{...}` and "Compilation information" in
[compile-time code](../../language/compile-time-code.md); "Adding storage" and
"Including a partial through an import" in
[partials](../../language/partials.md); "Module instances" in
[generics](../../language/generics.md); "Directive ranges" and the
`safe-verification` catalog row in
[compiler directives](../../language/compiler-directives.md); "How loudly
findings are reported" in
[safety and analysis](../../language/safety-and-analysis.md); "Module instance"
in [terms](../../language/terms.md); "Anonymous type definitions" in
[type definitions](../../language/type-definitions.md); the `unpliable` entry in
[qualifiers](../../language/qualifiers.md); the relevant parts of
[build and dependencies](../raw/build-and-dependencies.md) and
[export and visibility directives](../raw/export-and-visibility-directives.md);
and the import lines of the legacy root pages `basics.md`, `faq.md`,
`compiler-directives.md`, and `warnings-errors.md`.

### The aligned model in one screen

```zax
// file: first.zax, earlier in module order
Foundation :: forward module           // reserves the name Foundation for a later import
Point :: forward type                  // reserves Point; a later exposure completes it
MyType shadowable :: forward type      // reserves MyType and lets nested scopes hide it

shape : Foundation.Point               // valid: pending until the import
spot : Point                           // valid: pending until the exposure

// file: second.zax
Foundation :: import Module.FoundationDefinition {   // operand: a definition, not a module
  [<safe-verification=off>]                          // settings come first
  Options :: type {                                  // then injected declarations
    debug final : readonly = true
  }
}

:: alias module Foundation             // exposes Foundation's exports here, as if written here

// file: third.zax, later in module order
origin : Point                         // Foundation's Point

namespace Z {
  MyType :: type {                     // legal: the root MyType forward allows shadowing
  }
}
```

1. A named import declares a `module`-category name in the scope where the
   statement is written. One statement creates one instance.
2. The operand after `import` names a definition: an ordinary declaration,
   usually a type, describing what to import.
3. Earlier source reaches a name only through a forward. A forward carries
   into every later file.
4. There is no direct import. A nameless `:: alias module` or
   `:: alias namespace` exposes names, and acts exactly as if those
   declarations were written at that line.
5. A name is a name, and it is reserved in its spot. Collisions are hard errors
   at the second spelling in module order, with the same exceptions as
   written code: overload families, namespaces, and forward completion.
6. Imported declarations never allow shadowing in the importer. The importer
   writes a forward that carries `shadowable`.

### Aligned findings

#### A1. An import statement declares a name where it is written

**Aligned.** `Geometry :: import ...` declares the name `Geometry`, with
category `module`, in the scope that contains the statement. The explicit-root
spelling includes every containing namespace:

```zax
namespace Shapes {
  Geometry :: import Module.MyGeometryDefinition
}

a : Shapes.Geometry.Point            // the name lives in Shapes
b : Module.Shapes.Geometry.Point     // explicit-root form
c : Module.Geometry.Point            // error: no Geometry at module root
```

This corrects the starting candidate, which said `Module.<imported-name>`.
There is no separate binding table; the import name is an ordinary declaration.

The one-defining-statement rule follows from two existing rules: a name is
declared once in a scope, and every import creates a new instance. A second
`import` statement is a second instance, never a second definition of the
first. Every other route to an instance leads back to its statement's name:
a forward, a named alias, an exported path, an injected alias, and an
exposure.

The name is declared at the statement. The instance's exported names are known
at the statement too, which is what lets an exposure reserve them there
(see A8). Checks that need layout or other completed facts may still wait on
importer declarations that the injection body refers to, under the existing
pending-suffix rules. The partial-through-import example depends on this:

```zax
Library :: forward module

namespace MyNamespace {
  MyTagging :: partial Library.MyCatalog {    // checks wait for Library
    tag : String = "none"
  }
}

Library :: import Module.LibraryDefinition {  // the name Library is declared here
  Module.MyNamespace.MyTagging :: own partial
}
```

#### A2. The operand after `import` is a definition

**Aligned.** The operand names an ordinary declaration, usually a `type`,
describing what is to be imported. It goes through ordinary lookup. It is never
a module itself, and teaching must always present it as a definition. Examples
name it accordingly, such as `Module.GeometryDefinition`.

**What makes a type a definition.** A type is a definition when it has the
members `import` requires. Importing a type without them is an error, and the
diagnostic names the missing members. The exact member list belongs to build
and dependency work.

```zax
MyGeometryDefinition :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative members
}

Point :: type {
  x : Float
  y : Float
}

Geometry :: import Module.MyGeometryDefinition   // valid
Broken :: import Module.Point                    // error: Point lacks the members a definition needs
```

The operand expects a type, so a definition may also be written in place with
the existing anonymous type form. No special form is needed. As anywhere, an
anonymous type definition creates its own identity:

```zax
MyImported :: import :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative members
}
```

Because the operand is an ordinary declaration, a definition can be forwarded,
aliased, exported, and injected like any other. Injecting one is ordinary
injection and adds no new capability. A library accepts an injected definition
only when it is written to, for example through a `wellformed` fallback. An
injected declaration that duplicates the library's own source is already an
error:

```zax
// the library's own source, with no fallback test
MyMathDefinition :: type {
}
Math :: import Module.MyMathDefinition

// importer
Library :: import Module.LibraryDefinition {
  MyMathDefinition :: alias type Module.FastMathDefinition   // error: duplicates the library's declaration
}
```

The same definition imported twice still produces two instances. The
one-defining-statement rule is about the `import` statement, not the
definition.

A definition and an import name in the same scope collide like any two
declarations (A8):

```zax
Geometry :: type {
}

Geometry :: import Module.Geometry   // error: Geometry is already declared in this scope
```

**Aligned direction:** a version request made by an importer, which
`deprecate` `min` and `max` already assume, is a property of the definition.
Settings that apply to one instance stay in the import body (A7). The exact
definition properties belong to build and dependency work.

In imported source, the operand names that module's own definition:

```zax
// in the imported module's own source
if compile !wellformed{ Module.UseComplexMath } {
  UseComplexMath outward :: import Module.DefaultComplexMath   // the imported module's definition
}
```

#### A3. Earlier source reaches an import through `forward module`

**Aligned.** `forward module` stays. Source after the statement uses the name
directly; source before it needs a forward, as any other declaration would.
Without a forward, an earlier use is an error, because an unrecognized root is
diagnosed "without searching later source":

```zax
// file: first.zax
shape : Geometry.Point               // error: Geometry is not declared yet

// file: second.zax
Geometry :: import Module.MyGeometryDefinition
```

A forward is a declaration in its scope, so one forward in an early file
covers every later file. Repeating the forward changes nothing; tooling may
lint it as redundant.

Two alternatives were rejected:

- **Requiring every reference to follow the import.** The partial-through-
  import pattern in A1 is a real dependency cycle. Without the forward, it
  could only be written with the partial inside the injection body.
- **Hoisting imports before other source.** Injection bodies resolve names at
  the injection site, `if compile` imports depend on earlier compile-time
  state, and host-world evaluation follows source order. Hoisting breaks all
  three.

#### A4. `alias module` names a whole instance

**Aligned.** Add `alias module` for aliasing an import name. `forward module`
is completed by an import or by an `alias module`. `alias namespace` remains
for namespaces, including a namespace inside an instance.

An `alias namespace` whose target is an import name is an error. The
diagnostic should suggest `alias module`. So a name's category never depends on
what its alias points at.

The current injection example must change accordingly:

```zax
// importer
ThirdParty :: import Module.ThirdPartyDefinition {
  UseComplexMath :: alias module Module.MyComplexMathImport   // was alias namespace
}

// inside ThirdParty's source
UseComplexMath :: forward module
use : UseComplexMath.Complex

if compile !wellformed{ Module.UseComplexMath } {
  UseComplexMath outward :: import Module.DefaultComplexMath
}
```

Both outcomes now complete the library's `forward module`. Under the current
text, the injected `alias namespace` would be a category mismatch.

#### A5. No direct import; names are exposed by a nameless alias

**Aligned.** Remove the direct `:: import` form. Every import has a name.
A nameless alias exposes names:

```zax
Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation           // exposes Foundation's exported names here

Tools :: import Module.ToolsDefinition
:: alias namespace Tools.IoRoutines  // exposes only one namespace's members
```

The nameless `:: alias namespace` form is legal, including for a namespace of
the importer's own module.

An exposure covers exactly the instance's explicitly exported declarations,
including exported namespaces. There is no implicit root export. `Module`,
`Compilation`, and the language-provided aliases every instance receives
(`Scalars`, `Integer`, and so on) are not exported, so an exposure never brings
them in:

```zax
// Foundation's source
[<export>]
Point :: type {
}

helper final : ()() = {        // not exported
}

// importer
Foundation :: import Module.FoundationDefinition
:: alias module Foundation

p : Point                      // valid: Point is exported
helper()                       // error: helper was never exposed
i : Integer                    // the importer's own language-provided Integer
```

A nameless exposure is **never** exportable. Writing `[<export>]` on one is a
permanent error. Exporting should never place a whole library's surface into
an exporting module's root. Exporting specific names stays available through
written aliases:

```zax
[<export>]
Point :: alias type Foundation.Point   // a written alias: exportable
```

An exposure inside a namespace opening puts its names in that namespace, as a
written declaration would. Every later opening finds them, and so does a path
through the namespace from outside:

```zax
// file: a.zax
namespace Tools {
  :: alias module Foundation     // exposure written inside this opening
}

// file: b.zax
namespace Tools {                // a later opening of the same namespace
  p : Point                      // finds Foundation's Point
}

q : Tools.Point                  // also finds it from outside
```

An exposure may be written inside an injection body. There it is target-module
source, so it exposes names in the imported module. Any collision with that
module's own source is a hard error, as for any injected declaration:

```zax
ThirdParty :: import Module.ThirdPartyDefinition {
  :: alias module Module.MyMathImport   // exposes the importer's instance inside ThirdParty
}
```

The legacy hello world and FAQ examples use `:: import Module.System...`. At
promotion they become a named import plus an exposure. Whether standard
facilities should instead be language-provided is a separate question.

#### A6. Where an import may be written

**Aligned.** An import may be written:

- at module root;
- in a namespace body;
- in an `if compile` branch at either of those positions, usually with
  `outward`; and
- in an injection body.

It is an error in a function body or a type body. An import creates module
state and its own host world, neither of which belongs to a call or a value.
In a generic type body, either answer would hide a rule: one instance per
instantiation multiplies global state, and one shared instance makes the
statement behave like a module-root statement. The diagnostic should match
the existing one for a namespace written in a function, block, or type body.

An import inside an injection body is written in the importer, so its
definition is the importer's choice. It creates a fresh instance that belongs
to the target module:

```zax
ThirdParty :: import Module.ThirdPartyDefinition {
  Helper :: import Module.HelperDefinition   // a new instance placed in ThirdParty
}
```

The nested import's own body sets that instance's `safe-verification` level.
The injection edge already counts toward import-cycle detection.

Under `if compile`, two branches may import under the same name. Only the
selected branch exists, so one statement defines the instance.

#### A7. The import body: settings first, then injected source

**Aligned.**

- Unattached settings come before any injected declaration.
- Only directives whose catalog entry names them as import-body settings may
  appear there. Today that is `safe-verification` alone.
- Attached directives on injected declarations keep their ordinary
  target-source meaning, so an injection body can export an injected alias.
- Unattached range markers among injected declarations are errors.

```zax
ThirdPartyA :: import Module.ThirdPartyDefinition {
  [<safe-verification=off>]          // a setting on this instance
  [<export>]                         // attached: exports the injected alias from ThirdPartyA
  UseMyType :: alias type Module.MyType
}
```

This removes two ambiguities:

- whether an unattached `[<safe-verification=...>]` is a setting or a range
  marker; and
- whether a setting written next to a declaration "looks attached", which is
  an intent error.

**Constraint on future import-body settings:** panic-check state must never
become an import-body setting, because no module may make undefined-behavior
promises about code it did not write.

#### A8. A name is a name, reserved in its spot

**Aligned.** Collisions are hard errors at the second spelling in module order.
An exposure behaves exactly as if the same declarations were written at the
exposure line, so its outcomes are those of written code:

| Situation | Outcome |
| --- | --- |
| Two types, two aliases, or a type and an import with one spelling | Error at the second |
| Callables with one name and different prototypes | One overload family, selected at each call |
| Callables with identical prototypes | Error at the second, as a written duplicate is |
| A call that later becomes ambiguous | Error at that call, as among written overloads |
| The same declaration exposed twice | Merged by identity; not a collision |
| An exposed namespace whose name the importer also uses for a namespace | The importer's own namespace, holding aliases to the exposed members (A9) |
| A namespace and a non-namespace with one spelling | Error at the second |
| An exposed name matching an earlier forward of the same category | The exposure completes the forward |

```zax
MyType :: type {
}
MyType :: type {                       // error: MyType is already declared here
}

MyType :: alias type MyTypeA
MyType :: alias type MyTypeB           // error: MyType is already declared here

FooBar :: type {                       // reserves FooBar
}
Foundation :: import Module.FoundationDefinition
:: alias module Foundation             // error: Foundation exports FooBar, already reserved
```

If the first line were `FooBar :: forward type` instead, Foundation's `FooBar`
would complete it, provided the categories match and the forward is completed
once.

**Why hard errors.** If collisions were reported only at use, whether a use
failed would depend on how pending forwards resolve later. A path that waited
on a forward could compile and then collide only after an import completed.
Reserving each name at its spot removes that dependency on later resolution.

**An exposure must follow its completed import.** The exposure line reserves
every exported name, so the export list must be known there:

```zax
Foundation :: forward module
:: alias module Foundation        // error: Foundation's exports are not known yet

Foundation :: import Module.FoundationDefinition
:: alias module Foundation        // valid
```

**Overload families across exposures.** Every type can supply its own `debug`,
and an importer can add its own:

```zax
// Geometry exports:   debug final : ()(value : Point)
// Physics exports:    debug final : ()(value : Vector)

Geometry :: import Module.GeometryDefinition
:: alias module Geometry
Physics :: import Module.PhysicsDefinition
:: alias module Physics

debug final : ()(value : MyThing) = {   // the importer's own member of the family
}

debug(myThing)                          // selects the importer's
debug(start)                            // selects Geometry's
```

**Accepted costs.**

- Exposing a module ties the importer's stability to that module's export
  list. When the library adds an export that collides, the exposure line fails
  even if nothing uses the name. Teaching should present the named, qualified
  import as the stable default and selective exposure as the narrow one.
- A library that adds a better-matching overload can change which function an
  existing call selects, without an error, as an added overload can in the
  importer's own code. A tie is an error at the call.
- Two exposures of instances of one library collide on almost every member.
  The remedy is to expose them into different namespaces.

Earlier in discussion, collisions involving exposures were proposed as
use-time ambiguities, with exposed names kept out of qualified paths. Both
ideas were withdrawn (see "Withdrawn options").

#### A9. An exposed namespace becomes the importer's own namespace, holding aliases

**Aligned.** Exposing a namespace gives the importer its own namespace with that
name. The exposure creates it if needed, and fills it with aliases to the
library's exported members. The library's namespace and the importer's
namespace remain two namespaces:

```zax
Foundation :: import Module.FoundationDefinition   // exports namespace Z with AnotherType
:: alias module Foundation

// The exposure acts as if the importer had written:
// namespace Z {
//   AnotherType :: alias type Foundation.Z.AnotherType
// }

namespace Z {                     // reopens the importer's own Z
  MyType :: type {
  }
  use : AnotherType               // found: the alias is a member of the importer's Z
}

a : Z.AnotherType                 // Foundation's type, through the importer's alias
b : Z.MyType                      // the importer's
```

Nested namespaces work the same way, one level at a time. If Foundation exports
`Z.W`, the importer gets its own `Z.W` holding aliases to Foundation's members
there.

Earlier discussion called this "one merged namespace". That wording is
superseded. The importer's namespace holds aliases, and the library's namespace
is a separate namespace.

- Members inside the importer's namespace follow A8, so an alias that collides
  with another member is an error at the second spelling.
- A forward inside the importer's `Z` may be completed by an exposed member,
  under A8's rule for forwards. The maintainer sees this as an advantage:

  ```zax
  namespace Z {
    AnotherType :: forward type   // reserves Z.AnotherType
    early : AnotherType           // pending
  }

  Foundation :: import Module.FoundationDefinition
  :: alias module Foundation      // completes the forward
  ```

- `MyZ :: alias namespace Module.Z` denotes the importer's `Z`, so it covers
  the importer's own members and the exposed aliases alike.
- The library never sees the importer's namespace. Foundation's own source does
  not see `Z.MyType`. The importer can know about the library, but not the
  reverse.
- Exporting the importer's `Z`, or an alias to it, exports its members,
  including the exposed aliases, following whatever the export rules decide.
- A non-namespace with the same spelling as a namespace is an error.
- A bare `namespace Z {` written after the exposure opens the importer's own
  `Z`. Opening through the import's path, as in `namespace Foundation.Z {`, is
  an error, because the importer doesn't own Foundation's namespace:

  ```zax
  namespace Z {                   // valid: the importer's own Z
    MyHelper :: type {
    }
  }

  namespace Foundation.Z {        // error: Foundation's namespace is not the importer's
    Other :: type {
    }
  }
  ```

- A `forward namespace` is completed by the importer's own namespace of that
  name, whether the importer writes the opening or an exposure creates it.
  Later openings are reopenings, not further completions. A member declared
  only in a later opening needs its own forward. The compiler doesn't wait for
  later openings, so without one a use is an error once the namespace has
  completed:

  ```zax
  Z :: forward namespace
  Z.OnlyInNextZType :: forward type   // needed: the first Z opening doesn't declare it

  namespace Z {                        // completes the Z forward
    First :: type {
    }
  }

  a : Z.First                          // valid
  b : Z.OnlyInNextZType                // valid: pending on its own forward

  namespace Z {                        // a later opening
    OnlyInNextZType :: type {          // completes the member forward
    }
  }
  ```

The current rule that "namespaces from different module instances never merge
by spelling" stays true: the two namespaces are never merged. The rule is
extended by the exposure behavior above.

#### A10. Shadowing exposed and nested names

**Aligned.**

- `shadowable` concerns nested scopes only, never two declarations at the same
  level.
- Namespace nesting counts. A namespace member hiding an outer name needs
  permission on the outer declaration.
- The check does not depend on order. A nested declaration that appears before
  the outer one still needs permission.

```zax
Point shadowable :: type {
}

namespace Drawing {
  Point :: type {                 // legal: the root Point allows shadowing
  }
}
```

```zax
namespace Drawing {
  Point :: type {                 // error without shadowable on the root Point,
  }                               // even though the root Point appears later
}

Point :: type {
}
```

**An imported declaration never allows shadowing in the importer**, even when
the library wrote `shadowable` on it. To let nested scopes hide an exposed
name, the importer writes a forward that carries `shadowable` before the
exposure, and the exposure completes it:

```zax
MyType shadowable :: forward type        // the importer's own permission, for this name only

Foundation :: import Module.FoundationDefinition
:: alias module Foundation               // the exposed MyType completes the forward

namespace Z {
  MyType :: type {                       // legal
  }
}
```

Without that forward, the nested `Z.MyType` is an error.

A nested declaration needs no permission when the outer name denotes the same
identity, because hiding it changes nothing:

```zax
namespace Drawing {
  Point :: type {
  }
}

Point :: alias type Drawing.Point   // no shadowable needed: both names denote one type
```

This matches the existing rule that exposing one declaration twice merges by
identity.

- `shadowable` sits before the `::`, its established position.
- A forward and its completion are one declaration. `shadowable` written on
  either part grants permission. Repeating it on both parts is harmless, and
  the parts cannot conflict, because Zax has no "not shadowable" keyword.
- For an imported completion, the importer's forward is the only part that can
  grant permission in the importer's module.
- The permission is per name and covers the next depth only. Deeper layers
  need their own `shadowable`, as the existing propagation rule requires.
- No blanket permission is written on an exposure. A permission on the whole
  exposure would allow every exposed name to be hidden.
- The same form covers an exposed overload family:
  `debug shadowable :: forward variable`.
- The "redundant forward" lint must not flag a forward that carries
  `shadowable`, because it does work even when no earlier use needs it.

#### A11. What a forward may carry

**Aligned.** A forward carries a property only when code that does not wait
for the completion needs it. Two properties meet that test:

- **Category**, because lookup must know whether the name is a namespace,
  type, module, or variable.
- **`shadowable`**, because nested declarations elsewhere can be checked
  without waiting.

Everything else belongs to the completion:

- **Value qualifiers** (`final`, `varying`, `unpliable`, mutability) describe
  the declared value or access path. For an imported completion, a forward
  carrying them would redefine the library's declaration.
- **Export and deprecation** matter only to importers, or only to diagnostics
  that check the completed declaration.
- **Layout, prototypes, overload members, and transfer lists** are already
  excluded: a forward "supplies no body, value, layout, member set, function
  prototype".

`outward` needs no forward form, because the forward can be written directly
in the scope where the name lands:

```zax
MyIndex :: forward type             // written where the name lands

if compile target size of Integer > 4 {
  MyIndex outward :: alias type U64 // completes the forward in that scope
} else {
  MyIndex outward :: alias type U32
}
```

**Eligibility needs no forward form either.** Once lookup selects a forward,
the compiler is committed to it. If the completion turns out inaccessible to a
use, that use is an error. It is never a fallback to another declaration. This
matches the existing rule that "a completion never makes an already selected
root retry lexical lookup":

```zax
// file: a.zax
helper := makeDefault()             // an outer helper

namespace Tools {
  helper :: forward variable
}

// file: b.zax
namespace Tools.Inner {
  run final : ()() = {
    x := helper()                   // selects the Tools.helper forward and waits
  }
}

// file: c.zax
namespace Tools {
  helper := makeTool()              // illustrative: completes as private to c.zax
}
// run's use is an error; it does not switch to the outer helper
```

Without the forward, an inaccessible `Tools.helper` would be skipped and the
outer `helper` used. So adding or removing a forward can turn a valid program
into an error, or the reverse, but it cannot change the meaning of a program
that still compiles. That difference is accepted.

#### A12. Aliases and forwards carry across files

**Aligned.** An alias has no file-specific rule. It is an ordinary `::`
declaration, visible at every later point in module order, including later
files. An earlier use needs a forward of the matching category, and an alias
may complete that forward. Importers see the alias only when it is exported.
What stops at a file are directive ranges, which end at the end of their file.

#### A13. Storage included through an import is complete at the import

**Aligned.** Storage that an injection body includes must be complete by the
end of the import statement. It may come from importer declarations reached
earlier, or from types inside the instance. This keeps the existing promise
that "an importer sees the final layout as soon as the import completes".

A partial whose member types live inside the library is fine. This is the
current working pattern:

```zax
Library :: forward module

namespace MyNamespace {
  MyTagging :: partial Library.MyCatalog {
    tag : Library.Tag = Library.Tag.none   // a type from inside the library
  }
}

Library :: import Module.LibraryDefinition {
  Module.MyNamespace.MyTagging :: own partial
}
```

The partial is declared before the import, with its members written out. Only
checks that need `Library` wait, and `Library.Tag` and `Library.MyCatalog`
complete together while the import is processed.

Two forms are errors, because `MyCatalog`'s layout would depend on importer
source that comes later:

```zax
// only a forward of the partial comes before the import
MyTagging :: forward partial

Library :: import Module.LibraryDefinition {
  Module.MyTagging :: own partial    // error: the partial's members haven't been reached
}

MyTagging :: partial Library.MyCatalog {
  tag : String = "none"
}
```

```zax
// the partial's member type is an importer forward completed after the import
MyTag :: forward type

namespace MyNamespace {
  MyTagging :: partial Library.MyCatalog {
    tag : MyTag                      // size unknown until MyTag completes
  }
}

Library :: import Module.LibraryDefinition {
  Module.MyNamespace.MyTagging :: own partial   // error: MyTag completes after the import
}

MyTag :: type {
}
```

The alternative was to drop the promise and let the layout wait, which would
make every use of `Library.MyCatalog`'s size a pending check.

#### A14. `Local`: a file-scoped root

**Aligned 2026-11-28; not yet promoted.**

Every file has a protected namespace `Local`. Whatever is declared, aliased,
imported, or exposed in it can be named only in that file. The name disappears
at the end of the file; the declaration itself does not. `Local` in one file
never conflicts with `Local` in another.

The motivating case is file-local exposure. A file can use an imported module's
short names without placing them in the module's root, where every file would
see them:

```zax
// file: report.zax
Io :: import Module.System.Standard.IoDefinition

namespace Local {
  :: alias module Io             // Io's names, for this file only
}

writeLine("done")                // valid here; other files never see writeLine
```

The named, qualified import stays the module-wide default. `Local` is the
convenient short form for one file.

**Lookup and collisions.**

- In its file, `Local` sits at the same level as the module root. Its names are
  found without a prefix. Within that file, `Module.MyLocalName` also reaches
  them.
- A `Local` name that collides with a module-root name available in that file
  is an error at the second declaration, under A8's rule:

  ```zax
  Point :: type {                    // module root
  }

  namespace Local {
    Point :: alias type Shapes.Point // error: Point is already declared at this level
  }
  ```

- An alias in `Local` to the same declaration as a root name is not a
  collision. It does nothing, and a lint should flag it.
- An exposure into `Local` collides the same way, but only for that file.
- **Collisions depend on module order.** Root names become available in source
  order, so a `Local` name collides only with root names declared earlier in
  module order. Reordering files can create or remove a collision. Accepted: a
  collision is always a reported error and never silently changes behavior.

  ```zax
  // file: early.zax
  Point :: type {
  }

  // file: middle.zax
  namespace Local {
    Point :: alias type Shapes.Point // error: early.zax's root Point is already declared
    Line :: alias type Shapes.Line   // valid, even though late.zax declares a root Line
  }

  // file: late.zax
  Line :: type {
  }
  ```

**What `Local` may hold.**

- Real declarations, not only aliases, are allowed: types, functions,
  variables, namespaces, imports, and exposures.
- A value whose type is declared in `Local` may leave the file. Other files
  cannot name the type, but they can still reach it through `type of`,
  generics, or reflection, as with an anonymous type:

  ```zax
  // file: a.zax
  namespace Local {
    Scratch :: type {
      count : Integer
    }
  }

  makeScratch final : (result : Local.Scratch)() = {
  }

  // file: b.zax
  s := makeScratch()                   // valid: b.zax cannot write Scratch
  MyScratch :: alias type type of s    // but can still name the type through type of
  ```

- Variables are allowed, and are global storage with a file-only name. They
  last for the whole program and initialize in source order like any global.
  This is the natural home for state that one file's functions share:

  ```zax
  namespace Local {
    requestCount : Integer = 0
  }
  ```

**Placement.** `namespace Local` may be written only at a file's top level. It
may be opened more than once in the file and may contain nested namespaces:

```zax
namespace Local {
  namespace Helpers {              // valid: Local.Helpers, for this file only
  }
}

namespace Tools {
  namespace Local {                // error: Local is a file root, not a nested namespace
  }
}
```

**Protection and export.** `Local` is protected like `Module`. It cannot be
redeclared, shadowed, or replaced. It is never exported: `[<export>]` on
`Local` or on a declaration inside it is an error.

**Forwards.** A forward written in `Local` must be completed in the same file.
No other file can complete it.

**Injection.** An import body resolves names where the import is written
(promoted injection rule), so a file's `Local` names can feed an injection
body. This bridges a file-local name into the imported module, where the
injected declaration is that module's own:

```zax
namespace Local {
  MyLevel :: alias type Shapes.Severity
}

ThirdParty :: import Module.ThirdPartyDefinition {
  UseLevel :: alias type Module.MyLevel    // Local.MyLevel, reached through Module in this file
}
```

**Source inclusion.** A file brought in by source inclusion has its own
`Local`. The includer's `Local` names do not carry into it, and its `Local`
names do not leak out. Directive state flows into an included file because it
depends on position in the source; names are what `Local` exists to keep in. An
included file that wants the includer's file-local aliases writes its own.

**Source stability.** `Local` is the one deliberate exception to "moving a
declaration between files does not inherently change visibility". Moving a
`Local` declaration to another file removes it from the first file's view, and
reordering files can change which `Local` names collide.

**Captured for later, not decided here:** `private` and other visibility
narrower than a module stay with export and visibility work. `Local` answers
"can a name be file-only?", not "who may see a declaration?".

### Open questions

None currently. The definition question, same-identity shadowing, exposure
across openings, partials included through an import, and exposure inside an
injection body were aligned on 2026-11-27 and are recorded in A2, A5, A10, and
A13. A14 was aligned on 2026-11-28 and awaits a dry run.

### Withdrawn options

These were considered in discussion and withdrawn. They are kept here so that
promotion does not reintroduce them.

- **A separate dependency space for the operand.** The operand would have been
  a dependency reference outside declaration lookup. Withdrawn: the operand is
  a definition declaration (A2).
- **Collisions involving exposures reported at use.** Withdrawn for hard errors
  (A8).
- **Exposed names kept out of qualified paths**, so `Module.FooBar` would still
  reach the importer's own `FooBar`. Withdrawn: an exposure places names in its
  scope, so `Module.FooBar` is as ambiguous as a bare `FooBar`.
- **Deciding collisions by who controls the spellings.** Early errors when the
  author wrote both spellings, use-time errors otherwise. Withdrawn for hard
  errors.
- **Keeping direct import** with unnamed instances, adding an "expose" option to
  named imports, or removing exposure entirely. Withdrawn for the nameless
  alias (A5).
- **`shadowable` on the library's declaration granting permission to
  importers.** Withdrawn because removing it from a library would break
  importers, making it an unintended part of the library's public contract.
- **A blanket `shadowable` on an exposure.** Withdrawn as too broad.
- **A per-name settings body on an exposure**, such as
  `:: alias module Foundation { MyType shadowable }`. Withdrawn: it doesn't
  read as Zax source, and it is a specialized form for a narrow problem. The
  forward carrying `shadowable` (A10) replaces it.
- **Writing `shadowable` after the category**, as in
  `MyType :: forward type shadowable`. Withdrawn: `shadowable` sits before the
  `::`.

### Current rules this would supersede at promotion

Current text in [namespaces and modules](../../language/namespaces-and-modules.md)
that the aligned findings replace:

- the direct `:: import` form and "Direct exposure deliberately accepts a
  larger source-compatibility surface", replaced by A5;
- "Several declarations may occupy one exposed spelling until source demands
  it", "distinct imported declarations are ambiguous when used", and the
  demand-time ambiguity rule for injected or exposed candidates, replaced by A8;
- "namespaces from different module instances never merge by spelling" is
  kept, and extended by A9: an exposure gives the importer its own namespace
  holding aliases;
- the injection example's `alias namespace Module.MyComplexMathImport`,
  replaced by `alias module` (A4);
- "Exactly how earlier files, forwards, and direct exposure reach an instance
  remains future module work", answered by A3, A5, and A8; and
- the source-stability entry "replacing a named import with direct exposure",
  which becomes "adding an exposure".

In [declarations and bindings](../../language/declarations-and-bindings.md):

- "The matching completion ... may be either a direct declaration or exact
  alias" gains exposure as a third completion (A8);
- the forward category list and non-value definition list gain `alias module`
  (A4); and
- the shadowing section gains the forward-carried permission for exposed names
  (A10), and states that the check does not depend on order.

### Captured consequences and their destinations

Each has a destination that promotion must write. None is designed here.

- **Build and dependencies** ([raw](../raw/build-and-dependencies.md)):
  - the members a type needs to be a definition, including where a version
    request lives (A2);
  - import-cycle identity, unchanged; and
  - the legacy `compiler-directives.md` wording that calls source inclusion
    "importing". Current design separates inclusion, which carries directive
    state, from import, which does not.
- **Export and visibility** ([raw](../raw/export-and-visibility-directives.md)):
  - per-name exclusion from an exposure, so an importer can omit one name;
  - whatever exporting a namespace includes, it treats exposed and written
    members the same way;
  - the growth cost: an exported namespace that holds exposed aliases grows
    when the library adds exports to its namespace;
  - whether `[<export>]` or `[<deprecate>]` attached to a forward completed by
    an exposure exports or deprecates that one exposed name;
  - a forward that completes as inaccessible to a use is an error at that use
    (A11); and
  - a nameless exposure is never exportable (A5).
- **Overload selection** (callable-selection owners): overload families form
  across exposures exactly as among written declarations, including the
  accepted cost that an added overload can change an existing call's
  selection (A8).
- **Partials**: the rule that storage included through an import is complete
  at the import, with its two error forms (A13).
- **Global and once lifetimes**
  ([raw](../raw/global-and-once-lifetimes.md)): no new constraint beyond "one
  statement, one instance".
- **Legacy pages**, at their eventual disposition:
  - `basics.md` and `faq.md` use `:: import Module.System...`, which becomes a
    named import plus an exposure;
  - the `basics.md` keyword list keeps `forward module` and `import`; and
  - `warnings-errors.md` describes warning push and pop at an import, which
    "directive state never crosses an import" already supersedes.
- **Terms** ([terms](../../language/terms.md)): "Module instance", plus likely
  entries for an import definition, an import name, and an exposure.

### Likely documentation owners at promotion

Provisional; no dry run has been performed.

- [Namespaces and modules](../../language/namespaces-and-modules.md): A1
  through A9 and A12. The main sections are "Start with a named import",
  "Named import, direct exposure, and collisions", "Generative imports and
  injection", "Namespace and module aliases", "Forward module and namespace
  roots", "Diagnostics", and "Source stability".
- [Declarations and bindings](../../language/declarations-and-bindings.md):
  "Forward anchors" (A4, A8, A10, A11), "Shadowing" (A10), and "Non-value
  definitions" (A4).
- [Compiler directives](../../language/compiler-directives.md): the
  `safe-verification` catalog row and "What bounds a range" (A7).
- [Compile-time code](../../language/compile-time-code.md): the `wellformed`
  fallback example (A4).
- [Partials](../../language/partials.md): "Adding storage" and "Including a
  partial through an import" (A13).
- [Safety and analysis](../../language/safety-and-analysis.md): examples only;
  the setting's placement is unchanged.
- [Terms](../../language/terms.md), and the two raw inputs named above.

This list is superseded by the dry run below.

## Dispositions and promotion dry run

### Dry run, 2026-11-27: PASS

Read-only. This result does not authorize promotion. It covers A1 to A13 only;
A14 needs its own dry run.

The aligned findings A1 to A13 each have one lasting owner. The current owners
can absorb them without a new document. Every deferred consequence has a live
destination, and the exact change set is listed below. A dry run that finds
material design or ownership questions fails. This one found none. It found
four statements that promotion would write as direct consequences of aligned
findings, and the maintainer has since confirmed all four (see "Derived
statements, confirmed"). The layout decision is also aligned (see "Structure
proposal").

### Teaching constraint on promotion

This record is dense working material. It is written for the reviewer and must
not be transcribed into an owner. Promotion re-authors each section for a
programmer who never saw this discussion:

- **Lead with source.** Begin with the ordinary case: a named import of a
  definition, used through its name. Exposure, collisions, exposed namespaces,
  and shadowing come later, each after the reader has what it depends on.
- **Teach the named, qualified import as the stable default,** and exposure as
  a convenience with a stated cost.
- **Replace working vocabulary with plain claims.** Promotion must not carry
  these phrases into teaching unless they are defined first:
  - "a name is a name" and "reserved in its spot": instead, say that the second
    declaration of a name in a scope is an error, wherever its first
    declaration came from;
  - "as if written": instead, show the exposure next to the written aliases it
    is equivalent to;
  - "routes", "merged view", "written spelling", "completion candidate", and
    "party".
- **Define "exposure" before using it as a term.** The current owner already
  uses the word "exposure", so it can stay, with a definition at its first use
  and an entry in terms.
- **Organize collision teaching by what varies:** two declarations of one
  name, callables with one name, and namespaces with one name. The A8 table is
  a reviewer's ledger. In an owner it belongs, if anywhere, after the prose and
  examples, as a reference summary.
- **Leave rejected options out of the teaching:** hoisting, direct import,
  use-time ambiguity, and library-granted `shadowable`. The one exception is a
  short counterexample for "an exposure must follow its import", where a
  reader would plausibly try the other order.
- **Name operands as definitions** in every example (`...Definition`), so no
  sample reads as one module importing another.
- **Run the cold-reader review** required by the documentation architecture
  after promotion, using an agent that has not read this record.

### Ownership map

| Finding | Lasting owner and section |
| --- | --- |
| A1 import declares a name where written; one statement, one instance | Namespaces and modules: "Start with a named import" and "Generative imports and injection" |
| A2 operand is a definition; members decide; inline `:: type` | Namespaces and modules: new "Import definitions" section. The member list goes to build and dependencies raw |
| A3 earlier source uses `forward module`; forwards carry across files | Namespaces and modules: revised "Forward module and namespace roots"; the general rule stays in declarations "Forward anchors" |
| A4 `alias module`; `alias namespace` on an import is an error | Namespaces and modules: "Namespace and module aliases"; declarations "Exact aliases" and "Non-value definitions" lists |
| A5 no direct import; nameless alias exposes; never exportable; openings; injection body | Namespaces and modules: new "Exposing an import's names", replacing "Named import, direct exposure, and collisions"; export rule in "Visibility and export baseline" |
| A6 placement | Namespaces and modules: new "Where an import may be written" |
| A7 import body organization | Namespaces and modules: "Generative imports and injection"; compiler directives catalog row |
| A8 collision rules, exposure before completed import, forward completion, overload families, costs | Namespaces and modules: new "When names collide", replacing "Collision provenance matters"; declarations "Identifier namespace and paths" summary; "Costs", "Diagnostics", and "Source stability" |
| A9 an exposed namespace becomes the importer's own namespace holding aliases; forward namespace completion; member forwards for later openings | Namespaces and modules: "When names collide" (namespaces) and "Who may reopen a namespace" |
| A10 shadowing: nesting counts, order-independent, forward-carried permission, same-identity exemption, imported never grants | Declarations "Shadowing" (general rule); namespaces and modules "Exposing an import's names" (import case, linking to Shadowing) |
| A11 forward properties; committed forward, inaccessible completion is an error | Declarations "Forward anchors" |
| A12 aliases and forwards carry across files | Declarations "Scope entry and redeclaration" or "Forward anchors" (one sentence); namespaces and modules "Files contribute to one ordered module" already states it for declarations |
| A13 included storage complete at the import | Partials "Including a partial through an import"; type definitions keeps its existing promise unchanged |

### Derived statements, confirmed

The dry run found four statements that promotion would write as consequences
of aligned findings. The maintainer confirmed all four on 2026-11-27:

1. **An exposure covers exactly the instance's explicitly exported
   declarations.** There is no implicit root export. Only explicit exports,
   including exported namespaces, are exposed. `Module`, `Compilation`, and the
   language-provided aliases every instance receives (`Scalars`, `Integer`, and
   so on) are not exported, so an exposure never brings them in. Recorded with
   A5.
2. **A `forward namespace` is completed by the importer's own namespace of
   that name,** whether the importer writes the first opening or an exposure
   creates it. A member declared only in a later opening needs its own forward.
   Recorded in A9.
3. **Opening a namespace that an exposure supplies** opens the importer's own
   namespace, never the library's. Opening it through the import's path is an
   error. The importer's namespace holds aliases to the library's members; the
   two are not the same namespace. Recorded in A9, whose wording this
   corrected.
4. **Overload families need no edits in callable-selection owners.** All
   same-named callables in one namespace form one family, whether written or
   exposed. Normal resolution applies, including ambiguity at calls and
   duplicate errors for identical definitions. The owners that describe
   callable selection already say that where a declaration came from gives it
   no preference. So only the module owner changes, and the "overload
   selection" destination under captured consequences is satisfied there.

### Files affected and exact proposed change set

**`language/namespaces-and-modules.md`**, the main owner. The import material is
restructured; the namespace material stays where it is:

- metadata `Owns`: replace "named and direct imports" with "named imports,
  import definitions, and exposure". Replace "direct-versus-imported collision
  behavior" with "name collisions between declared and exposed names, and
  exposed namespaces";
- "Start with a named import": definition operand naming, the name declared
  where the statement is written, `Module` path through namespaces, and
  generative instances (examples renamed to `...Definition`);
- new "Import definitions" (A2): what the operand is, the member test with its
  diagnostic, inline `:: type`, and the same-scope collision with an import
  name. Definition properties are left to build work;
- new "Where an import may be written" (A6), including `if compile` and
  injection bodies, and the function or type body error;
- "Files contribute to one ordered module": unchanged except for one sentence
  linking to forward reach;
- "Named import, direct exposure, and collisions" and "Collision provenance
  matters" are replaced by two sections:
  - "Exposing an import's names" (A5, A10 import case): the forms, following
    the completed import, namespace openings, injection bodies, the
    forward-carried `shadowable`, and never exportable;
  - "When names collide" (A8, A9): the second declaration is an error;
    callables form families; identical prototypes; an exposed namespace
    becomes the importer's own namespace holding aliases; costs;
- "Generative imports and injection": the one-defining-statement paragraph is
  rewritten as the list of ways to reach an instance. The open sentence
  "Exactly how earlier files ... remains future module work" is removed. The
  injection example uses `alias module`. The body-organization rule (A7) is
  added beside the `safe-verification` subsection. The partial subsection
  gains one sentence and a link for A13;
- "Who may reopen a namespace": a bare opening after an exposure opens the
  importer's own namespace; opening through the import's path is an error
  (A9);
- "Visibility and export baseline": exposures are never exported; an exported
  namespace that holds exposed aliases follows the export rules;
- "Namespace and module aliases": `alias module`, the `LocalMath` example
  corrected to `alias module`, and `alias namespace` on an import is an error;
- "Forward module and namespace roots": earlier-source reach (A3), forwards
  carrying across files, and completion by exposure;
- "Costs", "Diagnostics", "Source stability", "Boundaries and maturity":
  replace the demand-time and direct-exposure entries. Add diagnostics for:
  - exposure before the completed import;
  - `alias namespace` on an import;
  - an import in a function or type body;
  - a non-definition operand;
  - a setting after injected declarations, or a range marker among injected
    declarations;
  - incomplete included storage; and
  - an exposed name hidden without permission.

**`language/declarations-and-bindings.md`**:

- "Identifier namespace and paths": replace "Several imported/exposed
  declarations may retain one spelling and remain ambiguous on demand" with
  the hard-error rule and a link;
- "Shadowing": state that namespace nesting counts and the check doesn't
  depend on order. Add the forward-carried `shadowable`, with either part able
  to write it and repetition harmless, and the same-identity exemption. Note
  that an imported declaration's own `shadowable` does not apply in the
  importer;
- "Forward anchors": completion by exposure; which properties a forward may
  carry (A11); a selected forward whose completion is inaccessible is an error
  at the use; and the redundant-forward lint does not apply to a forward
  carrying `shadowable`;
- "Exact aliases and property overlays" and "Non-value definitions": add
  `alias module` and the nameless `:: alias module` and `:: alias namespace`
  forms.

**`language/partials.md`**, "Including a partial through an import": state
the completeness rule. Show one error example, the partial whose storage type
completes after the import, with an inline `// error`.

**`language/compiler-directives.md`**: the `safe-verification` catalog row's
attachment column reads "unattached at the start of an import statement's
body, before injected declarations".

**`language/compile-time-code.md`**: the `wellformed` fallback example renames
its operand to a definition (`Module.DefaultComplexMathDefinition`).

**`language/safety-and-analysis.md`**: rename example operands
(`Module.CModule` and the others) to definitions. No rule changes.

**`language/terms.md`**:

- "Forward anchor": completion may also come from an exposure;
- new "Exposure": a nameless `alias module` or `alias namespace` that places
  another instance's or namespace's names in the current scope;
- new "Import definition"; and
- "Import injection" and "Module instance": unchanged.

**Legacy root pages:**

- `basics.md` hello world becomes
  `Io :: import Module.System.Standard.IoDefinition` plus `:: alias module Io`.
  The keyword list is unchanged;
- `faq.md` syntax-highlighting sample becomes a named import plus an exposure;
- `warnings-errors.md` is not changed. Its import push and pop text was
  superseded before this item, and its disposition belongs to that page's own
  review;
- the root `compiler-directives.md` is not changed. Its "imported" wording for
  source inclusion is recorded in build and dependencies raw input.

**Raw inputs:**

- [`project/raw/build-and-dependencies.md`](../raw/build-and-dependencies.md):
  - the members a type needs to be a definition, with the `Point`
    counterexample;
  - the version request as a definition property;
  - the legacy inclusion wording; and
  - the `Module.Dependency` sample renamed to a definition;
- [`project/raw/export-and-visibility-directives.md`](../raw/export-and-visibility-directives.md):
  - per-name exclusion from an exposure;
  - exported namespaces treat exposed and written members alike;
  - the growth cost of an exported namespace that holds exposed aliases;
  - `[<export>]` or `[<deprecate>]` on a forward completed by an exposure;
  - inaccessible completion of a selected forward; and
  - that an exposure is never exportable, recorded as settled input.

**Unchanged and checked:**

- `language/type-definitions.md` keeps the layout promise A13 preserves;
- `language/intent-acknowledgements.md` already uses `LibraryDefinition`;
- `language/generics.md`, `language/literal-source-and-operators.md`, and
  `language/operators.md` remain consistent;
- the routers `index.md`, `README.md`, and `project/README.md`, whose
  descriptions stay accurate;
- `project/raw/README.md`, because no raw file is created, moved, or retired;
  and
- `project/raw/global-and-once-lifetimes.md` and `project/raw/reflection.md`,
  because no new constraint applies.

### Structure proposal

Retain the current layout. Imports stay in
[namespaces and modules](../../language/namespaces-and-modules.md), because
exposure and exposed namespaces can't be taught apart from namespaces. The
general forward and shadowing rules stay in
[declarations and bindings](../../language/declarations-and-bindings.md).

The main owner grows by roughly a quarter, which keeps it cohesive. A separate
`language/imports.md` was considered. It would split A9 and the reopening rule
across two owners, so readers would rebuild one feature from both.

**Aligned on 2026-11-27:** keep the current layout. The maintainer delegated
the length judgement to the promoting agent: more splitting gives shorter reads
but more duplication in each document. If the module owner becomes too long
during promotion, the promoting agent may propose a split. The split itself
remains a structural change needing its own discussion and authorization.

No directories are created, moved, or retired. The reading path is unchanged:
`index.md` routes to the module owner, which links to "Forward anchors" and
"Shadowing" where those rules apply. Raw material stays reachable only through
`project/raw/README.md`.

### Teaching plan for changed sections

- **"Start with a named import".** The reader wants to use a library. They
  know nothing of Zax modules yet. What changes: the operand is a definition,
  and the name lives where the statement is written. They might wrongly
  write `Geometry :: import Module.Geometry`, thinking they import a module;
  the example naming shows otherwise.
- **"Import definitions".** The reader wants to know what goes after `import`.
  They know named imports. What changes: a definition is a type with required
  members, possibly written inline. They might wrongly try to import an
  ordinary type, so show the diagnostic.
- **"Where an import may be written".** The reader wants to organize imports.
  They know namespaces. What changes: function and type bodies are errors, and
  `if compile` and injection bodies are allowed. They might wrongly put an
  import inside a function to keep it local. Explain that the instance's state
  is module-wide.
- **"Exposing an import's names".** The reader wants short names. They know
  named imports and aliases. What changes: `:: alias module` replaces the old
  direct import; it must follow the import, and it is never exported. They
  might wrongly expose before the import, or expect a later opening not to
  see the names. Show the written-alias equivalent.
- **"When names collide".** The reader hit a collision error or wants to
  avoid one. They know exposure. What changes: the second declaration is an
  error wherever it comes from, except callables and namespaces. They might
  expect the local declaration to win. Explain that the error appears where the
  name is declared, even if nothing uses it, and give selective exposure or
  qualification as the fix.
- **"Generative imports and injection".** The reader is customizing an
  instance. They know named imports and injection. What changes: settings come
  first; `alias module` shares an instance; included storage must be complete.
  They might wrongly put the setting after injected declarations.
- **"Forward module and namespace roots".** The reader needs a name in an
  earlier file. They know forwards for types. What changes: one forward serves
  every later file, and an exposure can complete it. They might wrongly
  repeat the forward in each file. That is harmless, and a lint may flag it.
- **Declarations "Shadowing".** The reader wants to reuse a name in a nested
  namespace. They know block shadowing. What changes: namespace nesting
  counts, order doesn't matter, and a forward can carry the permission. They
  might expect a library's `shadowable` to apply to them.
- **Declarations "Forward anchors".** The reader is writing out-of-order
  declarations. They know categories. What changes: only category and
  `shadowable` belong on a forward, and a selected forward never falls back to
  another declaration. They might wrongly put value qualifiers on the forward.
- **Partials "Including a partial through an import".** The reader adds
  storage to a library type. They know `own partial`. What changes: the
  storage must be complete by the end of the import. They might use a type that
  completes later.

### Archive effects

None during promotion. At closure, this file moves to
`project/archive/work/042-importation.md`. A `043` item is proposed and
created only after separate alignment and authorization.

### Promotion, 2026-11-27

Authorized by the maintainer and applied as unstaged changes. Files changed:
`language/namespaces-and-modules.md`, `language/declarations-and-bindings.md`,
`language/partials.md`, `language/compiler-directives.md`,
`language/compile-time-code.md`, `language/safety-and-analysis.md`,
`language/terms.md`, `basics.md`, `faq.md`,
`project/raw/build-and-dependencies.md`,
`project/raw/export-and-visibility-directives.md`, and
`project/raw/reflection.md`.

Changes beyond the dry-run change set, each needed for coherence:

- `project/raw/reflection.md`: "local import binding" renamed "local import
  name".
- `project/raw/export-and-visibility-directives.md`: the open question
  "whether an exported import binding preserves one generative module
  instance" was removed. The module owner already answers it.
- `language/partials.md`, "Naming a partial before or besides its
  declaration": removed "or an injection reference" from what may name a
  forwarded partial, which contradicted A13.
- The library fallback example in the module owner no longer writes a
  `forward module` before its `if compile`. With an injected alias, that
  forward would have come after its own completion.

The cold-reader review, by an agent that had not read this record, found
contradictions and unclear rules in the new text. They were fixed:

- the import-body example now leaves a blank line after the setting, so the
  setting is unattached under the directive rules;
- what may appear in the settings position;
- the member types allowed in included storage;
- the exception to pending checks for included storage;
- the declare-once exception list;
- the reason exposures can't be exported, now consistent with exporting a
  namespace that holds exposed aliases;
- the namespace-forward completion forms;
- category mismatch when an exposure completes a forward;
- the scope of `shadowable` on a forwarded exposed name;
- several pronouns and vague verbs; and
- the glossary entries.

### Dry run for A14, 2026-11-28: PASS

Read-only. This result does not authorize promotion.

A14 has one lasting owner, the module owner, with short handoffs from
declarations, compiler directives, and terms. No new document is needed. Every
deferred consequence has a live destination. No material design or ownership
question was found. Four statements follow directly from A14 and earlier
findings, and promotion would write them; they are listed for confirmation.

#### Derived statements to confirm

1. **A later root declaration in the same file collides with a `Local` name.**
   The second declaration is the error, even though it is module-wide, because
   both names are at the same level in that file. The same root declaration in
   a file without that `Local` name would be valid:

   ```zax
   // file: report.zax
   namespace Local {
     :: alias module Io             // Io exports Point
   }

   Point :: type {                  // error in this file: Point is already declared by Local
   }
   ```

2. **Hiding a `Local` name follows the ordinary shadowing rules.** A `Local`
   declaration can be written `shadowable`. For an exposed name in `Local`, the
   permission comes from a `shadowable` forward inside `Local`, as A10
   describes:

   ```zax
   namespace Local {
     Point shadowable :: forward type
     :: alias module Io             // Io's Point completes the forward
   }

   namespace Drawing {
     Point :: type {                // valid
     }
   }
   ```

3. **A module-wide alias can give a `Local` declaration a module-wide name,
   and that alias may be exported.** This is the bridge you described: only
   the name is file-local.

   ```zax
   namespace Local {
     Scratch :: type {
     }
   }

   [<export>]
   PublicScratch :: alias type Local.Scratch   // valid: a written, module-wide alias
   ```

4. **A library's files have their own `Local` roots too,** and nothing in them
   is ever exported. An importer never sees a library's `Local` names, except
   through aliases the library writes outside `Local` and exports.

#### Ownership map for A14

| Part of A14 | Lasting owner and section |
| --- | --- |
| `Local` as a protected file root; lookup level; collisions and module order; contents; placement; protection and export; forwards; injection bridge; inclusion; source stability | Namespaces and modules: new section "File-local names: `Local`" |
| A one-sentence pointer where protected roots are introduced | Namespaces and modules: "Every module has its own root" |
| The exception to "moving one between files does not change visibility" | Namespaces and modules: "Files contribute to one ordered module" |
| `Local` never exported | Namespaces and modules: "Visibility and export baseline" (range list and constraints) |
| Diagnostics and source-stability entries | Namespaces and modules: "Diagnostics", "Source stability" |
| Root availability includes the file's `Local` | Declarations: "Identifier namespace and paths" (one sentence and link) |
| A `Local` forward completes in the same file | Declarations: "Forward anchors" (one sentence) |
| An included file has its own `Local` | Compiler directives: "What bounds a range", the "Included files" bullet (one clause and link) |
| Glossary | Terms: new entry "Local", after "Loan" |

#### Exact proposed change set for A14

**`language/namespaces-and-modules.md`:**

- metadata `Owns`: add "the file-scoped `Local` root";
- "Every module has its own root": one sentence after the `Module`
  paragraph. Each source file also has a protected `Local` root for names only
  that file can use, with a link to the new section;
- "Files contribute to one ordered module": after "moving one between files
  does not inherently change visibility", add the exception for `Local`
  declarations, with a link;
- new section **"File-local names: `Local`"**, placed after "When names
  collide" and before "Visibility and export baseline", because its motivating
  example uses exposure and its rules use collisions. Subsections:
  - the motivating file-local exposure;
  - what `Local` may hold, including types reached through `type of` and
    file-local global variables;
  - lookup and collisions, including module order and the same-file root
    declaration (derived statement 1);
  - where `namespace Local` may be written;
  - forwards, shadowing (derived statement 2), and the injection bridge;
  - giving a `Local` declaration a module-wide name (derived statement 3);
  - included files; and
  - `Local` in a library (derived statement 4);
- "Visibility and export baseline": add `Local` and its contents to the range
  "never exports" list, and "`Local` is never exported" to the constraints;
- "Diagnostics": add
  - `namespace Local` written anywhere other than a file's top level;
  - a `Local` name colliding with a root name in that file;
  - `[<export>]` on `Local` or on a declaration inside it; and
  - a `Local` forward left uncompleted at the end of its file;
- "Source stability": add moving a declaration into or out of `Local` or
  between files, and reordering files changing which `Local` names collide;
- "Boundaries and maturity": add to the constraints future work must
  preserve: file-local names never cross a file.

**`language/declarations-and-bindings.md`:**

- "Identifier namespace and paths": after "Root availability is
  source-ordered", one sentence. Each file's `Local` names are available at
  the module-root level in that file only, with a link;
- "Forward anchors": one sentence. A forward inside `Local` must be completed
  in the same file.

**`language/compiler-directives.md`**, "What bounds a range", the "Included
files" bullet: add that the included file has its own `Local`, so names do not
carry in the way directive state does, with a link.

**`language/terms.md`**: new entry **"Local"**.

**`basics.md`**, "Intrinsic Namespaces": one sentence naming `Local` beside
`Module`, keeping the existing link to the current owner.

**Raw inputs:**

- `project/raw/export-and-visibility-directives.md`: in the baseline, `Local`
  is never exported. Replace "whether source-file privacy is independently
  useful despite files not being namespaces" with what remains: `Local` gives
  file-only names, and any narrower "who may see this declaration" rule
  remains `private` work;
- `project/raw/build-and-dependencies.md`, "Directive-related build
  pressure": an included or generated file has its own `Local`, a constraint
  on the future inclusion design;
- `project/raw/reflection.md`: reflection can reach declarations whose names
  exist only in a file's `Local`, as with anonymous types, and must decide how
  it presents the file-local name.

**Checked and unchanged:**

- `project/raw/library-surface-and-namespaces.md`: protected-root growth is
  already listed as a consideration;
- `project/raw/global-and-once-lifetimes.md`: `Local` variables are ordinary
  globals with file-only names, which adds no new lifecycle constraint;
- routers: no new document, so routing is unchanged; and
- `index.md`.

#### Structure

Retain the layout. The module owner grows by roughly 120 lines, to about
1,520. `Local` depends on exposure, collisions, and roots, which are all in that
owner, so a separate document would force readers to combine two. The split
point noted in the earlier structure proposal is unchanged.

#### Teaching plan for "File-local names: `Local`"

- **Why the reader is there:** they want an imported module's short names, or
  a helper, without affecting other files.
- **What they already know:** named imports, exposure, and that a name is
  declared once per scope.
- **What changes for them:** a `Local` namespace keeps names inside one file.
  `Local` names behave like root names in that file, and the declarations
  remain reachable in other ways.
- **What they might wrongly try:**
  - write `namespace Local` inside another namespace;
  - expect a `Local` name to hide a root name (it collides);
  - export something from `Local` directly; or
  - expect an included file to see the includer's `Local`.
- **Order:** lead with the file-local exposure example. Then cover what
  `Local` may hold, then collisions, then the rest. Mark each invalid line
  inline.

### Promotion of A14, 2026-11-28

Authorized after the maintainer confirmed the four derived statements. In
statement 1, a root declaration later in the same file is the error only when
no earlier root declaration of that name exists. Applied as unstaged changes
to:

- `language/namespaces-and-modules.md`: the new section "File-local names:
  `Local`", plus handoffs in "Every module has its own root", "Files contribute
  to one ordered module", "Visibility and export baseline", "Diagnostics",
  "Source stability", and "Boundaries and maturity";
- `language/declarations-and-bindings.md`: "Identifier namespace and paths"
  and "Forward anchors";
- `language/compiler-directives.md`: the "Included files" bullet;
- `language/terms.md`: a new "Local" entry;
- `basics.md`; and
- the raw inputs `export-and-visibility-directives.md`,
  `build-and-dependencies.md`, and `reflection.md`.

A cold-reader review followed. These fixes were made:

- "anywhere in that file" became source-ordered availability;
- "level" was replaced by "the file's `Local` and the module root are searched
  as one scope";
- the reason `Module.` names `Local` declarations in that file is now stated;
- the diagnostics entry now covers collisions with earlier files;
- the intro now says that exposing at the root affects the rest of that file
  and later files;
- the intro now says that `Local` limits who can write a name, not what it
  collides with;
- the inclusion paragraph now notes that inclusion itself is future build
  design;
- the summary sentences on libraries and included files were corrected;
- missing examples were added: an export on `namespace Local`, the
  same-declaration alias, and the shadowing error without the forward; and
- the exception in "Files contribute" now comes after the rule it modifies.

### Questions raised by the A14 review

1. **An exported function whose signature uses a `Local` type.**

   ```zax
   namespace Local {
     Scratch :: type {
     }
   }

   [<export>]
   makeScratch final : (result : Local.Scratch)() = {   // allowed, like an anonymous type?
   }
   ```

   The agent recommends allowing it. The maintainer has said names that can no
   longer be written are fine, and anonymous types already cross modules.
   Importers would hold `Scratch` values and could name the type only through
   `type of`.
2. **Root names and included files.** Source inclusion is future build
   design. When it is designed, it must decide two things: whether an included
   file sees the including file's root names, and whether the included file's
   root declarations can collide with the including file's `Local` names.
   Proposed destination: `project/raw/build-and-dependencies.md`, beside the
   promoted constraint that inclusion does not carry `Local` names.

**Dispositions, 2026-11-28 (aligned):**

1. Allowed. An exported function may use a `Local` type in its signature, and
   importers work with the type through `type of` or reflection. Promoted to
   "What `Local` may hold".
2. An included file sees the root names available at the inclusion line. Its
   own `Local` applies while it is processed. On return, the including file's
   `Local` is restored, so the included file's root declarations collide with
   the including file's same-named `Local` names, reported in the including
   file. Captured as constraints in `project/raw/build-and-dependencies.md`,
   "Directive-related build pressure".

### Findings from the cold-reader review that need maintainer disposition

These were not fixed. They are design questions, or friction in text this
promotion did not change.

**Design questions surfaced by promotion.** Aligned and promoted on
2026-11-28:

- **Item 1:** every name an import body uses resolves where the import
  statement is written, and the names it declares land in the target. The body
  cannot use the target's own declarations directly. The bridge is an alias in
  the importer through a forward of the import name, used inside the body.
  Promoted to the module owner's injection section.
- **Item 2:** a forwarded name exists, so `wellformed{ X }` is `true` on a
  forward. A payload needing completed facts waits. A later uncompleted-forward
  error is separate and correct. A library must not forward a name it tests for
  in a fallback. A forward written after its completion is legal and
  redundant. Promoted to the `wellformed` section of compile-time code, the
  module owner's fallback paragraph, and "Forward anchors".
- **Item 3:** hiding in nested namespaces needs permission for every
  category. A namespace name gets permission from
  `Io shadowable :: forward namespace`, which reaches every scope nested in the
  declaring scope, siblings included. The existing opening form
  `namespace Utilities shadowable` covers only that opening's body. Making a
  namespace a value-like term (`Io shadowable : namespace { ... }`) was not
  adopted. Promoted to "Shadowing".
- **Item 4:** `shadowable` reaches any depth until the next declaration of the
  same name, which must reaffirm it. Promoted to "Shadowing".

The original questions, kept for reference:

1. **Lookup inside an import body.** Current text says injected declarations
   "behave as if the target module author wrote them" but have "lexical access
   to declarations at the injection site", so `Module.X` in a body resolves in
   the importer. It does not say whether injected source can name the target's
   own declarations, or where an unqualified name inside an injected type
   resolves.

   ```zax
   ThirdParty :: import Module.ThirdPartyDefinition {
     Options :: type {
       level : Severity            // the importer's Severity, ThirdParty's, or an error?
     }
   }
   ```

2. **`wellformed` on a forwarded name.** If a library forwards
   `UseComplexMath :: forward module` and then asks
   `wellformed{ Module.UseComplexMath }`, the answer is unstated. The
   `if compile` it guards may itself complete the forward, so the question can
   be circular. The promoted example avoids the forward.
3. **Which declaration permits hiding a namespace name.** "Shadowing" now says
   namespace nesting counts and that the outer declaration must permit hiding.
   For an outer namespace, `shadowable` exists only on one opening and is "not
   a property of the namespace identity", so it is unclear what lets a nested
   declaration hide a root namespace name.
4. **`shadowable` across two levels with no declaration between.** Current
   text shows that a middle declaration is not automatically `shadowable`. It
   does not say whether a declaration two namespaces deep, with no same-named
   declaration between, may hide an outer `shadowable` name.

**Friction in text this promotion did not change (teaching-debt
candidates):**

- "reopening authority" and "open namespace authority" in the module owner and
  declarations owner use discussion vocabulary;
- the module owner's "Import cycles" subsection describes open design state
  ("Exact dependency work must decide…", "This owner establishes only…");
- the module owner uses "hook fulfillments", "grants", and
  `intent<injected-partial-exposure>` without introducing them;
- `partials.md` uses "Exposure fences" and `expose partial`, unrelated to
  import exposure. The module owner now has a one-line disambiguation, but the
  partials owner does not;
- several "Diagnostics" entries are terse ("distinct generative declarations
  with equal spelling or shape").

These need a disposition before archival: fix, log in the teaching-debt log,
or discard.

**Disposition, 2026-11-28:** all five were logged in
`project/teaching-debt-log.md`, under "Older passages found by the work-item
042 cold reads".

### Closure, 2026-11-28

The maintainer accepted the promotion and authorized closure.

- **Raw capture outside 042's concern:** the maintainer's direction on
  whole-type contracts, `satisfies`, generics satisfying contracts, and
  explicit dynamic contract references was captured as
  `project/raw/dynamic-contract-values.md`. It is indexed in
  `project/raw/README.md` and linked from the contract section of
  `project/raw/type-parameters-and-generics.md`.
- **Teaching debt:** logged as above.
- **Open items:** none remain in this record.
- **Archival:** this file moved to
  `project/archive/work/042-importation.md`, and the current-work index was
  updated.
- **Next item:** 043 is proposed in chat for alignment. It is not created
  until separately authorized.
