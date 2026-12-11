# Raw input: partially written declaration types

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on declaration type inference |
| Applies To | Which parts of a declaration's type may be written while the rest is inferred, and how `:=` treats reference-producing initializers |
| Owns | Design pressure on partially written types, and its examples |
| Does Not Own | Current inference and the `reference : & = original` form ([declarations and bindings](../../language/declarations-and-bindings.md)); grants ([Zax threading](../../language/threading.md)) |
| Source / Provenance | Work item `046` (threading): short grant declarations; the declarations owner's statement that the exact set of partially explicit qualifiers is later design |

## Why this input exists

Current declarations allow part of a type to be written while the rest is
inferred, as in `reference : & = original`, and say that the exact set of
qualifiers allowed in such a partial type is later design. Threading teaches
grants with short forms that depend on that later design:

```zax
entries : & = grant cache            // write lock, held until entries ends
view : readonly & = grant cache      // read lock: only the qualifier is written
snapshot : readonly = grant cache    // a copy: locked only while copying
```

## Pressure to preserve

The short forms were designed on these assumptions, which later work may
reverse if partial-type rules turn out differently:

- **An access qualifier alone may be written,** as in `readonly &`, with the
  type inferred.
- **`granted` is inferred** from a `grant` initializer and need not be written.
- **`&` is required to keep the granted path.** Without it, the declaration
  copies the value, and the lock is released when the copy is made.
- **`:=` with a reference-producing initializer.** Current teaching says
  `ordinary := source` copies; the casting owner's
  `referenceView := myReference unsafe cast OtherType &` suggests a result
  whose type is a reference stays a reference. The general rule decides
  `entries := grant cache`:
  - if `:=` keeps references from reference-producing expressions, it means
    the same as `entries : & = grant cache`;
  - otherwise it is a copy, and a lint should warn, because taking a lock only
    to copy is rarely intended.

Until this is settled, threading teaches the explicit `: & =` form.

## What this input does not decide

- the inference algorithm;
- which other qualifiers or stances may be written without a type; and
- whether the declarations owner's other partial forms (`: * =`) follow the
  same rule.

## Activation and retirement

Activate when declaration inference, partial types, or `:=` with references is
reviewed. Move accepted behavior into the declarations owner, and update the
threading owner's grant examples if they change, then retire this file and
remove it from [the raw index](README.md).
