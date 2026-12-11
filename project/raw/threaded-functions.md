# Raw input: threaded functions and starting threads

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on how Zax programs start threads |
| Applies To | Starting a thread at a `threaded` function, single-start guarantees, confinement of globals, and a new thread's execution context |
| Owns | The aligned constraints, candidate forms, and open questions for starting threads |
| Does Not Own | Current threading rules ([Zax threading](../../language/threading.md)); the execution-context model ([execution context](../../language/execution-context.md)); asynchronous execution ([async](async.md)) |
| Source / Provenance | Work item `046` (threading): `threaded` entry points were aligned, and their spawning mechanics deferred |

## What current design already relies on

Current threading says a thread starts only at a function declared `threaded`,
and builds its global checks on that:

```zax
loaderMain final : ()() threaded = { ... }   // current: an entry point
```

Current design also relies on these, without defining how they are written:

- `threaded` is part of a function's type, so a stored callable that will
  start a thread has a `threaded` callable type;
- an entry point returns no values;
- whatever a thread start copies or moves to the new thread must be
  `sendable`; and
- no thread starts before global construction completes.

## What remains to design

### How a thread is started

```zax
// illustrative: no spawning syntax exists
worker := Thread.start(loaderMain, job as last)   // job must be sendable
```

Whether starting is a library call, a language form, or both, and how a start
reports failure.

### Starting a thread exactly once

The global checks become more precise when the compiler knows an entry point
starts at most once: a global reached only from that entry point then belongs
to that one thread rather than needing a gate. A candidate is `once` on a
global-scope `threaded` function:

```zax
// illustrative
audioMain final : ()() threaded once = { ... }   // a second start panics
mixBuffer : MyBuffer = makeBuffer()               // reached only from audioMain: belongs to that thread
```

Open: whether `once` here is declaration-side or type-side, given that
declaration-side `once` on a function already has a meaning.

A second candidate does not need the guarantee: a global without a gate is
confined at run time to the first thread that touches it, and an access from
another thread panics. This also suits libraries, which cannot know which
thread is the program's first.

### The new thread's execution context

Options:

- the new thread receives a copy of the starting thread's context, which must
  be `sendable`;
- it receives a fresh default context built on the new thread; or
- only an explicitly supplied context.

Coupling to weigh with the first option: one module's context partial holding a
local `strong` pointer would make every thread start in the application fail
to compile.

## Activation and retirement

Activate when thread starting, thread pools, or the context of a new thread is
designed, or when a program needs a global confined to a thread other than the
one that starts the program. Move accepted behavior into the threading,
execution-context, and declarations owners, then retire this file and remove
it from [the raw index](README.md).
