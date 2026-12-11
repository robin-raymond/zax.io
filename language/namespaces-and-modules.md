# Zax namespaces and modules

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers organizing declarations or using code across Zax modules |
| Applies To | Programmer-facing namespaces, module roots, source order, imports, import definitions, import bodies and injection, exposure, name collisions, visibility baseline, and module identity; not a formal grammar or build specification |
| Implementation State | Not established by this repository |
| Owns | Protected module-local roots; language-provided root declarations; namespace declaration, reopening, placement, ownership, and self-name shadow permission; source-file contribution and order; named imports, import definitions, and where imports may be written; generative module instances; import bodies, their settings, and injection; exact shared dependencies; exposure of imported names and exposed namespaces; the file-scoped `Local` root; name collisions between written and exposed declarations; module-internal default visibility; explicit export and non-transitive import baseline; `export` directive attachment and ranges; directive state stopping at imports; module cycles; namespace/module diagnostics, costs, and source stability |
| Does Not Own | General lexical declaration lookup, shadowing, aliases, and forwards ([declarations and bindings](declarations-and-bindings.md)); type-alias identity ([identity types](identity-types.md)); general directive attachment and ranges ([compiler directives](compiler-directives.md)); exact `private`, selective-export, and selective-exposure options; the members an import definition requires, package acquisition, and locking; complete global/module initialization; compile-time queries ([compile-time code](compile-time-code.md)); partial behavior ([partials](partials.md)); callable selection ([function invocation](function-invocation.md)); reflection; or implementation architecture |

## Start with a named import

A named import gives another module one stable local name:

```zax
Geometry :: import Module.MyGeometryDefinition

point : Geometry.Point
distance := Geometry.distance(point, origin)
```

`Module.MyGeometryDefinition` is an *import definition*: a type in your module
that describes what to import, such as where the source lives. It is not itself
a module. The import statement creates a module instance from that definition
and declares the name `Geometry` for it. [Import definitions](#import-definitions)
describes what a definition holds.

`Geometry` is an ordinary declaration with the `module` category. Code reaches
what the instance exports through that name, as `Geometry.Point` does above. A
namespace inside the instance adds one more step:

```zax
shape : Geometry.Shapes.Polygon
```

Like any declaration, the name belongs to the scope where the import is written.
An import inside a namespace declares its name in that namespace:

```zax
namespace Shapes {
  Geometry :: import Module.MyGeometryDefinition
}

a : Shapes.Geometry.Point            // the name lives in Shapes
b : Module.Shapes.Geometry.Point     // the same name, written from the module root
c : Module.Geometry.Point            // error: there is no Geometry at the module root
```

Reaching imported declarations through the import name is more than style. It:

- shows which import owns the declaration;
- avoids collisions with unrelated modules;
- allows several versions or configurations to coexist;
- remains stable when the imported module adds another export; and
- gives diagnostics and tools a durable route to the declaration.

Imports are **generative**. Importing the same definition twice creates two
module instances and two sets of declarations:

```zax
GeometryA :: import Module.MyGeometryDefinition
GeometryB :: import Module.MyGeometryDefinition

first : GeometryA.Point
second : GeometryB.Point = first
// error: GeometryA.Point and GeometryB.Point have distinct identities
```

Equal source, layout, or injected text does not merge those identities.
[`compatible` posture](structural-shapes-and-compatibility.md#compatibility-posture)
may permit an explicit structural relationship, but it never makes two
declarations identical.

## Every module has its own root

Every application and imported module instance has one unnamed declaration
root. `Module` is the protected name for the current instance's root:

```zax
value : Module.Geometry.Point
```

Inside imported source, `Module` means that imported module's root, not the
importer's root. The importer's local name does not rewrite it:

```zax
ThirdParty :: import Module.ThirdPartyDefinition
```

Source inside `ThirdParty` still uses its own `Module`. There is no
process-wide absolute namespace path.

`Module` cannot be redeclared, shadowed, replaced by an import, or retargeted by
an alias.

Each source file also has a protected `Local` root, for names that only that
file can use; see [file-local names](#file-local-names-local).

### Language-provided declarations

Declarations that are part of Zax itself are present automatically in every
module root. An independently developed library is not a built-in and still
requires import.

`Scalars` is a protected exact alias to one language-owned namespace:

```zax
Scalars.Integers.I32
Scalars.Fixed.I16F8
Scalars.Floating.Binary32
```

The same paths are available explicitly through the current root:

```zax
Module.Scalars.Integers.I32
```

Short built-in names such as `Integer`, `I32`, and `Boolean` are protected
language-provided aliases. They do not create another identity and cannot be
shadowed or replaced.

Each generative module instance receives aliases to the same language-owned
declarations:

```zax
first : GeometryA.Scalars.Integers.I32
second : GeometryB.Scalars.Integers.I32 = first
// Legal: both paths denote the language-owned I32 identity.
```

This sharing is specific to exact language-provided declarations. It does not
merge declarations written by `GeometryA` and `GeometryB`.

`Compilation` is another protected language-provided name. It answers
compile-time questions about the build, such as `Compilation.module.location`,
and its answers are specific to the module instance asking. See
[compile-time code](compile-time-code.md#compilation-information).

## Namespaces organize one module

A namespace is a named declaration scope under the module root or another
namespace:

```zax
namespace Geometry {
  Point :: type {
    x : Float
    y : Float
  }
}
```

Namespaces use type-like capitalization and ASCII identifier spelling.

Namespace declarations are legal only:

- at module root; or
- directly inside another namespace.

They are not legal inside functions, ordinary blocks, or type bodies. A
namespace is a module declaration scope, not a named local lifetime or an
implicit type-owned storage mechanism.

### Qualified declaration and reopening

Nested and qualified declarations can contribute to the same namespace:

```zax
namespace Geometry {
  namespace Shapes {
    Circle :: type {
    }
  }
}

namespace Geometry.Shapes {
  Polygon :: type {
  }
}
```

For `namespace Geometry.Shapes`:

1. `Geometry` resolves as an ordinary root at that source position.
2. Every intermediate component must already be a namespace or forwarded
   namespace.
3. Only the final component may be introduced or reopened.

Use `Module` when the module-root path must be explicit:

```zax
namespace Module.Geometry.Shapes {
}
```

Reopening contributes to one namespace identity. It is not same-scope
redeclaration.

### Who may reopen a namespace

Ordinary source may reopen a namespace owned by its own module instance. Source
cannot extend an imported namespace merely because it can name it:

```zax
Library :: import Module.LibraryDefinition

namespace Library.Utilities {
  // error: this module instance does not own Library.Utilities
}
```

An import-injection body is different. Its declarations become source of the
target module instance, so it may contribute to a target-owned namespace:

```zax
Library :: import Module.LibraryDefinition {
  namespace Utilities {
    // Target-module contribution.
  }
}
```

An exact namespace alias preserves identity but does not transfer reopening
authority. Exposing a library's namespace gives you a namespace of your own with
the same name, and that one you may reopen; see
[an exposed namespace is your own](#an-exposed-namespace-is-your-own).

Adding to an imported *type* is a different mechanism. A
[partial](partials.md) may add functions to a type it cannot reopen, and becomes
visible only where a scope exposes it. Stored members added by a partial reach an
imported type only through an injection body, described below.

### Self-name shadow permission belongs to one opening

A namespace opening may permit its body to introduce a declaration that hides
the namespace's own unqualified name:

```zax
namespace Utilities shadowable {
  Utilities :: forward type
  // Legal: this opening introduces an incomplete same-named member.
}

namespace Utilities {
  Utilities :: type {
  }
  // Legal completion of the existing forwarded member.
}
```

Only the opening that introduces the shadowing declaration or forward needs
`shadowable`. The second opening completes the existing member and does not
repeat the permission.

This modifier is local to the opening:

- it is not a property of the namespace identity;
- later reopenings do not inherit a general shadowing permission;
- it does not permit hiding unrelated outer names; and
- it cannot be applied to a protected namespace.

After the nested member exists, `Utilities` within later namespace source may
name that member. `Module.Utilities` remains the explicit route to the
namespace itself.

### Nothing-policy defaults

The compiler directive:

```zax
[<nothing-instance-default=trap>]
```

selects the omission default for types declared in the attached module or
physical namespace opening. `default` selects compiler-prepared readable
Nothing behavior.

A namespace setting is local to one opening rather than stored on the namespace
identity:

```zax
[<nothing-instance-default=trap>]
namespace Services {
  First :: type {
  }
}

[<nothing-instance-default=default>]
namespace Services {
  Second :: type {
  }
}
```

`First` inherits `trap`; `Second` inherits `default`. The declarations still
belong to the same `Services` namespace identity.

A nested namespace opening inherits from its physical containing opening and
restores the outer setting when it ends. Reopening a namespace elsewhere does
not inherit an earlier opening's local directive. Conflicting settings attached
to one opening are errors; compatible repetition is redundant.

A module-level setting is one property of that generative module instance and
is inherited by its namespace openings unless they override it. Conflicting
module-level settings are errors. An explicit `+++ final once` declaration on a
type always overrides the inherited omission default.

This attachment is scope-bound rather than stateful source-order mutation, so
moving an unrelated declaration or source file does not silently change later
type policies. Complete Nothing behavior belongs to
[Zax Nothing instances](nothing-instances.md#set-a-scoped-default).

Language-provided built-in types are not declared inside the opening and do not
inherit this directive. Their Nothing policy is canonically trapping across
modules, so one built-in pointer identity never changes vacancy meaning
according to its lexical use site.

## Files contribute to one ordered module

Every module has a `module.zax` source that establishes its source-file set and
source-file order. All selected files contribute declarations to the same
module root. A file is neither a namespace nor an identity layer.

Source order affects:

- whether a root has already been declared or forwarded;
- when an import and its injection become available; and
- global initialization sequencing, subject to future lifecycle rules.

It never breaks a name, callable, or operator ambiguity tie.

Declarations are module-internal by default, so moving one between files does
not by itself change visibility. A declaration, including an import name or an
alias, can be used at every later point in module order, in its own file and in
every later file. The exception is a declaration in a file's
[`Local`](#file-local-names-local) namespace, which only that file can name. Moving it earlier or later may make a matching
[`forward`](declarations-and-bindings.md#forward-anchors) necessary or
redundant.

Wildcard source selection must eventually define a deterministic,
host-independent order because global initialization may observe it. Exact
source-list, wildcard, generated-source, and durable-build mechanics remain
future build/dependency work.

## Lookup from namespace source

An unqualified name searches the current namespace and then each containing
namespace toward the module root:

```zax
namespace A {
  a : Integer

  namespace B {
    b : Integer
    D :: forward namespace

    namespace C {
      c : Integer

      calculate final : (result : Integer)() = {
        return a + b + c + D.d
      }
    }

    namespace D {
      d : Integer

      namespace E {
        e : Integer
      }
    }
  }
}
```

Inside `C`:

- `c` resolves in `C`;
- `b` resolves in `B`;
- `a` resolves in `A`;
- `D` resolves to the forwarded namespace in `B`; and
- `D.d` remains pending until `D` completes.

Bare `e` does not discover `D.E.e`. Namespace members are not flattened into
their parent.

Eligibility is applied while choosing a lexical scope. A scope containing only
ineligible declarations does not block an eligible outer declaration. Once a
scope has an eligible set, lookup stops there and applies its ordinary
unique/family/ambiguity rules.

Explicit qualification fixes its root. A missing or inaccessible suffix never
falls outward:

```zax
Module.A.B.D.E.e
```

The complete general algorithm, including aliases, shadow permission, pending
suffixes, and diagnostics, is defined by
[declarations and bindings](declarations-and-bindings.md#identifier-namespace-and-paths).

## Import definitions

The name after `import` refers to a definition: a type whose members describe
what to import.

```zax
MyGeometryDefinition :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative member
}

Geometry :: import Module.MyGeometryDefinition
```

A definition is an ordinary type, found by ordinary lookup. What makes a type
usable as a definition is that it has the members `import` requires. Those
members, such as where the source lives and which version to request, belong
to future build and dependency design, so `location` above is only
illustrative. Importing a type without them is an error, and the compiler names
the members that are missing:

```zax
Point :: type {
  x : Float
  y : Float
}

Broken :: import Module.Point        // error: Point lacks the members a definition needs
```

Because `import` expects a type, a definition can also be written in place as
an anonymous type. Like any
[anonymous type](type-definitions.md#anonymous-type-definitions), it has its
own identity:

```zax
MyGeometry :: import :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative member
}
```

A definition is a declaration like any other. You can forward it, alias it,
export it so that other modules import the same source, or
[inject](#inject-declarations-before-module-source) it into a module you import.

Give a definition a name that says what it is. The definition and the import
name are both declarations, so giving them the same name in one scope is a
duplicate:

```zax
Geometry :: type {
  location final : String = "https://example.com/geometry.git"
}

Geometry :: import Module.Geometry   // error: Geometry is already declared in this scope
```

Calling the type `GeometryDefinition` avoids the collision, and it makes clear
that the statement uses a definition rather than importing a module called
`Geometry`.

## Where an import may be written

An import may be written at the module root, in a namespace body, in an
`if compile` branch at either of those places, or inside another import's body:

```zax
namespace Graphics {
  Color :: import Module.MyColorDefinition    // declares Graphics.Color
}

if compile Compilation.target.hasFeature("sse") {
  Math outward :: import Module.MyFastMathDefinition
} else {
  Math outward :: import Module.MyPortableMathDefinition
}
```

Only the selected branch exists, so `Math` names exactly one instance whichever
branch the compiler chose. [`outward`](declarations-and-bindings.md#outward-declarations)
places the name in the scope around the `if compile`.

An import cannot be written in a function body or a type body:

```zax
process final : ()() = {
  Scratch :: import Module.MyScratchDefinition   // error: imports belong at module or namespace level
}
```

An import creates one instance while compiling, and that instance's state lasts
for the whole program. Neither a function call nor a value of a type has that
lifetime, so an import inside one would suggest a local lifetime it does not
have. In a generic type it would also be unclear whether each instantiation
creates its own instance.

An import written inside another import's body creates an instance that
belongs to the module being imported; see
[injecting declarations](#inject-declarations-before-module-source).

## Generative imports and injection

An import creates a new module instance even when another import uses identical
source and options. The instance includes:

- one resolved source identity;
- its complete injected declaration environment;
- declarations produced while that source is processed; and
- individualized module-global state.

Compilation may reuse work when semantics remain unchanged. Cache reuse does
not merge module or declaration identity and does not share state.

Generic declarations belong to their module instance like any other
declaration, so `GeometryA.MyList$(Integer)` and `GeometryB.MyList$(Integer)`
are different types when `GeometryA` and `GeometryB` import one library twice;
see [generics](generics.md#module-instances).

Inside the importing module, each instance is created by exactly one import
statement, together with its body. Everything else in the module reaches that
instance through the name that the import statement declares:

```zax
// file: first.zax, earlier in module order
Geometry :: forward module
shape : Geometry.Point                         // pending until second.zax

// file: second.zax
Geometry :: import Module.MyGeometryDefinition {   // the one statement that creates this instance
}

// file: third.zax, later in module order
origin : Geometry.Point                        // the same instance, reached through the name Geometry
```

The ways to reach an instance are:

- its name, anywhere after the import in module order;
- a [`forward module`](#forward-module-and-namespace-roots) of that name, for
  source earlier in module order;
- an [`alias module`](#namespace-and-module-aliases) of it;
- an exported path, when the module [exports](#visibility-and-export-baseline)
  the name;
- an alias of it injected into another import; and
- an [exposure](#exposing-an-imports-names) of its names.

The instance's exported names are known as soon as the import statement has
been processed. Checks that need more, such as a size that depends on a
declaration the injection body refers to, wait under the ordinary
[pending rules](declarations-and-bindings.md#pending-path-suffixes). Storage
that the body adds to one of the instance's types is the exception: it must be
complete by the end of the import, as
[including partials](#including-partials-in-an-imported-type) explains.

### What an import body holds

An import body holds two kinds of content: settings for this instance, and
declarations injected into it. Settings come first:

```zax
C :: import Module.CDefinition {
  [<safe-verification=off>]          // a setting for this instance

  Options :: type {                  // injected: becomes source of the instance
    debug final : readonly = true
  }
}
```

A setting is an
[unattached directive](compiler-directives.md#where-a-directive-goes):
it sits on its own line, with a blank line before the first injected
declaration, as in the example. Only directives that the
[directive catalog](compiler-directives.md#directive-catalog) lists as
import-body settings may be written there.

An attached directive, written directly above an injected declaration, belongs
to that declaration and has its ordinary meaning in the imported module's
source. The `ThirdPartyA` and `ThirdPartyB` example under
[inject declarations before module source](#inject-declarations-before-module-source)
exports its injected aliases with an attached `[<export>]`. An
unattached range marker after the first injected declaration is an error. It
cannot be a setting, because settings come first, and a range over injected
declarations is not allowed.

### Set how loudly an imported instance reports verification findings

An import body may hold one unattached `[<safe-verification=...>]` directive.
It is not injected into the imported module's source. It sets, for this
instance only, whether verification findings in the imported code are silent,
advice, or errors:

```zax
C :: import Module.CDefinition {
  [<safe-verification=off, wellformed=lint>]   // quiet for this instance of C, except inside wellformed checks
}
```

Without it, the instance reports at `lint`, including inside `wellformed`
checks. The setting does not reach the modules that C itself imports, and
while C is imported it overrides C's own `safe-verification` directives,
including any ranges in C's source. Directive state otherwise never crosses an
import; this setting may, because it changes only what the compiler reports,
never what the program does. Complete behavior belongs to
[safety and analysis](safety-and-analysis.md#how-loudly-findings-are-reported).

### Inject declarations before module source

An import body inserts declarations into the target root before the target's own
source resolves:

```zax
MyComplexMathImport :: import Module.MyComplexMathDefinition

ThirdParty :: import Module.ThirdPartyDefinition {
  UseComplexMath :: alias module Module.MyComplexMathImport

  Options :: type {
    debug final : readonly = true
  }
}
```

Injected declarations behave as if the target module author wrote them:

- they use target-module ownership and visibility;
- their newly declared identities belong to that generative module instance;
- they participate in target collision rules; and
- a target declaration with the same name is a duplicate error.

What sets them apart is where their names come from. The names an injected
declaration declares land in the target. Every name it uses resolves where the
import statement is written, in the importer. In the example,
`Module.MyComplexMathImport` resolves in the importer, and `UseComplexMath`
becomes a declaration of `ThirdParty` that denotes that exact module instance.
The body is a bridge between your module's names and the new instance.

`ThirdParty`'s own declarations do not exist yet when the body is processed,
because injection comes before the target's source. To use one of them in the
body, declare an alias in your module, through a forward of the import name,
and use the alias inside the body:

```zax
ThirdParty :: forward module
MyLevel :: alias type ThirdParty.Severity   // pending until ThirdParty completes

ThirdParty :: import Module.ThirdPartyDefinition {
  Options :: type {
    level : MyLevel                         // resolves in the importer, to ThirdParty.Severity
  }
}
```

`Options`'s layout waits for `Severity`, and both complete within the same
import.

This supports deliberate dependency sharing:

```zax
MyType :: type {
  foo : Integer
  bar : String
}

ThirdPartyA :: import Module.ThirdPartyDefinition {
  [<export>]
  UseMyType :: alias type Module.MyType
}

ThirdPartyB :: import Module.ThirdPartyDefinition {
  [<export>]
  UseMyType :: alias type Module.MyType
}
```

Both aliases are exported, so the importer can reach them through either
instance, and both denote the one type `MyType`:

```zax
mine : MyType
fromA : ThirdPartyA.UseMyType = mine
fromB : ThirdPartyB.UseMyType = fromA
```

Declarations that `ThirdPartyA` and `ThirdPartyB` define themselves remain
distinct.

An injection body may also contain an import or an exposure. Both become
source of the imported module:

```zax
MyMathImport :: import Module.MyMathDefinition

ThirdParty :: import Module.ThirdPartyDefinition {
  Helper :: import Module.MyHelperDefinition   // a new instance, created for ThirdParty
  :: alias module Module.MyMathImport          // exposes MyMathImport's names inside ThirdParty
}
```

You choose the nested import's definition, because it resolves where you wrote
it, but the instance belongs to `ThirdParty`. Any name these add that
`ThirdParty`'s own source also declares is a duplicate, as for any injected
declaration. You usually cannot see that source, so keep an exposure in an
injection body narrow.

A module can detect whether its importer injected something, and supply a
fallback only when it did not:

```zax
// in the library's own source
if compile !wellformed{ Module.UseComplexMath } {
  UseComplexMath outward :: import Module.DefaultComplexMathDefinition
}

use : UseComplexMath.Complex         // valid either way
```

[`wellformed{...}`](compile-time-code.md#checking-whether-code-is-well-formed-wellformed)
asks the question in the library's own root, which is where an injected
`UseComplexMath` would be. `if compile` makes the choice while compiling, and
the [`outward`](declarations-and-bindings.md#outward-declarations) import
becomes a declaration of the library only when the fallback is selected. Either
way `UseComplexMath` is a module name: the importer's injected `alias module`,
or the fallback import. So later library source uses it the same way in both
cases. The answer depends on the injection, so a different injection can change
what the instance compiles to.

Do not forward a name that a fallback tests for with `wellformed`. A
`wellformed` check whose payload only names something tests whether the name
exists, and a forward declares the name:

```zax
// in the library's own source
UseComplexMath :: forward module
if compile !wellformed{ Module.UseComplexMath } {   // the forward makes the name exist: the test fails
  UseComplexMath outward :: import Module.DefaultComplexMathDefinition   // never selected
}
// with no injection, nothing completes the forward: an error when the module is finalized
```

The `wellformed` answer is correct, because the name did exist. The error comes
later, from the forward that nothing completed. If the importer did inject
`UseComplexMath`, a forward of it later in the library's source is legal and
redundant.

The same test lets a library accept a definition from its importer. Without such
a test, an injected declaration with a name the library already declares is
simply a duplicate.

### Including partials in an imported type

An injection body is also how an importer adds stored members to a type in the
imported module, when that type is declared with `seal open storage`. It can include a
[partial](partials.md) written elsewhere in the importer:

```zax
Library :: forward module

namespace MyNamespace {
  MyTagging :: partial Library.MyCatalog {
    tag : String = "none"
  }
}

Library :: import Module.LibraryDefinition {
  Module.MyNamespace.MyTagging :: own partial
}
```

`own partial` includes the partial's storage and hook fulfillments in that
module instance's `MyCatalog` without making the partial's names visible to the
library's source, so the library's own code keeps selecting exactly what it did
before. `expose partial` in the same position would also make the partial
visible to all of the library's source. It requires an
`intent<injected-partial-exposure>` acknowledgement because it can change
selections in code the importer cannot see. A partial defined directly inside
the injection body behaves like `own partial`.

The included storage must be complete by the end of the import statement,
because code after that statement sees `MyCatalog`'s final layout.
[Including a partial through an import](partials.md#including-a-partial-through-an-import)
shows what that requires of the partial's member types.

Partials declared in a type's own module are included automatically. Complete
inclusion, ordering, and lifecycle rules belong to
[Zax partials](partials.md#adding-storage).

### Import cycles

Recursive import expansion must terminate. A repeated module dependency on one
active import ancestry is an error, including a repeat reached through
injection:

```text
A -> B -> A
```

when both `A` entries count as the same dependency. A diamond remains legal:

```text
A -> B
A -> C -> B
```

Generative instance identity cannot itself define repetition because every
import creates another instance. Exact dependency work must decide whether the
cycle key uses resolved source/content identity, repository identity, selected
version, injection environment, or another stable combination. In particular,
two versions of one repository are not yet classified as necessarily the same
or necessarily different for cycle detection.

This owner establishes only that source cannot require unbounded recursive
module instantiation. Exact repeat identity, dependency acquisition, version
solving, locking, and cache mechanics remain future build/dependency work.

## Exposing an import's names

Qualified names are the stable default. When you want an imported module's
names without the prefix, write an alias of the module with no name of its
own. This is called an **exposure**:

```zax
Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation           // exposes Foundation's exported names here

origin : Point                       // Foundation.Point
```

An exposure has the same effect as writing one alias for each name the instance
exports, at the line of the exposure:

```zax
// :: alias module Foundation behaves like:
Point :: alias type Foundation.Point
Vector :: alias type Foundation.Vector
// and so on, for each declaration Foundation exports
```

Each exposed name is therefore a declaration in the scope where the exposure is
written, and it follows the same rules as a written one: it can be used from
that point on, in that file and in later files, and it collides like a written
declaration (see [when names collide](#when-names-collide)). The one difference
from writing aliases is an exported namespace: it becomes a namespace of your
own, as [an exposed namespace is your own](#an-exposed-namespace-is-your-own)
describes.

To expose a single namespace rather than the whole module, write a nameless
namespace alias:

```zax
:: alias namespace Foundation.Io     // exposes only the members of Foundation.Io
```

The nameless `:: alias namespace` form works for any namespace. For a namespace
of your own module, it brings in every declaration of that namespace.

Exposure is unrelated to `expose partial`, which makes a
[partial](partials.md) visible in a scope.

For an imported module, an exposure brings in only the declarations the
instance explicitly exports. A library's non-exported declarations stay hidden,
and so do the names every module has, such as `Module`, `Compilation`,
`Scalars`, and `Integer`:

```zax
// in Foundation's source
[<export>]
Point :: type {
}

helper final : ()() = {              // not exported
}

// in the importer
Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation

p : Point                            // valid: Point is exported
helper()                             // error: helper was never exposed
i : Integer                          // still the importer's own language-provided Integer
```

### An exposure comes after its import

The exposure declares every exposed name at its own line, so the compiler needs
the instance's export list at that point. Exposing a module that has only been
forwarded is an error:

```zax
Foundation :: forward module
:: alias module Foundation           // error: Foundation's exports are not known yet

Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation           // valid
```

Source before the exposure can still use an exposed name by forwarding it. The
exposed declaration completes the forward. The categories must match: if
Foundation's `Point` were a namespace, it could not complete a `forward type`,
and the mismatch would be an error.

```zax
// file: first.zax
Point :: forward type
spot : Point                         // pending until the exposure

// file: second.zax
Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation           // Foundation's Point completes the forward
```

### Exposing into a namespace

Exposed names belong to the scope where the exposure is written. Written in a
namespace opening, they become members of that namespace. Every later opening
of the namespace finds them, and so does a path through the namespace from
outside:

```zax
// file: a.zax
namespace Tools {
  :: alias module Foundation         // exposes Foundation's names in Tools
}

// file: b.zax
namespace Tools {                    // a later opening of the same namespace
  p : Point                          // finds Foundation's Point
}

q : Tools.Point                      // also finds it
```

Exposing into a namespace of your own keeps the exposed names apart from your
module's root names, which is often the simplest way to avoid collisions.

### An exposed namespace is your own

When the instance exports a namespace, the exposure gives you a namespace of
your own with that name, holding aliases to its exported members:

```zax
Foundation :: import Module.MyFoundationDefinition   // exports namespace Utilities with Tool
:: alias module Foundation

// The exposure behaves like:
// namespace Utilities {
//   Tool :: alias type Foundation.Utilities.Tool
// }
```

If you already have a namespace `Utilities`, the aliases are added to it. The
same happens one level at a time: if Foundation exports `Utilities.Io`, you get
your own `Utilities.Io` holding aliases to Foundation's members there.

Because the namespace is yours, you may reopen it, and its own members and the
aliases are found together:

```zax
namespace Utilities {                // reopens your own Utilities
  MyHelper :: type {
  }
  use : Tool                         // found: the alias is a member of your Utilities
}

namespace Foundation.Utilities {     // error: this path names Foundation's namespace,
}                                    // which your module does not own
```

Foundation's own source never sees `MyHelper`. A library is compiled without
knowing its importers, so nothing an importer adds reaches it.

An alias of `Module.Utilities` denotes your namespace, including the aliases
in it. Exporting your `Utilities` is described under
[exposures are never exported](#exposures-are-never-exported): the aliases are
members like any other.

### Shadowing an exposed name

A nested declaration may hide an outer name only when the outer declaration
permits it with `shadowable`; see
[shadowing](declarations-and-bindings.md#shadowing). An exposed name gives no
such permission in your module, even if its library wrote `shadowable` on the
original declaration. That library cannot know how your module nests its
names.

To let your nested scopes hide one exposed name, write a forward for that name
with `shadowable` before the exposure. The exposed declaration completes the
forward, and the permission is yours:

```zax
MyType shadowable :: forward type    // your permission, for this one name

Foundation :: import Module.MyFoundationDefinition   // exports MyType
:: alias module Foundation           // Foundation's MyType completes the forward

namespace Z {
  MyType :: type {                   // valid: the root MyType permits shadowing
  }
}
```

Without that forward, `Z.MyType` is an error. The permission covers only that
name. As with any `shadowable`, the nested `Z.MyType` does not inherit the
permission: it can be hidden in turn only if it is also declared `shadowable`.

### Exposures are never exported

`[<export>]` on an exposure is an error. An exposure has no name, so exporting
it would place the library's names directly among your module's root exports.
Downstream code would have no name to qualify them by, and your module's
exports would grow whenever the library added one. To offer chosen names,
export written aliases. To offer the whole module, export its import name:

```zax
[<export>]
Point :: alias type Foundation.Point   // valid: one chosen name

[<export>]
Foundation :: import Module.MyFoundationDefinition   // valid: downstream code reaches it as Foundation

[<export>]
:: alias module Foundation           // error: an exposure cannot be exported
```

A namespace that holds exposed aliases is different, because it has a name.
Its aliases are members like any other, so exporting the namespace treats them
the same way as its written members, under whatever the export rules provide
for namespace members. That namespace's exports grow when the library adds
exports, so expose into an exported namespace only when you mean to pass the
library's names on.

## When names collide

A name can be declared only once in a scope, wherever its declarations come
from. A second declaration of the name is an error at that second declaration,
whether you wrote it or an exposure supplied it:

```zax
FooBar :: type {
}

Foundation :: import Module.MyFoundationDefinition   // Foundation also exports a FooBar
:: alias module Foundation           // error: FooBar is already declared in this scope
```

The same is true in the other order: when an exposure supplies `FooBar` first,
a `FooBar` you write later is the error.

The compiler reports the collision where the name is declared, not where it is
used. Uses can wait on forwards that complete later. If collisions were found
only at uses, a use that had been checked could become an error once a later
import completed. Reporting at the declaration means that a name means one thing
from the point it is declared.

The cost is that exposing a module ties your module to that module's export
list. If the library adds an export with a name you already use, your exposure
becomes an error even when nothing uses the new name. Three choices avoid that:
keep the import qualified, expose only the namespace you need, or expose into a
namespace of your own.

A few kinds of declaration share a name on purpose, exactly as they do in
written code.

**Callables with one name form one overload family,** whichever modules they
come from. Each library can supply a `debug` for its own types, and so can your
module:

```zax
// Geometry exports:   debug final : ()(value : Point)
// Physics exports:    debug final : ()(value : Vector)

Geometry :: import Module.MyGeometryDefinition
:: alias module Geometry
Physics :: import Module.MyPhysicsDefinition
:: alias module Physics

debug final : ()(value : MyThing) = {    // your own member of the same family
}

debug(myThing)                       // selects yours
debug(start)                         // start is a Point: selects Geometry's
```

Calls select a member by the ordinary
[callable rules](function-invocation.md), in which the module a declaration
came from gives it no preference. Two callables with identical parameters are a
duplicate, so the second is an error, as it would be if you wrote both. A call
that two members match equally well is ambiguous, an error at that call. A
library that adds an overload can change which function an existing call
selects, just as adding one in your own code can.

**The same declaration reached twice is one declaration.** Two exposures that
bring in the same identity do not collide:

```zax
Charts :: import Module.MyChartsDefinition {
  [<export>]
  UseMyType :: alias type Module.MyType
}

Reports :: import Module.MyReportsDefinition {
  [<export>]
  UseMyType :: alias type Module.MyType
}

:: alias module Charts
:: alias module Reports              // no collision for UseMyType: both denote MyType
```

**Namespaces with one name share it.** An exposed namespace becomes your own
namespace holding aliases (see
[an exposed namespace is your own](#an-exposed-namespace-is-your-own)), so it
combines with a namespace you declare. Only members with the same name collide.
A namespace and a declaration that is not a namespace, sharing one name, are an
error.

**A forward and its completion are one declaration,** so an exposure that
completes a matching forward is not a collision.

Two instances of one library export the same names, so exposing both into one
scope collides on nearly every name. Expose each into its own namespace:

```zax
GeometryA :: import Module.MyGeometryDefinition
GeometryB :: import Module.MyGeometryDefinition

namespace First {
  :: alias module GeometryA
}

namespace Second {
  :: alias module GeometryB
}
```

## File-local names: `Local`

Exposing a module at the module root places its names where the rest of that
file and every later file see them. When only one file wants the short names,
expose them in that file's `Local` namespace instead:

```zax
// file: report.zax
Io :: import Module.System.Standard.IoDefinition

namespace Local {
  :: alias module Io                 // Io's names, for this file only
}

writeLine("done")                    // valid in report.zax
```

```zax
// file: summary.zax, later in module order
writeLine("done")                    // error: writeLine is not declared in this file
Io.writeLine("done")                 // valid: Io is a module-wide import name
```

Every source file has its own `Local`: a protected namespace that acts as a
second root for that file. Whatever is declared, aliased, imported, or exposed
in `Local` can be named only in that file. The declarations themselves exist
for the whole program, and other files can still use them through values,
[`type of`](type-definitions.md#anonymous-type-definitions), or an alias written
outside `Local`. A name in one file's `Local` never collides with the same name
in another file's `Local`.

`Local` limits which files can write a name. It does not avoid collisions:
`Local` names collide with root names, as
[how `Local` names are found](#how-local-names-are-found) shows.

### What `Local` may hold

`Local` may hold anything a namespace may hold: types, functions, variables,
aliases, imports, exposures, and nested namespaces. A variable in `Local` is
ordinary global storage. It lasts for the whole program and is initialized in
source order like any global; only its name is limited to the file:

```zax
namespace Local {
  requestCount : Integer = 0         // shared by this file's functions
}

handleRequest final : ()() = {
  requestCount += 1
}
```

A value whose type is declared in `Local` may leave the file. Other files
cannot write that type's name, but they can hold values of the type and name
it through `type of`, as with an
[anonymous type](type-definitions.md#anonymous-type-definitions):

```zax
// file: a.zax
namespace Local {
  Scratch :: type {
    count : Integer
  }
}

makeScratch final : (result : Local.Scratch)() = {
}

// file: b.zax, later in module order
s := makeScratch()                   // valid: b.zax cannot write Scratch
MyScratch :: alias type type of s    // but it can name the type through type of
```

The same holds across modules. An exported function may use a `Local` type in
its signature. Importers cannot name that type, so they work with it through
`type of` or reflection:

```zax
// in a library
namespace Local {
  Scratch :: type {
  }
}

[<export>]
makeScratch final : (result : Local.Scratch)() = {   // valid
}

// in an importer
Library :: import Module.LibraryDefinition
s := Library.makeScratch()           // valid: the importer holds a Scratch it cannot name
```

To give a `Local` declaration a name that other files can use, write an alias
outside `Local`. That alias is an ordinary module-wide declaration, so it can
also be exported:

```zax
namespace Local {
  Scratch :: type {
  }
}

[<export>]
PublicScratch :: alias type Local.Scratch   // valid: a module-wide alias
```

### How `Local` names are found

In its file, a file's `Local` and the module root are searched as one scope.
When lookup reaches the module root, it finds `Local` names too, without a
prefix, from the point where each is declared or forwarded to the end of the
file. For the same reason, within that file, `Module.Scratch` names the same
declaration as `Local.Scratch`.

Because a file's `Local` and the module root are one scope in that file, a
`Local` name and a root name collide under the ordinary rule: the second
declaration is the error. In these examples, `Shapes` is a namespace of the
module:

```zax
Point :: type {                      // module root
}

namespace Local {
  Point :: alias type Shapes.Point   // error: Point is already declared in this scope
}
```

The same holds in the other order within one file. Here the root declaration
comes second, so it is the error. In a file without that `Local` name, the same
declaration would be valid:

```zax
// file: report.zax
namespace Local {
  :: alias module Io                 // Io exports Point
}

Point :: type {                      // error: the exposure in Local already declared Point
}
```

An alias in `Local` to the same declaration as a root name is not a collision.
It adds nothing, and tooling may flag it:

```zax
namespace Local {
  Point :: alias type Module.Point   // valid, but pointless: the same declaration as the root Point
}
```

Root names from other files become available in module order, so a `Local` name
collides only with root names declared or forwarded earlier in module order:

```zax
// file: early.zax
Point :: type {
}

// file: middle.zax
namespace Local {
  Point :: alias type Shapes.Point   // error: early.zax already declared a root Point
  Line :: alias type Shapes.Line     // valid, although late.zax declares a root Line
}

// file: late.zax
Line :: type {
}
```

Reordering files can therefore create or remove a collision, but it never
silently changes which declaration a name means: a collision is always an
error.

### Where `namespace Local` may be written

`namespace Local` may be written only at a file's top level. It may be opened
more than once in the file and may contain nested namespaces:

```zax
namespace Local {
  namespace Helpers {                // valid: Local.Helpers, for this file only
  }
}

namespace Tools {
  namespace Local {                  // error: Local is a file root, not a nested namespace
  }
}
```

`Local` is protected like `Module`: it cannot be redeclared, shadowed, replaced
by an import, or retargeted by an alias. Neither `Local` nor anything declared
in it is ever exported:

```zax
[<export>]
namespace Local {                    // error: Local cannot be exported
}

namespace Local {
  [<export>]
  Helper :: type {                   // error: a declaration in Local cannot be exported
  }
}
```

### Forwards and shadowing in `Local`

A forward written in `Local` must be completed in the same file. No other file
can see it, so no other file can complete it.

Nested declarations hide a `Local` name under the ordinary
[shadowing](declarations-and-bindings.md#shadowing) rules. A `Local`
declaration may be written `shadowable`. For an exposed name, the permission
comes from a `shadowable` forward inside `Local`, as in
[shadowing an exposed name](#shadowing-an-exposed-name):

```zax
namespace Local {
  Point shadowable :: forward type
  :: alias module Io                 // Io's Point completes the forward
}

namespace Drawing {
  Point :: type {                    // valid: the forward permits shadowing
  }
}
```

Without that forward, the exposed `Point` gives no permission, and
`Drawing.Point` is an error.

### Passing `Local` names into an import

An import body resolves names where the import is written, so a file's `Local`
names can be used in it. The injected declaration then belongs to the imported
module, which never sees the file's `Local`:

```zax
namespace Local {
  MyLevel :: alias type Shapes.Severity
}

ThirdParty :: import Module.ThirdPartyDefinition {
  UseLevel :: alias type MyLevel     // a declaration of ThirdParty, denoting Shapes.Severity
}
```

### Included files and libraries

Source inclusion, where a programmer writes a line in one file that includes
another file's source at that point, is future build design. Whatever form it takes, an included file has its
own `Local`. The including file's `Local` names are not visible in it, and the
included file's `Local` names are not visible to the including file. This
differs from directive state, which does carry into an included file. If an
included file shared its includer's `Local`, a name meant for one file would be
visible in another, which is exactly what `Local` prevents.

A library's files have their own `Local` namespaces too. An importer can never
name a library's `Local` declarations. It can use one only through an alias
that the library writes outside `Local` and exports.

## Visibility and export baseline

Declarations are module-internal by default. Every ordered source file in that
module instance may use them after declaration or forward availability, except
names in another file's [`Local`](#file-local-names-local).

Nothing crosses an import unless it is explicitly exported. Importing a module
does not automatically re-export that module or its declarations.

A module may explicitly export an import name. Downstream source then reaches
that same generative instance through the exported path rather than creating
another import automatically. An exposure can never be exported; see
[exposures are never exported](#exposures-are-never-exported).

### Exporting with directives

Export is written with the `export`
[compiler directive](compiler-directives.md). Attached, it exports one
declaration:

```zax
[<export>]
MyPoint :: type {
  x : I32
  y : I32
}
```

As a [range](compiler-directives.md#directive-ranges), `[<export=always>]`
exports the declarations written after it, within one opening or file, until
`[<export=never>]` or the end of that region:

```zax
// file: api.zax
[<export=always>]

open final : ()() = {             // exported
}

close final : ()() = {            // exported
}

Math :: import Module.MyMathDefinition        // not exported: ranges never export imports

[<export>]
Geometry :: import Module.MyGeometryDefinition  // exported: an explicit attachment
```

A range exports only declarations written directly inside it. It never exports:

- import names or aliases, which always need an attached `[<export>]`, so
  importing never re-exports by itself;
- exposures, which can never be exported;
- `Local` and anything declared in it, which can never be exported;
- declarations injected by an importer, or added by partials declared
  elsewhere; or
- the contents of nested namespaces, which need their own range or attachment.

A range ends at its end marker, at the closing brace of its opening, or at the
end of its file. Reordering or moving files therefore never exports something
by accident.

Exact `private`, selective export, alias export, and re-export option sets
remain future visibility work. That work inherits these constraints:

- module-internal is the default;
- export is explicit;
- import is not transitive export;
- an exposure is never exported;
- `Local` and its contents are never exported;
- exposed and written members of a namespace are exported alike;
- visibility is eligibility, not match quality;
- inaccessible candidates do not compete as worse alternatives; and
- order never breaks an export collision.

### Directive state stops at an import

No directive state crosses an `import`. An imported module begins with its own
defaults and its own source, whatever deprecation, export, or panic-check state
the importer is in. The one exception is a `[<safe-verification>]` written in
the import body, described under
[setting how loudly an imported instance reports verification findings](#set-how-loudly-an-imported-instance-reports-verification-findings).
Source files brought in by inclusion are different: they begin with the state
in effect where they are included. See
[directive ranges](compiler-directives.md#what-bounds-a-range).

## Namespace and module aliases

An alias gives another name to one module instance or one namespace:

```zax
LocalMath :: alias module Module.MyComplexMathImport     // another name for one instance
LocalShapes :: alias namespace Module.Geometry.Shapes    // another name for one namespace
```

`alias module` names a whole instance, through its import name. `alias
namespace` names a namespace, including one inside an instance, as
`Geometry.Shapes` is. An alias's category always matches what it names. An
import name is a module, not a namespace, so it needs `alias module`:

```zax
Wrong :: alias namespace Module.MyComplexMathImport      // error: an import name needs alias module
```

A named alias copies no declarations, creates no module state, and does not let
you reopen the namespace it names. An `alias module` preserves the instance's
identity, and so does an exported import name. An `alias module` can complete a
`forward module`.

Writing either alias without a name of its own makes it an
[exposure](#exposing-an-imports-names).

Type, variable, reshape, and literal-operator aliases are declared by their
domain forms and taught by
[declarations and bindings](declarations-and-bindings.md#non-value-definitions).

## Forward module and namespace roots

A namespace root can be promised before its declaration:

```zax
Tools :: forward namespace
```

A qualified forward may be written from another namespace while declaring its
name in an existing owned namespace:

```zax
namespace A {
  namespace B {
  }
}

namespace C {
  A.B.PendingType :: forward type

  usePending final : ()(
    value : A.B.PendingType
  ) = {
  }
}

namespace A.B {
  PendingType :: type {
  }
}
```

`A` uses ordinary root lookup; `Module.A.B.PendingType` is the explicit-root
form. Every containing component through `A.B` must already be a namespace or
matching namespace forward. The declaration belongs only to `A.B`; physical
placement in `C` creates no short `C.PendingType`.

A `forward namespace` is completed by the namespace's first opening, by an exact
`alias namespace`, or by an exposure that creates the namespace. Later openings
reopen it and are not further completions. Once the namespace has completed, a
member that its completion does not declare is missing. The compiler does not
wait for later openings. So a use of a member that only a later opening
declares is an error, even a use written before the first opening, unless the
member has its own forward:

```zax
Z :: forward namespace
Z.OnlyInLaterZ :: forward type       // needed: the first opening does not declare it

namespace Z {                        // completes the Z forward
  First :: type {
  }
}

a : Z.First                          // valid
b : Z.OnlyInLaterZ                   // valid: pending on its own forward

namespace Z {                        // a later opening
  OnlyInLaterZ :: type {             // completes the member forward
  }
}
```

A module import name has its own category:

```zax
// file: first.zax
ThirdParty :: forward module
widget : ThirdParty.Widget           // pending until the import

// file: second.zax
ThirdParty :: import Module.ThirdPartyDefinition
```

Source after the import uses the name directly. Source before it needs the
forward, and one forward serves every later file. Repeating the forward
changes nothing, and tooling may flag the repetition.

`forward module` does not instantiate the dependency. It establishes a
source-ordered module-root anchor so qualified paths can remain pending. The
later import, or an `alias module`, completes the forward. The pending paths
then resolve inside that instance.

A matching forward is legal even when no use occurs before completion. Tooling
may lint it as redundant. General forward categories, completion, aliases, and
errors are defined by
[declarations and bindings](declarations-and-bindings.md#forward-anchors).

## Costs

Programmers must be able to discover:

- source acquisition and verification;
- processing and static execution performed for an import;
- each generative module instance;
- declarations and global state duplicated by separate imports;
- exact dependencies and state deliberately shared through injection;
- the names each exposure declares, and the collision checks they require;
- pending work caused by forwards and incomplete namespace paths;
- global initialization and destruction governed by future lifecycle rules; and
- rebuild/cache invalidation caused by export, injection, source-list, or
  dependency changes.

No representation, cache, lowering, or linker strategy is promised here.

## Diagnostics

Diagnostics should distinguish:

- unknown root from a known forwarded root;
- a namespace path whose intermediate component is not a namespace;
- namespace declaration in a function, block, or type body;
- an import in a function or type body;
- an import of a type that lacks the members of a definition, naming the
  missing members;
- unauthorized reopening of an imported or protected namespace;
- missing self-name `shadowable` on the opening that introduces a shadow;
- a nested declaration hiding an exposed name without a `shadowable` forward;
- a second declaration of a name in one scope, naming both declarations and,
  for an exposed one, the exposure and its module;
- an exposure of a module that is only forwarded;
- an exposed declaration whose category does not match the forward it would
  complete;
- an import body including a partial that has only been forwarded;
- an exposure marked for export;
- `namespace Local` written anywhere other than a file's top level;
- a `Local` name colliding with a root name declared or forwarded earlier in
  module order, or with a later root declaration in the same file;
- redeclaring or shadowing `Local` itself;
- `[<export>]` on `Local` or on a declaration inside it;
- a forward in `Local` left uncompleted at the end of its file;
- `alias namespace` written for an import name;
- a setting after injected declarations, or a range marker among injected
  declarations;
- inaccessible declaration from absent declaration;
- missing suffix below a complete root from a pending suffix;
- mismatched or uncompleted namespace/module forward;
- distinct generative declarations with equal spelling or shape;
- target-source collision with an injected declaration;
- included partial storage that is not complete by the end of the import;
- recursive or unbounded module import, including an injection-created edge;
- non-exported declaration at an import boundary; and
- missing or conflicting explicit re-export.

Exact identifiers and presentation remain later diagnostics design.

## Source stability

Compatibility events include:

- moving a declaration before or after a use that depends on a forward;
- changing source-file or wildcard expansion order;
- moving a declaration between module or namespace owners;
- moving a declaration into or out of a file's `Local`, or moving a `Local`
  declaration to another file;
- reordering files, which can change which `Local` names collide;
- adding, removing, renaming, or changing visibility of an export;
- adding or widening an exposure;
- an exposed module adding an export whose name is already declared where it is
  exposed;
- an exposed module adding an overload to a callable family;
- changing an import's definition or injection body;
- replacing separate module instances with one exact injected dependency, or
  the reverse;
- changing a namespace or module alias target;
- adding a declaration that collides with injected source; and
- making a private declaration eligible.

Source, file, declaration, import, module, generation, and cache order never
silently resolve an ambiguity.

## Boundaries and maturity

This document is current conceptual design, not a formal grammar, build
contract, package-manager specification, ABI promise, or compiler mapping.

Future work owns:

- the members an import definition requires, including version requests;
- exact `private`, selective export, alias export, and re-export options;
- selective exposure, such as leaving one name out of an exposure;
- package fetching, Git resolution, versions, locking, canonical content
  identity, and cache control;
- module/global initialization, destruction, `once`, and concurrency;
- open namespace authority;
- source and declaration reflection; and
- dynamic loading and runtime name lookup.

Those mechanisms must preserve protected local roots, source-ordered name
availability, one declaration per name in each scope, file-local names that
never cross their file, generative module
identities, exact injected sharing, explicit export, eligibility-before-preference,
and order-independent ambiguity.
