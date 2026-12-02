# Raw input: build execution and source dependencies

| Field | Value |
| --- | --- |
| Status | Raw placeholder / non-authoritative |
| Audience | A future numbered work item defining build-time execution or dependency behavior |
| Applies To | Trust, sandboxing, source resolution, immutable identity, provenance, durable builds, and required language support supplied by the toolchain |
| Owns | Preservation of aligned pressures, threats, required-support and linkage questions, and unresolved mechanisms |
| Does Not Own | Accepted build/dependency semantics or implementation contracts |
| Source / Provenance | Work item `001`, Zax purpose and design principles; operator and foundational-support pressure; work item `036` instantiation-depth and writable-setting pressure; work item `042` import-definition pressure |

## Aligned pressure

Zax integrates build-time execution and source dependency resolution into the
language build. It does not require an external package-management step or an
official package store, though optional catalogs or package schemas may exist.

Build-time code is executable code. It is trusted unless the build environment
deliberately constrains it.

## Required language support and toolchain completeness

Zax does not require one mandatory conventional system library, but an
implementation cannot omit the support the language itself requires. Preserve the
distinction between:

- optional library APIs such as collections, I/O, networking, and frameworks; and
- required language support for fundamental types, protected primitive
  operations, and the runtime or lifetime behavior that source uses.

Protected intrinsic operator families are current concrete examples. Exact
`Boolean && Boolean` and `Boolean || Boolean` are protected short-circuit
operations; protected integer arithmetic, policy, bitwise, shift, reduction,
count, magnitude, mutation, and swap forms likewise belong to required language
support where the current
[operator catalog](../../language/operator-catalog.md) makes them available.
Their shared programmer model is owned by
[Zax operators](../../language/operators.md), and the foundational promise by
the [Zax language vision](../../language/vision.md).

A conforming implementation may satisfy a required operation through instructions,
constant folding, emitted target code, an intrinsic, or an automatically linked
helper. Those are implementation choices, and no lowering is promised.

```zax
// error: the protected Boolean || Boolean operation cannot be replaced
operator binary '||' final :
  (result : Boolean)(lhs : Boolean, rhs : Boolean) = {
  return asmCompare(lhs, rhs)
}
```

Future build and toolchain work must decide:

- how automatically linked helper objects or runtime fragments are located,
  versioned, and pinned;
- how required-support availability interacts with cross-compilation, freestanding
  targets, and host/target separation;
- how a toolchain reports missing required support, given that this is a broken
  or incomplete toolchain rather than the diagnostic the source was meant to
  produce; and
- how required support interacts with durable, reproducible, and locked builds.

Exact compiler and runtime architecture remains undecided here.

## Sandboxing approaches

Two complementary layers need future design:

1. Restricted build-time capabilities, libraries, compiler services, and host
   access.
2. Externally isolated builds using disposable machines, VMs, containers, or
   hosted workers without trusted credentials or privileged resources.

The complete execution surface includes filesystem, network, processes,
environment variables, dynamic loading, FFI, compiler intrinsics, and transitive
build code.

## Immutable dependency identity

Branches, tags, and version names are human-friendly selectors rather than
immutable identities.

A future dependency model should consider recording:

- repository identity;
- requested selector;
- resolved commit identity;
- canonical source-tree or content digest;
- recursive dependency identities;
- signatures or provenance; and
- build-time capabilities required.

Existing locked builds should not silently accept a moved tag. An explicit
update can report and accept newly resolved content. Development may permit
floating branches while durable or release builds require locked identities.

## Threat input

Preserve consideration of:

- moved, deleted, or recreated tags;
- compromised repository accounts;
- deletion and namespace takeover;
- dependency confusion;
- transitive mutation;
- submodules, LFS, generated content, and external downloads;
- malicious build-time code;
- cache poisoning;
- unsigned or unverifiable history;
- redirects and repository identity changes;
- hash migration or collision concerns;
- host-dependent behavior;
- deterministic and hermetic build policies;
- cross-compilation and host/target separation; and
- caching and incremental invalidation.

## Generative module and injection pressure

Current [namespace/module design](../../language/namespaces-and-modules.md)
establishes that every import creates one generative module instance:

```zax
First :: import Module.DependencyDefinition
Second :: import Module.DependencyDefinition
```

`First` and `Second` have distinct declaration identities and individualized
module state even when source and injection inputs are equal. Build caching may
reuse parsing, analysis, generated code, or another artifact only when that
optimization preserves those language-level distinctions.

An import's semantic input includes:

- immutable resolved source identity;
- complete importer-supplied injection;
- language/profile/environment selection;
- conditional source/import decisions made from that injection; and
- transitive dependency identities.

Injected declarations behave as target-module source while retaining lexical
references to the injection site. Cache keys must therefore capture canonical
declaration identities and semantic inputs rather than only source text.

Exact namespace injection can deliberately share one already imported dependency
and its state. That sharing must not arise merely because two import requests
hash alike.

### Import definition members

Current [namespace/module design](../../language/namespaces-and-modules.md#import-definitions)
makes the name after `import` an import definition: an ordinary type whose
members describe what to import. A type is a definition when it has the members
`import` requires, and importing any other type is an error that names the
missing members:

```zax
MyGeometryDefinition :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative
  version final : String = "2.1"                                 // illustrative
}

Geometry :: import Module.MyGeometryDefinition   // valid

Point :: type {
  x : Float
  y : Float
}

Broken :: import Module.Point        // error: Point lacks the members a definition needs
```

A definition may also be written in place as an anonymous type:

```zax
MyGeometry :: import :: type {
  location final : String = "https://example.com/geometry.git"   // illustrative
}
```

This work must define:

- the required members and their types, all of which must be compile-time
  values;
- which members are optional;
- the version an importer requests, which is a member of the definition rather
  than a setting in the import body; and
- how a member's value maps onto source acquisition, selectors, and locking.

Settings that apply to one instance, such as `safe-verification`, stay in the
import body; they are not definition members.

### Import repeat and cycle identity

Current module design forbids unbounded recursive import expansion but does not
yet define which dependency facts constitute a repeated node on one active
ancestry.

Generative module-instance identity is insufficient because each import creates
a new instance. Future dependency work must decide whether repetition uses:

- immutable resolved source/content identity;
- repository identity independent of revision;
- selected version, commit, or content digest;
- complete injection environment;
- conditional source/import result;
- or another canonical dependency key.

Consequently, `A-v1 -> A-v2` is not yet classified as a cycle merely from the
shared human name or repository, while `A-v1 -> A-v2 -> A-v1` demonstrates an
obvious repeated resolved source identity. The final rule must permit finite
multiple-version dependency graphs without allowing dynamic selectors or
changing injections to manufacture unbounded unique instances.

Diagnostics should show the active import ancestry and exact repeat facts rather
than reporting only a human module name.

## Source-list and visible-cache pressure

Every module has an ordered `module.zax` source list. Legacy input preserves:

- explicit relative source paths;
- wildcard source selection;
- generated-source markers;
- once-only inclusion of one selected source; and
- a visible local immutable cache that developers can inspect and refresh.

Wildcard expansion needs a canonical host-independent path order because global
initialization and root availability may observe source order. Future work must
define path normalization, case behavior, invalid duplicate paths, generated
inputs, and whether lifecycle-sensitive modules must use explicit lists.

Branch and tag selectors remain update intent, not immutable identity. A durable
import needs a resolved revision and/or canonical source-tree digest. A digest
must define treatment of file modes, submodules, large-file content, generated
inputs, line endings, paths, and algorithm migration.

Deleting or repairing a cache may reacquire the same locked source. It must not
silently update a moved selector or change a module instance's identity.

## Directive-related build pressure

The root legacy compiler-directive page keeps the `source` and `asset` directive
sections (required, warning, and generated variants, wildcard ordering, asset
renaming) as deferred input for this work. Current design already fixes some
constraints they must meet:

- **Inclusion carries directive state.** A file brought in by source inclusion
  starts with the directive state in effect at the inclusion line, and its own
  ranges end at its end. See
  [directive ranges](../../language/compiler-directives.md#what-bounds-a-range).
- **Inclusion does not carry names.** An included or generated file has its own
  `Local` namespace. The including file's `Local` names are not visible in it,
  and its own `Local` names do not leak out. See
  [file-local names](../../language/namespaces-and-modules.md#file-local-names-local).
  Root names behave differently, and the inclusion design must keep both of
  these:

  ```zax
  // file: main.zax
  Point :: type {                    // a root declaration in main.zax
  }

  namespace Local {
    Helper :: alias type Shapes.Helper
  }

  [<source="extra.zax">]             // legacy inclusion syntax, illustrative

  // file: extra.zax
  p : Point                          // valid: root names available at the inclusion line are visible
  Helper :: type {                   // valid inside extra.zax, but collides in main.zax
  }
  ```

  - An included file sees the root names available at the inclusion line,
    because the module root is shared.
  - The included file's own `Local` applies while it is processed. When
    processing returns to the including file, that file's `Local` is restored.
    A root declaration from the included file then collides with a
    same-named `Local` name of the including file. The error is reported in
    the including file.
- **Reproducibility.** The legacy `generated=yes` check compares file
  timestamps, which conflicts with reproducible builds. Writing files from
  compile-time code is a host-world effect of
  [compile-time code](../../language/compile-time-code.md#two-programs-from-one-source).
- **Panic starting state.** Build configuration sets each module's starting
  panic-check state, which source directives refine. See
  [controlling panic checks](../../language/safety-and-analysis.md#controlling-panic-checks).
  This work must define that build option and how it is recorded.
- **Pinning non-reproducible facts.** `Compilation.build.time`,
  `Compilation.build.variable`, `Compilation.module.path`,
  `Compilation.module.git`, and `Compilation.file.modified` vary between builds.
  Build configuration must be able to pin them, and `Compilation.*.setting`
  values come from build configuration. See
  [compilation information](../../language/compile-time-code.md#compilation-information).
- **Import versions.** `deprecate` `min` and `max` compare against the version an
  importer requests. That request is a member of the import definition (see
  "Import definition members"). This work defines it, and should review those
  two options when it does.
- **"Import" wording for inclusion.** The legacy `source` section says matched
  files "are imported in ascending ASCII sort order". Current design separates
  source inclusion, which carries directive state, from import, which never
  does. When this section is consumed, describe inclusion without the word
  "import".
- **Instantiation depth.** [Generics](../../language/generics.md#limits) sets a
  compiler-wide default instantiation depth of `4096`, raised per declaration
  with `[<instantiation-depth=...>]`. Build configuration should be able to
  set the project-wide default; this work defines that option.

## Writable compilation settings

The maintainer raised the idea that some `Compilation` settings could be
writable from source, for cases such as raising the instantiation depth for
one construct, with the compiler restoring the setting when the construct
ends. For instantiation depth, a directive plus build configuration was
chosen instead. The idea remains open for other settings.

```zax
// Illustrative only; not current source.
compile{
  Compilation.limits.instantiationDepth = 8192
}
```

Concerns to resolve before adopting it:

- every `Compilation` answer is currently a compile-time value; a writable
  setting would let an answer change between reads;
- results would depend on the order compile points run in; and
- one module could change a setting another module relies on.

## Activation and retirement

Activate this input before defining the lasting build/dependency owner,
dependency declaration and locking, sandbox policy, required-support and helper
linkage behavior, or an implementation contract. Consume its findings through
that work and retire or archive this placeholder afterward.
