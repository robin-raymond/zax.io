# Raw input: parallel algorithms

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative |
| Audience | Future work on data-parallel library algorithms and the language support they need |
| Applies To | Running work on several threads that borrow parts of one value, and finishing all of it before returning |
| Owns | The aligned direction for borrowed state across threads, the "may be invoked concurrently" callable requirement, and the open questions |
| Does Not Own | Current threading ([Zax threading](../../language/threading.md)); `concurrent` member functions; asynchronous execution ([async](async.md)) |
| Source / Provenance | Work item `046` (threading): aligned direction that scoped lending happens through algorithms, not a general scoped-thread block |

## Why this input exists

Current threading lets a value cross to another thread only when it is
`sendable`: references and borrows that leave the value are rejected, because
nothing keeps their target alive for the other thread. That rules out a common
data-parallel pattern, where several threads each work on part of one array
and all finish before the caller continues:

```zax
// illustrative: parallelEach is a library algorithm that does not exist yet
scale final : ()(values : MyItem mutable writable [0..], factor : Float) = {
  parallelEach(values, [[ factor ]] (item : MyItem writable &) {
    item.scale(factor)        // each worker borrows its own elements
  })
  values.reserve(1000)        // fine: every worker finished before parallelEach returned
}
```

The aligned direction is that such work goes through **algorithms that own the
parallelism**, not through a general language form that lets any code lend
borrows to threads. A plain spawn of an unscoped thread keeps rejecting
borrows.

## What is aligned

- **Borrows stay alive through the ordinary rule for synchronous calls.**
  `parallelEach` is an ordinary call; the caller's borrows of `values` and
  `factor` last until it returns.
- **Inside, the algorithm vouches for its workers.** It uses a claim that every
  worker finishes before it returns, including when a worker panics, and that
  the parts it hands out do not overlap. The claim is written once in the
  library; callers get checked safety.
- **The callable must be safe to run on several threads at once.** This is a
  different requirement from `sendable`, which moves a value once. Captures
  must be copies, borrows of held-`immutable` data, gated values, or values
  used only through `concurrent` operations:

  ```zax
  // illustrative
  total : Float = 0
  parallelEach(values, [[ total: & ]] (item : MyItem writable &) {
    total += item.weight      // error: every worker would write total at once
  })
  ```

  The current word `concurrent`, which marks member functions callable on a
  gated value without a grant, is the intended spelling for this requirement
  too, because the promise is the same.
- **Dependent operations belong to the algorithm.** Reductions and prefix sums
  are written as algorithms that combine per-worker partial results, so user
  callables stay independent.
- **Exclusive slice views become a convenience.** The algorithm splits the
  array itself, so a language-level exclusive view of an array region, as
  recorded in [safety](safety.md#exclusive-access-to-array-regions), helps
  algorithm authors but is not required of every program.
- **Stack values shared with another thread** are currently gated and covered
  by a `safe<thread-outlives>` claim. These algorithms are how that claim could
  become provable for the common case.

## What this input does not decide

- the spelling of the callable requirement, beyond the intent to reuse
  `concurrent`;
- the claim category the algorithm's implementation uses;
- how a worker panic is joined and then reported to the caller;
- whether the language provides any algorithm, or only the requirements that
  let a library write them; and
- interaction with asynchronous tasks, which must not outlive a call they
  borrow from.

## Activation and retirement

Activate when a standard library designs data-parallel algorithms, when a
program needs threads to borrow parts of one value, or when the
`thread-outlives` claim needs a provable alternative. Move accepted behavior
into the threading, lambdas, safety, and arrays owners, then retire this file
and remove it from [the raw index](README.md).
