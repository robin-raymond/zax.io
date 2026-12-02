# Raw input: export and visibility directives

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work defining exact private, export, selective exposure, and re-export source |
| Applies To | Compiler-directive and declaration syntax layered over the current module visibility baseline |
| Owns | Preserved exact-syntax questions, representative source pressure, activation pressure, and retirement criteria |
| Does Not Own | Current module-internal defaults, explicit-export requirement, import identity, or name lookup ([namespaces and modules](../../language/namespaces-and-modules.md)) |
| Source / Provenance | Legacy compiler-directive and namespacing material narrowed after namespace/module review; exposure pressure from work item `042` |

## Current semantic baseline

Future syntax must preserve:

- declarations are module-internal by default;
- source files are not separate default visibility scopes;
- nothing crosses an import unless explicitly exported;
- importing a module does not automatically re-export it;
- an import name may be explicitly exported;
- an exposure (`:: alias module X` or `:: alias namespace X.Y`) is never
  exported;
- a file's `Local` namespace and everything declared in it are never exported;
  a written alias outside `Local` may give such a declaration an exportable
  name;
- a name is declared once per scope, and an exposed declaration collides like a
  written one;
- visibility filters eligibility before callable/operator preference; and
- no source, declaration, file, import, or module order breaks a tie.

These semantics are current conceptual design. This raw input does not reopen
them.

## Current export directive

Export is now a current directive. Attached `[<export>]` exports one
declaration, and an `[<export=always>]` ... `[<export=never>]` range exports the
declarations written directly inside it, bounded by its opening or file. A
range never exports import names, aliases, exposures, injected declarations,
declarations from partials elsewhere, or nested namespace contents. See
[namespaces and modules](../../language/namespaces-and-modules.md#exporting-with-directives)
and [compiler directives](../../language/compiler-directives.md#directive-ranges).

## Remaining syntax pressure

Legacy material also proposed `[<export=yes>]` and `[<export=no>]` for a single
following declaration. Current attachment makes `yes` redundant with the
attached form; whether a `no` exclusion inside a range is useful remains open:

```zax
// Illustrative; not current.
[<export=always>]

open final : ()() = {
}

[<export=no>]
internalHelper final : ()() = {
}
```

Future work must still decide whether selective import/exposure lists
complement the directive.

## Exposure pressure

An exposure brings in every name the instance explicitly exports. There is not
yet a way to leave one name out:

```zax
Foundation :: import Module.MyFoundationDefinition   // exports Point and MyType
:: alias module Foundation           // brings in both; no way yet to omit MyType

namespace Z {
  MyType :: type {                   // error unless MyType was forwarded with shadowable
  }
}
```

Today the importer can expose a narrower namespace, expose into a namespace of
its own, or forward the one name with `shadowable` to permit shadowing it.
Future selective exposure should let an exposure omit or rename single names.
It must not attach per-name settings to the exposure itself: a body such as
`:: alias module Foundation { MyType shadowable }` was rejected as not reading
like Zax source and as a specialized form for one narrow problem.

Exported namespaces must treat exposed and written members alike. An exposed
namespace is the importer's own namespace holding aliases, so exporting it
exports those aliases too:

```zax
namespace Api {
  :: alias module Foundation         // Api now holds aliases to Foundation's exports
}

[<export>]
namespace Api                        // illustrative: downstream sees Foundation's names under Api
```

Whatever exporting a namespace is decided to include, it must apply equally to
the alias members an exposure adds. The cost to record is growth: such an
export grows whenever the library adds an export.

Future work must also decide whether `[<export>]` or `[<deprecate>]` attached to
a forward that an exposure completes exports or deprecates that one exposed
name:

```zax
// Illustrative; not current.
[<export>]
Point :: forward type

Foundation :: import Module.MyFoundationDefinition
:: alias module Foundation           // completes Point: is Point now exported by this module?
```

## Alias and re-export pressure

An alias may deliberately export only its new spelling while the original name
remains unavailable:

```zax
// Illustrative export marker.
[<export>]
PublicType :: alias type InternalType
```

Future work must define:

- whether the target must itself permit re-export;
- how an exact variable or namespace alias is exported;
- how a polymorphic variable family is selected;
- how selective exposure renames one declaration;
- whether an exported namespace path recursively exports members or only the
  path;
- how later exports added below that path affect importers; and
- diagnostics when two selected exports collide.

An exported named import must preserve the existing module-instance identity. It
does not perform another import.

## Private pressure

Exact `private` behavior remains unsettled outside already current type-member
eligibility. Future review must decide:

- whether module/namespace-private declarations are visible throughout the
  owning module instance or only an owning declaration context;
- whether any file-level rule is still needed beyond the current `Local`
  namespace, which gives names that only one file can use but does not
  restrict who may reach a declaration through other names;
- how injected declarations select target-module privacy;
- whether an alias can expose a private target under owner authority;
- how private candidates affect declaration reflection; and
- whether a visibility change can activate a nearer lexical scope or another
  callable candidate.

Ineligible declarations do not compete as worse candidates. Explicitly
qualified inaccessible source reports visibility failure rather than searching
another root.

Private design must keep one current rule about forwards. Once a use selects a
forward, the choice is fixed. If the completion turns out to be inaccessible
from that use, the use is an error; lookup does not fall back to an outer
declaration with the same name:

```zax
helper := makeDefault()             // an outer helper

namespace Tools {
  helper :: forward variable
}

namespace Tools.Inner {
  run final : ()() = {
    x := helper()                   // selects the Tools.helper forward and waits
  }
}

namespace Tools {
  helper := makeTool()              // illustrative: completes as private to this file
}
// run's use is an error; it does not switch to the outer helper
```

Without the forward, an inaccessible `Tools.helper` would be skipped and the
outer `helper` used. Adding or removing a forward can therefore turn a valid
program into an error or the reverse, but it cannot change the meaning of a
program that still compiles.

## Activation and retirement

Activate this input when exact `private`, export exclusions, selective exposure,
alias export, import-module export, or re-export syntax is reviewed.

Move accepted syntax into the namespace/module, declaration, source, and
compiler-directive owners. Retire this file after every preserved question is
accepted, rejected, or moved to a narrower live destination.
