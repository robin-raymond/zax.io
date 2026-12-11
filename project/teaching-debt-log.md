# Zax teaching-debt log

| Field | Value |
| --- | --- |
| Status | Live project observation queue / non-authoritative |
| Audience | The language maintainer, promotion agents dispositioning firsthand observations, and agents assigned selected teaching refresh entries |
| Applies To | Unresolved material teaching problems in current `language/` owners after promotion disposition |
| Owns | The durable queue of concrete current-owner reader-friction observations |
| Does Not Own | Language meaning, refresh methods, ordinary concept-work reading, raw/legacy/archive debt, style preferences, or correctness audits |

## Reading posture

Do not read this log during ordinary onboarding or merely to discover what
problems a concept agent is expected to notice.

The log is not:

- a checklist;
- a test answer key;
- a prompt to search current owners for defects;
- or permission to expand an assigned concern.

Read only:

- selected entries named by a teaching-debt work item;
- a relevant owner section when promotion must add, update, or deduplicate an
  independently noticed concern;
- or the queue when the language maintainer is choosing a bounded refresh.

Ordinary concept work records only concrete firsthand friction encountered while
following required focused reading. The complete recognition, promotion, and
archival lifecycle is defined by
[documentation architecture](documentation.md#teaching-debt). Suggested refresh
methods are in [teaching-debt guidance](teaching-debt.md).

## Entry requirements

Each entry identifies:

- one current `language/` owner and section;
- the reader task that was materially blocked;
- concrete wording, ordering, examples, or missing consequences causing the
  friction;
- why the concern is more than stylistic preference;
- when the concern should be revisited;
- and provenance.

Possible solutions may be recorded when already clear but are not required.

Organize entries by current owner path. Cross-owner patterns may be summarized
only after several concrete entries demonstrate them.

Resolved entries are removed. Partially resolved entries are narrowed. This file
is not a historical archive.

## Entries

### Cross-owner pattern: specification-like vocabulary in older teaching

Maintainer direction, 2026-11-14: the language maintainer suspects that the
whole `language/` corpus needs a teaching review, beyond the concrete entries
below. Work item 038 found the same kinds of friction in every owner it
touched, in older text it did not change: abstract nouns acting as subjects
("authority", "disposition", "provenance", "truth", "contract"), rules stated
without source, and terms used before they are taught. The entries below are
the concrete evidence found so far; they are not a complete list.

- **Revisit when:** the maintainer chooses a teaching-refresh work item. A
  corpus-wide refresh would likely need its own scoping, owner by owner,
  rather than one change set.
- **Provenance:** work item 038, dry run 6 and the cold reads after its
  follow-up promotion.

### Older passages found by the work-item 038 cold reads

The cold readers listed these as poor teaching in unchanged text near the
sections 038 changed. Each is one concrete passage; none was rewritten,
because it lies outside the promotion. All have the same reader problem:
undefined design vocabulary where a programmer needs a plain statement of
what happens. Revisit with the owner's teaching refresh.

- **`language/construction-and-destruction.md`, "Custom replacement" and
  "Destructor declarations and sequence":** "has transitional construction
  authority", "renewing every member resident instance", "enters terminal
  destruction authority".
- **`language/declarations-and-bindings.md`, "Capability conversions" and
  "`final` and `varying`":** uses "stance" for place qualifiers ("omitted
  type-side stance", "resolves its own independent place stance"), which
  collides with transfer stances. `language/qualifiers.md` does the same
  ("the place's final stance", the heading "Inspecting the stance", "Opposing
  stances applied to the same entity"); the 039 cold read flagged it as the
  most confusing collision now that stances are central. Say "place
  qualification" or "final/varying".
- **`language/optional-values.md`, the reset, move, and last table near the
  top:** "Complete consumer of `last value` | Remaining payload state
  dispositioned".
- **`language/terms.md`, "Declaration-attached raw allocation":** "An accepted
  terminal transfer leaves the source pointer vacant".
- **`language/identity-types.md`, "Representation and qualifications":**
  "whole-root same-storage compatible reference can retain varying
  replacement authority".
- **`language/structural-shapes-and-compatibility.md`, "Whole-root varying
  views require full compatibility":** written as a dense specification.
- **`language/switch.md`:** "clause-local reference-shaped payload access".
- **`language/arrays-and-slices.md`, element moves:** "as required by the
  selected element contract".
- **`language/pointers-and-arenas.md`, "Adopt an existing allocation":** the
  bullets on "blockless" and "detached dormant block", and "The producer's
  declared result stance and disposition authority".
- **`language/operators.md` and `language/variants.md`, near their stance
  sections:** "Candidate-tree formation", "exact independent-copy contract",
  "terminal but destruction-valid payload".
- **`language/construction-and-destruction.md`, "Opting in to default move,
  last, and deep":** the claim that "An `Integer` that counts packets still in
  flight … may need different handling" has no example.

- **Provenance:** work item 038 cold reads, 2026-11-14.

### Older passages found by the work-item 045 reviews

Unchanged text near the sections 045 rewrote. Each is one concrete passage the
reviews could not follow; none was rewritten, because it lies outside the
promotion. Revisit with the owner's teaching refresh.

- **`language/contracts.md`, "Static and dynamic dispatch" and Costs:** the
  dispatcher in `myLedger.naming.rename("x")` is called "`Ledger`'s
  dispatcher" although there is one per fulfill member. "Dynamic dispatch
  makes every role use indirect" ignores the static copy reached through a
  dispatcher in the `relabel` example.
- **`language/contracts.md`, "Changing an owner's role":** "Moving between
  `unique` and an owning raw pointer always works" reads as unconditional.
- **`language/pointers-and-arenas.md` and `language/transfer-stances.md`, the
  `install` example:** `relocate(device. as move)` follows
  `registry.adopt(device as move)`, so vacancy is a second explanation for the
  error that the example attributes to pinning.
- **`language/pointers-and-arenas.md`, "What the root allows":** "root" names
  the pointer at the start of `inner`, while "allocation root" elsewhere names
  the allocated outer value.
- **`language/pointers-and-arenas.md`, opaque observer recovery:** "the
  recorded `immutable` or `final` truth" uses specification wording.
- **`language/composition.md`, "Forwarding values, stances, and results":**
  "orthogonal results pass through unchanged" does not say which results are
  orthogonal.
- **`language/pointers-and-arenas.md`, "Stances on pointed-to values":** "A
  borrowing raw-pointer parameter, result, member, or type alias must write
  the pointed-to value's stance" makes the declaration the actor.

- **Provenance:** work item 045 comprehension and sentence-level reviews,
  2026-12-05.

### Older passages found by the work-item 039 cold read

Unchanged text near the sections 039 rewrote. Each is one concrete passage
that a cold reader could not follow; none was rewritten, because it lies
outside the promotion. Revisit with the owner's teaching refresh.

- **`language/function-invocation.md`, "Minted implementation model", the
  composition `via` part:** "selected-contract proof", "thin adapter", "exact
  family anchor", and "data `via`" are used without definition. A
  one-paragraph handoff to composition would serve the reader better. (The
  outer-result passage was rewritten for `dynamic via` during work item 045;
  the rest of the part was outside that change.)
- **`language/function-invocation.md`, "Visible defaults and compatible
  implementations", opening:** "not layered under `configuredTimeout()`" and
  "a cost of the visible contract", with `callback : … = implementation`
  unexplained. Say which defaults apply on each call path.
- **`language/function-invocation.md`, "Type and instance calls to `once`
  functions":** "`once bound`" where the examples write `final once`, and
  "missing target trap capability has the undefined boundary defined by the
  Nothing owner" reads as specification.
- **`language/pointers-and-arenas.md`, "Shareable unique ownership":** "The
  legacy pointer qualifier `own` is superseded by `unique shareable` … does
  not revive the old pointer family" is decision history. Say only that `own`
  is a composition word, not a pointer kind.
- **`language/transfer-stances.md`, "Stances and qualifiers":**
  `drainBuffer(source : Buffer mutable readonly final move &)` "can move from
  the `Buffer` only in a way that does not change it", which a reader can't
  reconcile with moving. Show concretely what a readonly move takes, or use a
  writable example.

- **Provenance:** work item 039 cold read, 2026-11-22.

### Older passages found by the work-item 041 cold read

Unchanged text near the sections 041 rewrote. Each is one concrete passage a
cold reader could not follow; none was rewritten, because it lies outside the
promotion. Revisit with the owner's teaching refresh.

- **`language/safety-and-analysis.md`, "Opaque owner and observer recovery"
  and "Language contracts and compiler analysis":** "`value is type MyType` is
  a safe nonexecuting proof operation", "checks ownership role, origin, and
  qualification authority", "a defined but suspicious alternate safe mode",
  "That proof may become canonical", and "without forcing a physical metadata
  read". The double `as last` in `(view unsafe cast as last) as last` is shown
  in "Raw pointers" without explanation, and "the stance cast" is used before
  it is defined.
- **`language/safety-and-analysis.md`, composition example in "Language
  contracts and compiler analysis":**
  `deliberatelyTracked : Container & ? = intent<...>{ ... }` uses an enclosure
  as an initializer, which reads against "Enclosures create no scope and no
  value".
- **`language/composition.md`, "Proved, tracked, and claimed outer casting"
  and "Static exact-origin proof":** a reader cannot tell whether plain
  `outer cast` compiles today, given "a conceptual proof model rather than a
  finished formal algorithm"; "A false claim has undefined behavior" sits
  beside "cannot corrupt ownership accounting"; the tracked form "produces
  absence or vacancy" here but "produces absence" in safety; the
  redundant-tracking intent error appears only in prose, without a
  `// error` example.
- **`language/nothing-instances.md`, "Hardware-assisted traps are not
  portable guarantees":** "There is no separate `write trap` policy" denies a
  concept the text never introduces. "Pointer dereference is unchecked" says
  "accessing an unprepared member panics" without the trap-capability caveat
  given elsewhere.
- **`language/qualifiers.md`, "Ordinary promise strengthening":**
  `copy final : Payload = source` uses the stance word `copy` as a variable
  name, so "`copy` is a new final place" reads ambiguously; "same-place
  authority conversion", "referent-place stance", "exclusive authority", and
  "former mutable capability" are undefined where used.
- **`language/pointers-and-arenas.md`, "Borrowing through `p.`" and "Safe
  owner recovery":** the `p.` table row ("from any raw or `strong` pointer, or
  a visible local") omits `unique`, though `unique` examples write `owner.`;
  "ownership/capability profile", "type-witness check", and "exact canonical
  target type" are undefined.
- **`language/lifetimes-and-references.md`, "Direct-member references cross a
  renewal boundary":** "renewal boundary" and "renews every member resident
  instance" are undefined where used.
- **`language/construction-and-destruction.md`, "Reconstruction during
  destruction" and "Incomplete current instances and safety claims":**
  "Lifecycle analysis should distinguish them" is design voice rather than a
  rule; "construction authority permits establishment of its state" uses
  undefined vocabulary.

- **Provenance:** work item 041 cold read, 2026-11-26.

### Older passages found by the work-item 042 cold reads

Unchanged text near the sections 042 rewrote. Each is one concrete passage a
cold reader could not follow; none was rewritten, because it lies outside the
promotion. Revisit with the owner's teaching refresh.

- **`language/namespaces-and-modules.md`, "Who may reopen a namespace" and
  "Boundaries and maturity", and `language/declarations-and-bindings.md`,
  "Forward anchors":** "reopening authority", "declaration/reopening
  authority", and "open namespace authority" use discussion vocabulary. Say
  who may write `namespace X {` for which namespace.
- **`language/namespaces-and-modules.md`, "Import cycles":** describes open
  design state rather than teaching ("Exact dependency work must decide whether
  the cycle key uses…", "two versions of one repository are not yet
  classified…", "This owner establishes only…"), and uses "cycle key" and
  "owner" as jargon. Lead with what a programmer sees: which import chains are
  errors, with the diamond as the valid contrast.
- **`language/namespaces-and-modules.md`, "Including partials in an imported
  type" and "Who may reopen a namespace":** "hook fulfillments", "grants", and
  `intent<injected-partial-exposure>` are used without introduction. A
  one-clause gloss or a link at first use would let a reader continue.
- **`language/partials.md`, "Exposure fences", and `expose partial`:** both use
  "exposure" for something unrelated to import exposure
  (`:: alias module X`). The module owner now carries a one-line
  disambiguation; the partials owner does not.
- **`language/namespaces-and-modules.md`, "Diagnostics":** several entries are
  too terse to tell what code produces them, for example "distinct generative
  declarations with equal spelling or shape" and "missing or conflicting
  explicit re-export", the latter naming a feature that is future work.

- **Provenance:** work item 042 cold reads, 2026-11-27 and 2026-11-28.

### Older passages found by the work-item 043 reviews

Unchanged text near the sections 043 rewrote. A sentence-level review flagged
each one; none was rewritten, because it lies outside the promotion. Revisit
with the owner's teaching refresh.

- **`language/composition.md`, "Mental model":** "physical path" is used as a
  term but never defined; "mechanically safe" member behavior and the table's
  "mechanically eligible instance behavior" are discussion vocabulary; "context-
  bounded" projection is unexplained; and "same ... identity" for a published
  path can be confused with identity types. A reader cannot tell what `expose`
  generates or what limits `preferred` from the opening alone.
- **`language/composition.md`, "Visibility of published names":** "grant no
  friendship" borrows C++ vocabulary, and "A `via` target must already be
  accessible from the declaration's context" has no example; a reader cannot
  tell whether `Car` may route to a member of its own private `engine`.
- **`language/partials.md`, "Hooks":** the bullet on `final` or `varying`
  fulfillment calls `varying` an "ordinary `varying` type side" of a role that
  "writes no stance", using "stance" for `final` and `varying`, while
  qualifiers uses "stance" for transfer stances; and "Fulfillments run in
  partial definition order ... Do not rely on either order" reads as both a
  guarantee and a warning.

- **Provenance:** work item 043 sentence-level reviews, 2026-12-01.

### Older passages found by the work-item 046 reviews

Partial text whose wording 046 changed only from "grant" to "exposure". The
cold reader flagged the teaching underneath; none was rewritten, because the
change set was a word substitution. Revisit with the partials owner's teaching
refresh.

- **`language/partials.md`, "Making a partial visible" and "Partials that use
  other partials":** "An exposure applies from its position to the end of its
  block, including nested blocks" seems to conflict with "A partial sees
  another partial only when its own body exposes it". A reader cannot tell
  whether a partial declared after an exposure, inside the same namespace,
  inherits it; no example shows that case.
- **`language/partials.md`, "A type author splitting their own type" and "Put
  exposures at the top of a block":** "The type's own declarations still take
  precedence over an exposed partial's declarations" looks inconsistent with
  the later example where `FooWide.func` beats `MyFoo.func`; the first rule is
  about lookup inside the type body, the second about calls outside it, and
  neither says so. The intent-error rule is stated before its "head of block"
  exception, and "at the head of their block" does not say whether several
  opening declarations count.
- **`language/partials.md`, "Naming a partial before or besides its
  declaration":** "exact `alias partial`", "injection references", and
  "included storage" are used before they are explained; the reader needed the
  modules owner to follow the import-body restriction.
- **`language/partials.md`, "Partials from another module":** the example's
  comment states that the partial must be exported, but the member call after
  it also depends on the member being exported, which is not shown. "A partial
  crosses module boundaries the way a type does" makes the reader reconstruct
  the concrete rule.
- **Provenance:** work item 046 cold-reader review, 2026-12-10.

### `language/pointers-and-arenas.md`

#### Raw pointers

- **Blocked reader task:** understanding when a raw pointer is safe to use.
- **Evidence:** "The raw pointer remains non-owning; the containing lifecycle
  is the independently proved owner responsible for ending the nested path."
  and "losing or repointing that pointer may leave no authority able to end
  the path." The section explains safety through "lifecycle", "path",
  "provenance", and "authority" with one declaration and no example of a safe
  versus unsafe use.
- **Why material:** a reader cannot tell which raw-pointer uses compile
  without `unsafe`, which is the decision the section exists to support.
- **Revisit when:** a teaching refresh of pointers, or any change to raw
  pointer safety rules.
- **Possible direction:** show one safe member-pointer use, one that escapes
  and needs `unsafe`, and say who frees the pointee in each.
- **Provenance:** work item 038, section 10 step 5 and dry run 6.

#### Allocation disposition

- **Blocked reader task:** choosing when an allocation is destroyed and its
  storage recovered.
- **Evidence:** "Allocation independently chooses one disposition and whether
  the allocation may participate in cycle collection." The table rows say
  "When ordinary ownership or scheduled disposition closes". "Disposition" is
  used as the concept's name without a plain explanation or example.
- **Why material:** the choice changes when destructors run, which a
  programmer must predict.
- **Revisit when:** a teaching refresh of pointers or arenas.
- **Provenance:** work item 038, section 10 step 5.

### `language/qualifiers.md`

#### Type-side truth versus declaration-side permission

- **Blocked reader task:** understanding why `final` and `varying` can appear
  in two positions and what each controls.
- **Evidence:** the heading and tables use "truth", "replacement authority",
  and "Replace the entire value lifetime in place"; the section asks the
  reader to "Teach it as **capability versus permission**", which is an
  instruction to an author, not teaching.
- **Why material:** the two positions are a Zax-specific idea a newcomer will
  not expect; the abstract wording makes the distinction harder to see than
  one paired example would.
- **Revisit when:** a teaching refresh of qualifiers.
- **Possible direction:** lead with two declarations that differ only in the
  position of `final`, and show which assignments each allows.
- **Provenance:** work item 038, section 10 step 5.
