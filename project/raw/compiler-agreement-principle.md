# Raw input: what compilers must agree on

| Field | Value |
| --- | --- |
| Status | Raw future-work input / non-authoritative; agreed in direction, not yet discussed as a principle |
| Audience | Future work on `language/principles.md`, safety contracts, and diagnostics |
| Applies To | Whether a program's acceptance may depend on how much a particular compiler can prove |
| Owns | The candidate principle, its reasoning, the maintainer's recorded concern, and an example |
| Does Not Own | Current safety, verification, and contract evolution ([safety and analysis](../../language/safety-and-analysis.md)); the principles catalog ([principles](../../language/principles.md)) |
| Source / Provenance | Work item `039` (pointer stances), part D, raised by the maintainer while discussing raw-pointer safety; wording revised in work item `041` after verification of claims was designed, and in work item `046` to allow compilers to reject code they prove will fail |

## The candidate principle

Tentative wording:

> Whether source is accepted as safe depends only on rules the specification
> states, and compile-time checks such as `wellformed` answer by those rules
> alone. A compiler may still reject code it proves wrong: a `safe<...>` claim
> it proves false, or valid code it proves will certainly fail, such as
> reaching a defined panic. It may report claims it can prove, at a level the
> build chooses. None of this changes what correct programs mean.

The rule is asymmetric. Proving something *safe* beyond the specification
never lets a program omit a claim. Proving an *error* may always be reported
as an error, even when other compilers cannot see it, because rejecting code
that would certainly fail never makes a correct program invalid. Current
[safety and analysis](../../language/safety-and-analysis.md#a-compiler-may-prove-more)
already teaches both directions.

The specification defines the cases that count as safe. A compiler that can
prove more still requires the `safe<...>` claim outside those cases:

```zax
safe<distinct-element>{
  dispatch(inbox[2 * i] as last)
  dispatch(inbox[2 * i + 1] as last)
}
// every compiler requires the claim, even one that can see the two indexes
// always differ; that compiler may report that it can verify the claim, and
// a [<verify=x-acme>] directive asks it to keep checking
```

## Why

- Adding safe cases to the specification later keeps existing programs
  compiling.
- Requiring proofs a compiler cannot make would break programs. This applies
  to claims, not to proved errors.
- If acceptance of claim-free code depended on each compiler's cleverness, a
  program could compile with one compiler and fail with another under the same
  language contract, or a `wellformed` check could choose a different branch.
- A claim a compiler proves false describes code with undefined behavior, and
  code a compiler proves will fail was never correct, so reporting either as
  an error protects programs without rejecting a correct one.

## The maintainer's concern, recorded with it

A capable compiler will sometimes demand a claim for code it knows is safe.
That cost is accepted for portability. Asking a named compiler to verify the
claim, described by
[safety and analysis](../../language/safety-and-analysis.md#asking-a-compiler-to-verify-a-claim),
lets that compiler keep checking the site without changing whether other
compilers accept it.

## What this input does not decide

- The principle's wording in `language/principles.md`.
- How it interacts with explicitly selected extension contracts, which
  [safety and analysis](../../language/safety-and-analysis.md) already allows
  to make stronger proofs canonical for the source that selects them.

## Activation and retirement

Activate when the principles catalog, safety contracts, or diagnostics policy
is next reviewed. Retire this file once the principle is accepted into
`language/principles.md` or explicitly rejected, and remove it from
[the raw index](README.md).
