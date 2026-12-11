# 047: Starting threads

| Field | Value |
| --- | --- |
| Status | Active working material / non-normative / not started |
| Work Item | `047` |
| Created | 2026-12-11 |
| Owns | How a Zax program starts a thread at a `threaded` function, what the new thread's execution context is, how a program waits for a thread or learns that it panicked, whether an entry point can be guaranteed to start at most once, and whether a global without a gate can be confined at run time to one thread |
| Does Not Own | Current threading behavior, which stays with its owners until a promotion is authorized ([threading](../../language/threading.md), [execution context](../../language/execution-context.md)); thread pools, executors, and scheduling, which stay with asynchronous execution; any runtime library or operating-system threading API; the decision itself, which belongs to the language maintainer |

## Non-authority notice

This file is a collaborative working record. Existing documentation, candidate
syntax, examples, and later aligned findings remain non-authoritative until a
separately discussed, aligned, and explicitly authorized promotion incorporates
them into their lasting owners.

## Fixed initiating input

This section records the aligned information known when work item `047` was
created. It is intentionally incomplete and must not be rewritten as work
develops.

### Initiating concern

Zax's threading design makes `threaded` functions the only place a thread
starts. It defines what may cross to another thread (`sendable`) and how globals
reached from entry points are checked. It does not yet define:

- how a program starts a thread at a `threaded` function, and how a start
  reports failure;
- what the new thread's execution context `___` is;
- how a program waits for a thread to finish, or learns that it panicked;
- whether an entry point can be guaranteed to start at most once, so that
  globals reached only from it can belong to that one thread; and
- whether a global without a gate can be confined at run time to the first
  thread that touches it.

### Starting input

- The [threaded-functions raw input](../raw/threaded-functions.md) preserves
  the candidates: `once` on a global-scope `threaded` function, first-touch
  confinement of globals, and three options for the new thread's context.
- The [threading owner's](../../language/threading.md) existing rules must hold:
  - whatever a start moves to the new thread must be `sendable`;
  - entry points return no values;
  - no thread starts before global construction completes.
- The [cost principle](../../language/principles.md#a-cost-is-declared-where-it-is-introduced):
  whatever a thread start costs is declared at the line that starts it.

### Starting boundaries

- Thread pools, executors, and scheduling stay with asynchronous execution.
  Follow consequences into them only far enough not to close off an async
  design.
- No runtime library or operating-system threading API is designed here. The
  work covers what source must say and what the compiler checks.

### Initial stopping guidance

Per "The first deliverable is a set of decisions" in
[documentation architecture](../documentation.md#the-first-deliverable-is-a-set-of-decisions):
first identify the decisions starting threads raises, each with concrete Zax
examples, the realistic options, what each costs in programmer-visible behavior
and performance, and a recommendation.

Creating this work item does not authorize analysis. A later assignment begins
it.

## Reading scope

### Required

- [Documentation architecture](../documentation.md) - governs focused reading,
  authority, promotion, deferral, closure, the writing rules, and the review
  prompts.
- [Threaded functions and starting threads](../raw/threaded-functions.md) - the
  preserved candidates and open questions.
- [Zax threading](../../language/threading.md): "Where threads start" and
  "Sending a value: `sendable`" - the rules a thread start must respect.
- [Zax execution context](../../language/execution-context.md): "One context
  shape, one current instance per thread" and "Replacing the current context" -
  what a new thread's context must satisfy.

### Consequence-driven

Read only the smallest relevant sections when the concern reaches them:

- [Asynchronous execution](../raw/async.md), if a thread start returns a handle
  that behaves like a task.
- [Global and once lifetimes](../raw/global-and-once-lifetimes.md), for the
  startup rule and initialization order.
- [Zax safety and analysis](../../language/safety-and-analysis.md), for any new
  panic or claim category.
- [Zax lambdas and callable composition](../../language/lambdas-and-callable-composition.md),
  if a start takes a callable rather than a function name.

### Audit-only

- Archived numbered work, only when a provenance question cannot be answered
  from current owners or raw input. Threading was designed in
  `project/archive/work/046-threading.md`.

## Working record

Not started.
