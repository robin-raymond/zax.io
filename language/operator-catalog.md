# Zax operator catalog

| Field | Value |
| --- | --- |
| Status | Current conceptual design |
| Audience | Human developers and tooling looking up recognized operator source forms |
| Applies To | Exact forms, fixity, precedence, association, reservation, and domain routing; not type-specific result semantics or a formal grammar |
| Implementation State | Not established by this repository |
| Owns | The closed symbolic and circumfix catalogs; exact language-defined phrase forms, including transfer-stance restatement, protected presence/reset/liveness, complete and wrapper-owned reconstruction `.=` forms, callable binding-kind and composition/chaining forms, opaque type probe/transfer, strong-count and allocation-root queries, cursor protocol, array capacity queries, iterable and variadic pack count, outer-cast, `inner`, `within`, and dispatch forms, `unsafe cast` source roles, and pointer-to-integer conversion; implicit literal-source adjacency, explicit merge `<\|>`, value join `<+>`, and array compound join `<+>=`; array range/splice components; reserved allocation-initializer tokens; precedence and association; protected-form classification; compact protected-domain availability; generated immediate-underlying and enum forms; call/index/splice recognition; and deferred/unavailable forms |
| Does Not Own | Complete transfer semantics ([transfer stances](transfer-stances.md)); shared operator/callable selection ([operators](operators.md), [function invocation](function-invocation.md)); phrase use and presentation ([operator phrases](operator-phrases.md)); literal declarations, payloads, merge, and required compile-time execution ([literal source and operators](literal-source-and-operators.md)); string/character join domains ([strings and characters](strings-and-characters.md)); complete [iteration and cursor behavior](iteration.md); uncommitted integer behavior ([integer literals and realization](integer-literals.md)); or cohesive type-specific behavior such as [structural shapes and compatibility](structural-shapes-and-compatibility.md), [composition](composition.md), [optional values](optional-values.md), [integer operations](integer-operator-catalog.md), [fixed-point scalars](fixed-point-scalars.md), [floating-point scalars](floating-point-scalars.md), [identity types](identity-types.md), [enums](enums.md), and [endianness](endianness.md) |
| Source / Provenance | Legacy [basics](../basics.md) operator evidence, refined against current operator, phrase, mixfix, integer, identity, and endian design |

## How to use this catalog

This catalog answers:

- Is this source form recognized?
- What fixity does it have?
- How tightly does it bind?
- How does it associate?
- Is the form open, a protected form, a protected intrinsic signature for a
  domain, custom-only, or unavailable?
- Which concept owner defines its selected type-specific behavior?

It does not say that every overload has the behavior suggested by a familiar
symbol:

```zax
myCustomLeft +! myCustomRight
```

A permitted custom overload may return any declared result shape. Protected
integer behavior for `+!` is defined separately by the
[integer operator catalog](integer-operator-catalog.md).

## Operator forms

Zax recognizes:

| Family | Representative forms |
| --- | --- |
| Arithmetic | `+`, `+?`, `+%`, `+\|`, `+!`, `delta`, `distance`, `full precision product` |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=`, `<=>` |
| Logical | `!`, `&&`, `\|\|`, `^^`, `logical nand`, `logical nor`, `logical xnor` |
| Bitwise | `~`, `&`, `\|`, `^`, `&~`, phrases, counts, masks, shifts, and rotations |
| Presence and lifecycle | `?value`, `value.`, `value .= source`, `binding kind of value`, `reset value`, `vacate value`, `unsafe vacate value`, `last value`, `move value`, `take values[range]`, `last values[range]` |
| Control information | `value->name(...)`, such as `owner->strongCount()`, `observer->alive()`, `owner->isAllocationRoot()`, `owner->isNothing()` |
| Conversion/admission | `as`, `narrowing as`, `from`, `optional from`, `narrowing from`, `unchecked from`, `unsafe from`, `pointer as UPointer` |
| Container and member navigation | `outer cast`, `dynamic outer cast`, `inner`, `within` |
| Structural compatibility | `as shape`, `as flattened shape`, `as layout`, `as flattened layout`, safe/unsafe coercive `as`, `anchor` |
| Unchecked reinterpretation | `unsafe cast` |
| Structural mapping | `>-`, `-<`, `-<>-`, with result-routing and `reshape` integration |
| Transfer stance | `value as loan`, `value as copy`, `value as move`, `value as last`, `value as deep` |
| Callable flow | Composition `>|>`, reshape composition `>|> reshape >|>`, and immediate chaining `|>` |
| Opaque lifetime | `value is type Type` |
| Literal source/value | Source merge `<\|>` and value join `<+>` |
| Mutation | Compounds including array `<+>=`, increment/decrement, `~=`, and exact phrase mutations |
| Circumfix | `\|value\|`, `\|?value\|`, `\|!value\|`, `\|\|value\|\|` |
| Delimited/multi-part | Call, index, splice, and [mixfix](mixfix-operators.md) forms |
| Allocation initializer | `@`, `@!`, with optional attached `@{...}` policy |

A type may overload a recognized form where its operand domain remains open.
Declarations cannot invent arbitrary punctuation or assign another precedence.

## Precedence and grouping

Higher levels bind first:

| Level | Forms | Grouping |
| --- | --- | --- |
| Literal source formation | Adjacent same-declaration payload segments and optional `<\|>` merge | Forms one payload before expression parsing |
| Enclosed/grouped | Parentheses and recognized circumfix forms | Delimiter-owned |
| Postfix/delimited | Call, index, member/dereference, control information `->`, post `++`/`--` families | Left-to-right chaining |
| Prefix | `?`, `!`, `~`, `~=`, `#...`, pre `++`/`--`, unary arithmetic policies | Separate applications require grouping |
| Multiplicative | `*`, `/`, `%`, `full precision product`, and accepted policy variants | Left |
| Additive | `+`, `-`, accepted policy variants, `delta`, `distance` | Left |
| Literal join | `<+>` | Left for join chains; group when mixed with another value-operator level pending final placement |
| Shift/rotate/callable flow | `<<`, `>>`, `>>>`, `<<<`, `<<%`, `>>%`, modulo-count phrases, multiword operations; composition `>|>` and chaining `|>` | Left |
| Ordinary phrase | Conversion/admission forms, protected phrase forms, newly declared phrases | Left |
| Relational | `<`, `<=`, `>`, `>=`, `<=>` | Ungrouped chaining is an intent error |
| Equality | `==`, `!=` | Ungrouped chaining is an intent error |
| Bitwise AND | `&`, `&~`, `bitwise nand` | Left |
| Bitwise XOR | `^`, `bitwise xnor` | Left |
| Bitwise OR | `\|`, `bitwise nor`, `bitwise or not` | Left |
| Logical AND | `&&`, `logical nand`, `logical and not` | Left |
| Logical XOR | `^^`, `logical xnor` | Left |
| Logical OR | `\|\|`, `logical nor`, `logical or not` | Left |
| Conditional | `condition ?? trueValue ;; falseValue` | Right-nesting |
| Assignment/compound | `=`, protected `.=` complete/contained reconstruction, compounds including `<+>=`, exact phrase mutations | Right |
| Swap | `<<>>` | Left |

Every newly declared phrase uses ordinary phrase precedence. A language-defined
phrase may instead use its fixed family level, as `delta`, `distance`, logical,
bitwise, shift, and mutation phrases do.

Precedence belongs to the source form, never to the receiver type.

### Grouping-required comparisons

Ungrouped relational and equality chains are rejected:

```zax
myA < myB < myC   // error: grouping required
myA == myB == myC // error: grouping required
```

Explicit grouping may be valid when the intermediate result supports the next
operation.

## Fixity and adjacency

Symbolic whitespace presents fixity:

```zax
isOff := !myValue            // pre-unary
myPrevious := myValue++      // post-unary
mySum := myLeft + myRight    // binary
```

The longest recognized token wins. Separate unary applications require grouping:

```zax
--myValue                    // one pre-decrement
myNegated := -(-myValue)     // two negations
myRestored := !(!myValue)    // two logical negations
```

A phrase component uses pre-unary, post-unary, or binary fixity:

```zax
MyValueType :: alias type type of myValue       // pre-unary phrase
myPosition := myBits trailing set bit position  // post-unary phrase
myReady := myLeft logical nand myRight          // binary phrase
```

Recognition forms every structurally complete candidate rather than taking the
longest word sequence. Phrase use, grouping, fencing, and presentation are
defined by [Zax operator phrases](operator-phrases.md).

## Results and overloads

An operator may declare zero, one, or several results. A nested expression
requires one usable value:

```zax
mySum:, myCarry: = myCustomLeft + myCustomRight

myCombined := myCustomLeft + myCustomRight
// error when the selected operation has two mandatory results
```

Several results do not become an implicit tuple or anonymous structure. Shared
result routing belongs to [Zax function invocation](function-invocation.md).

A built-in operator's result label is
[incidental](function-invocation.md#incidental-labels). A built-in result used
as a call input therefore binds by position and never raises the single-result
intent error, even next to a parameter named `result`:

```zax
record final : ()(total : Integer, result : Integer) = {
}

myLeft := 2
myRight := 3
myResult := 10
record(myLeft + myRight, myResult)   // the sum fills total by position
```

A programmer-declared operator follows the labels and markings in its own
declaration.

## Protected domains

User code cannot claim a signature whose every operand belongs to a closed
intrinsic family, whether or not Zax currently supplies that exact operation.

| Family | Current routing |
| --- | --- |
| `Boolean` | Protected truth, equality, logical, assignment, and related forms are summarized below |
| Exact integers | Protected availability and results are in the [integer operator catalog](integer-operator-catalog.md) |
| Exposed integer identities | Receive the applicable identity-adjusted protected integer surface |
| Pointer-representation integers | Follow the applicable integer identity; pointer objects remain separate |
| Floating point | Protected format-specific behavior is owned by [floating-point scalars](floating-point-scalars.md) |
| Fixed-point | Protected coefficient/scale behavior is owned by [fixed-point scalars](fixed-point-scalars.md) |
| Unbounded numeric types | Domain held for the language pending focused numeric review |
| Other closed intrinsic families | Reserved where focused type work has not established behavior |
| Extensible library families | Library-owned; recognition does not by itself close a type such as `String` |

Aliases retain protection only when they retain the underlying identity. Missing
required protected support means the toolchain is incomplete, not that a program
failed to link an optional library.

## Boolean forms

### Symbolic forms

| Operation | Form | Exact Boolean evaluation |
| --- | --- | --- |
| Identity/status | `?myValue` | Return the Boolean value |
| Negation | `!myValue` | Return its opposite |
| AND | `myLeft && myRight` | Skip right when left is false |
| OR | `myLeft \|\| myRight` | Skip right when left is true |
| XOR | `myLeft ^^ myRight` | Evaluate both |

Other valid operand shapes are ordinary eager overloads and may return another
result shape.

### Exact logical phrases

| Operation | Exact form | Level | Exact Boolean evaluation |
| --- | --- | --- | --- |
| NAND | `logical nand` | Logical AND | Skip right when left is false |
| AND-NOT | `logical and not` | Logical AND | Skip right when left is false |
| NOR | `logical nor` | Logical OR | Skip right when left is true |
| OR-NOT | `logical or not` | Logical OR | Skip right when left is true |
| XNOR | `logical xnor` | Logical XOR | Eager |

Exact Boolean AND/OR-derived forms short-circuit and form mixfix-consumption
barriers. Exact Boolean XNOR is eager. Permitted custom implementations are
ordinary eager operations at the form's fixed level.

Exact phrase mutation forms use assignment precedence:

```zax
myFlag logical and assign myRight
myFlag logical nand assign myRight
myFlag logical and not assign myRight
myFlag logical or assign myRight
myFlag logical nor assign myRight
myFlag logical or not assign myRight
myFlag logical xor assign myRight
myFlag logical xnor assign myRight
```

### Complement fallback

Fallback exists only for:

```text
?  <-> !
== <-> !=
<  <-> >=
<= <-> >
```

Direct selection happens first. Only absence of an applicable direct operation
attempts the counterpart. The counterpart must resolve directly and return
exactly `Boolean`; the language then applies protected Boolean negation.

Fallback never swaps operands, combines comparisons, recurses, or bypasses an
ambiguous/unavailable direct candidate.

## Integer form menu

This section records exact integer-related forms and their levels. Complete
protected behavior is in the
[integer operator catalog](integer-operator-catalog.md).

Plain arithmetic, mathematical shifts, and width-invariant binary bitwise forms
can be used before number literals have selected a width:

```zax
myByte : U8 = 200 + 55
myShifted := 1 << 3
myBits := 55 ^ 77
```

Complement is available before commitment only when value and sign intent leave
one result at every fitting width. Zero-fill shift, rotation, counts, mutation,
and policy/reporting forms need a concrete integer type:

```zax
myComplement := ~1 // error: signed and unsigned results differ
myRotated := 1 <<% 2 // error: no concrete width
```

[Zax integer literals and realization](integer-literals.md) defines that
boundary. This catalog continues to own the exact forms and precedence.

### Arithmetic and mutation forms

```text
Required:          +   -   *   /   %
Optional:         +?  -?  *?  /?  %?
Wrapping:         +%  -%  *%
Saturating:       +|  -|  *|
Combined report:  +!  -!  *!
Wrapped report:   +!% -!% *!%
Saturated report: +!| -!| *!|
```

Compound forms append `=` where defined.

Pre/post increment and decrement recognize:

```text
Increment: ++  ++?  ++%  ++|  ++!  ++!%  ++!|
Decrement: --  --?  --%  --|  --!  --!%  --!|
```

### Signedness, exact difference, and distance

For a concrete integer, pre-unary `+` and its policy variants request the
signedness counterpart. For an uncommitted integer, plain pre-unary `+` toggles
sign intent before realization; policy variants require commitment.

`delta` and `distance` are exact language-defined binary phrases at additive
precedence.

### Fixed-point full-precision product

`full precision product` is an exact language-defined binary phrase at
multiplicative precedence:

```zax
myFull := myLeft full precision product myRight
```

It applies to like fixed-point identities and returns the associated widened
type able to represent the complete coefficient product and doubled fractional
precision. Complete result and arithmetic behavior is defined by
[fixed-point scalars](fixed-point-scalars.md#full-precision-product).

Fixed-point `%` uses the ordinary multiplicative remainder form with like
fixed-point operands. Its quotient truncates toward zero, its result retains the
operand identity, and a zero divisor fails. Complete behavior is defined by
[fixed-point scalars](fixed-point-scalars.md#remainder).

### Bitwise forms

```text
~   ~=   &   |   ^   &~
&=  |=   ^=  &~=
```

Exact bitwise phrases use their family levels:

```text
bitwise nand
bitwise xnor
bitwise nor
bitwise or not
```

Their direct mutation phrases append `assign`.

### Counts, masks, positions, and reductions

```text
#    #<   #>
#~<  #~>
#&   #|   #^
#~&  #~|  #~^
```

Exact post-unary position phrases:

```text
leading set bit position
trailing set bit position
```

### Shifts and rotations

```text
<<   >>   >>>   <<%   >>%
```

Compounds append `=`.

Exact modulo-count phrases use shift/rotate precedence:

```text
shift left modulo
shift right modulo
logical shift right modulo
```

Their mutation forms append `assign`.

`<<<` and `<<<=` remain recognized custom-only forms with no protected basic
integer operation.

### Multiword and arrangement concepts

The following concepts are held for future numeric work:

- multiword logical/arithmetic/zero-fill shifts;
- multiword rotations;
- funnel shifts;
- writable multi-place forms;
- bit reversal;
- byte reversal;
- masked extraction; and
- masked deposit.

Exact multiword/reversal/extraction words are not established.

## Conversion and admission forms

These open language-defined forms use ordinary phrase precedence:

```zax
myConverted := mySource as DestinationType
myNarrow := mySource narrowing as DestinationType

myValue := MyIdentity from mySource
myOptional := MyIdentity optional from mySource
myNarrowIdentity := MyIdentity narrowing from mySource
myUnchecked := MyIdentity unchecked from mySource
myUnsafe := MyIdentity unsafe from mySource
```

`as` and `narrowing as` use the left value for receiver discovery. The right
operand is a complete type argument. Programmer-declared `as` conversion is
taught by [Zax conversions and casts](casting.md#writing-your-own-as).

Plain `as` may declare that type argument as a contextual anchor when the left
side is an uncommitted integer:

```zax
myByte := 55 as U8
```

This follows the shared contextual-completion mechanism rather than a
literal-specific rewrite. Protected optional and narrowing integer forms require
an already concrete left receiver.

`from`, `optional from`, `narrowing from`, `unchecked from`, and `unsafe from`
use the destination type identity as receiver.

Integer-specific behavior belongs to the
[integer operator catalog](integer-operator-catalog.md). General identity
admission/projection belongs to [Zax identity types](identity-types.md).

A pointer converts to its memory domain's pointer-representation integer
through a protected intrinsic signature:

```zax
myAddress : UPointer = myPointer as UPointer
```

The reverse direction is the integer source role of `unsafe cast`, listed
below. Both are defined by
[Zax conversions and casts](casting.md#pointers-and-integers).

User-defined words do not independently grant unsafe authority. A programmer
phrase may contain the word `unsafe`, such as `unsafe as`, but it is an ordinary
phrase word there.

### Structural compatibility forms

These exact safe forms are protected:

| Relationship | Exact source pattern | Deciding distinction |
| --- | --- | --- |
| Direct shape | `<source> as shape <DestinationType>` | Names and direct boundaries participate |
| Flattened shape | `<source> as flattened shape <DestinationType>` | Eligible containment flattens; leaf names participate |
| Direct layout | `<source> as layout <DestinationType>` | Names do not participate; direct boundaries remain |
| Flattened layout | `<source> as flattened layout <DestinationType>` | Eligible boundaries and names do not participate |

Posture restatement supplies the destination from context:

| Offered posture | Exact source pattern |
| --- | --- |
| Direct shape | `<source> as compatible shape` |
| Flattened shape | `<source> as compatible flattened shape` |
| Direct layout | `<source> as compatible layout` |
| Flattened layout | `<source> as compatible flattened layout` |

Every safe form preserves complete qualifications.

An optional trailing source anchor selects where one contiguous resident region
begins:

| Context | Exact source pattern |
| --- | --- |
| Written destination | `<source> as layout <DestinationType> anchor <source-path>` |
| Destination supplied by context | `<source> anchor <source-path>` |

`anchor` is not the numeric contextual type anchor or the mixfix receiver
anchor.

Coercive forms remain local and produce reference views:

| Relationship | Exact source pattern |
| --- | --- |
| Safe direct layout coercion | `<source> as coercive layout <DestinationType> &` |
| Safe flattened layout coercion | `<source> as coercive flattened layout <DestinationType> &` |
| Unsafe direct layout coercion | `<source> unsafe as coercive layout <DestinationType> &` |
| Unsafe flattened layout coercion | `<source> unsafe as coercive flattened layout <DestinationType> &` |
| Safe anchored coercion | `<source> as coercive layout <DestinationType> & anchor <source-path>` |
| Unsafe anchored coercion | `<source> unsafe as coercive layout <DestinationType> & anchor <source-path>` |

Safe coercion proves source-to-destination validity and, for writable views,
that destination writes preserve source validity. `unsafe` accepts an unproved
validity precondition or a restoration obligation after writes. Neither form is
a declarable posture or grants qualification authority. Complete behavior
belongs to
[structural shapes and compatibility](structural-shapes-and-compatibility.md#coercive-reference-views).

Unchecked reinterpretation is the separate protected form `unsafe cast`:

| Source role | Exact source pattern |
| --- | --- |
| Pointer | `<pointer> unsafe cast <DestinationType> *` |
| Value place | `<value> unsafe cast <DestinationType> &` |
| Reference | `<reference> unsafe cast <DestinationType> &` |
| Pointer-representation integer | `<address> unsafe cast <DestinationType> *` |

There is no bare by-value `<value> unsafe cast <DestinationType>` form. The
destination may be any pointer role; only the pointee type changes. Complete
behavior belongs to
[Zax conversions and casts](casting.md#unchecked-reinterpretation-with-unsafe-cast).

The mapping-bound protected forms are:

| Operation | Exact source pattern |
| --- | --- |
| Decompose one source | `<destination mappings> >- <source>` |
| Recompose results | `<destination> -< <producer>` |
| Recompose results as an expression | `-< <producer>` (anonymous value) or `<type> -< <producer>` |
| Update an existing destination | `<destination> -<>- <source>` |
| Update through a reshape | `<destination> -<>- <reshape> -<>- <source>` |
| Construct through automatic transformation | `<destination context> = -<>- <source>` |
| Construct through a reshape | `<destination context> = -<>- <reshape> -<>- <source>` |
| Transform one named result | `<source-result label>: -<>- [<reshape> -<>-] <destination>` |
| Transform one positional result | `: -<>- [<reshape> -<>-] <destination declaration>` |

Multiple-result routing keeps its ordinary final
`= <producer>` boundary. Transformation belongs only to entries that contain
`-<>-`; it is never enabled for the complete result sequence.

These forms receive their grouping from declaration, call, and result-mapping
grammar rather than from ordinary arithmetic-expression precedence. The one
expression form, a leading `-< <producer>`, applies to the invocation that
follows it and has greater precedence than `|>`, as the chaining forms below
show.

Complete semantics, visual mnemonic, costs, and failures belong to
[Zax structural shapes and compatibility](structural-shapes-and-compatibility.md).

### Outer-cast forms

These exact binary phrase forms use ordinary phrase precedence and are
protected operations: user code cannot declare any of them.

```zax
proved : Container readonly loan & =
  knownMemberReference outer cast Container.member
short : Container readonly loan & =
  knownMemberReference outer cast Container          // Container holds the member's type in one place
checked : Container readonly loan & ? =
  dynamicMemberReference dynamic outer cast Container
safe<exact-origin>{
  claimed : Container readonly loan & =
    claimedMemberReference outer cast Container.member
}
ownerBack : Container loan * unique =
  dynamicContractOwner dynamic outer cast Container as move
```

On an ordinary member, the right operand of plain `outer cast` is a member
path, which may cross several levels, or a type when that type holds the
operand's type in exactly one place. On a contract lens, it is always the
original type. Plain `outer cast` requires static proof, under the selected
language contract (the language's analysis rules, unrelated to a Zax
`contract` declaration), that every origin reaching this site is that path,
or a `safe<exact-origin>{...}` claim. It produces a non-optional result
without a check.

The right operand of `dynamic outer cast` is a type identity, as for
`is type Type`, not a member path. The cast checks at run time using what the
operand carries: a containment path, a contract lens's dispatcher, or a
managed pointer's control block. A reference operand produces an optional
reference; a pointer operand produces a same-role pointer that is vacant on
failure. If the selected contract also proves the exact origin, retaining the
checked form requires `intent<redundant-outer-check>`; compiler-private proof
does not. A `safe<exact-origin>{...}` claim may wrap either form: around plain
`outer cast` it supplies the unproved origin, and around `dynamic outer cast`
it skips the check, so a reference operand produces a non-optional reference.

Because the right operand of `dynamic outer cast` is a type, a following
post-unary stance applies to the whole cast: the last example means
`(dynamicContractOwner dynamic outer cast Container) as move`, and the stance
applies to the operand pointer's ownership. Parentheses are also valid. An
outer cast of a `strong`, `weak`, or `unique shareable` pointer gives a
pointer with the same role and control block.
Complete behavior belongs to
[Zax containment paths](containment-paths.md#outer-casts).

### Interior-pointer form

`inner` is a pre-unary phrase whose operand is a member path starting at a
pointer:

```zax
engine : Engine * strong = inner car.engine
```

The language owns `inner` through a protected intrinsic signature on
pointer-rooted member paths; a programmer type may declare its own `inner` for
other operands. It binds at ordinary phrase precedence, and its path operand is
recognized as a path rather than evaluated as a value. Following `as` phrases
group from the left around the whole form:

```zax
narrowed : MyInnerType * dynamic unique = inner container.b as dynamic as last
// ((inner container.b) as dynamic) as last: the transfer applies to container, never to b
```

Complete behavior belongs to
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#interior-pointers).

### Containment-path assertion

`within` is a binary phrase allowed only directly before `as dynamic` or
`as static`. Its left operand is the path being formed. Its right operand is
the member path at which the start of that path sits, or, when exactly one
candidate exists, the outer type alone:

```zax
view : Engine readonly loan & dynamic = carView.engine within Depot.garage.car as dynamic
// (carView.engine within Depot.garage.car) as dynamic: carView must sit at Depot.garage.car
```

It changes no value or type; it makes the compiler reject the formation unless
the selected language contract proves that path. Complete behavior belongs to
[Zax containment paths](containment-paths.md#forming-a-dynamic-reference-or-pointer).

## Transfer-stance forms

These exact post-unary phrases are protected forms at ordinary phrase precedence:

| Form | Result role |
| --- | --- |
| `value as loan` | Keep the value's type; allow only a parameter or receiver that borrows the value as a loan |
| `value as copy` | Keep the value's type; ask for a copy |
| `value as move` | Keep the value's type; allow moving its contents out |
| `value as last` | Keep the value's type; allow taking everything, leaving the value finished |
| `value as deep` | Keep the value's type; ask for an independent copy |

The form itself copies, moves, and calls nothing. The function or constructor
that receives the value does the work and decides what the original holds
afterward.

Post-unary stance restatement is distinct from binary conversion:

```zax
converted := source as DestinationType
moved := source as move
```

Phrase recognition needs no exact phrase fence. Complete stance meaning and
fallback are defined by [Zax transfer stances](transfer-stances.md).

Repeated restatement groups from the left at ordinary phrase precedence:

```zax
result := source as move as copy
// (source as move) as copy; result is built with copy
```

This is legal but normally pointless: nothing receives the intermediate
`move`, so `as copy` replaces it and nothing is moved.

## Dispatch forms

These exact post-unary phrases are protected forms at ordinary phrase
precedence. Most pass a value whose type has a fulfill member of a contract to
a place that expects that contract; the last row forms a static or dynamic
reference or pointer to an ordinary value or member:

| Form | Result role |
| --- | --- |
| `value as static` | A static reference or borrowing pointer to `value`'s fulfill member of the expected contract, for code the compiler builds for `value`'s concrete type |
| `value as dynamic` | A dynamic reference or borrowing pointer to that fulfill member, which also holds that fulfill member's dispatcher |
| `value.member as static`, `value.member as dynamic` | The same, for the named fulfill member |
| `pointer as dynamic as last`, `pointer.member as dynamic as last` | Grouped as `(pointer as dynamic) as last`: an owning dynamic contract pointer, formed from the owning `pointer` and accepted by an owning contract-pointer destination; `as move` works the same way |
| `parameter as dispatched` | Passes on a contract parameter that lets the caller choose, or a generic parameter with no dispatch written, with the dispatch it has in that compiled body: the caller's choice, or static in a generic's instantiation for a concrete type |
| `value as static`, `value as dynamic`, `value.member as static`, `value.member as dynamic`, for an ordinary type | A static or dynamic reference or pointer whose containment path is the written member path, or no container for a standalone value ([containment paths](containment-paths.md#dispatch-on-references-and-pointers)) |

`as` phrases group from the left. A later `as` phrase replaces an earlier one
only when both write a transfer stance or both write a dispatch choice, so
`(pointer as dynamic) as last` gives dynamic dispatch and a `last` transfer
together. Whenever a contract pointer is
formed from a path that starts at `pointer`, the path only selects the
fulfill member and does not dereference `pointer`; a following transfer
stance applies to `pointer`.

Without a member name, the compiler looks for the one fulfill member of the
expected contract that counts toward `satisfies`: visible everywhere the type
is visible, not `private`, and not added by a partial. When the type has no
such member or more than one, the shorthand is an error; if a suitable member
is visible where the call is written, the programmer names it, as in
`myBadge.back as static`. Complete behavior is defined by
[Zax contracts](contracts.md#passing-a-contract-to-a-function).

## Replacement, optional, pointer, and function lifecycle forms

These exact forms are protected intrinsic signatures for their recognized
operand domains:

| Form | Fixity/level | Result role |
| --- | --- | --- |
| `?value` | Symbolic prefix | Return exactly `Boolean` presence for optional, variant, pointer, function, or `once` receiver domains |
| `value.` | Grammar-recognized postfix access | Produce boxed access after static presence proof |
| `value .= source` / `value .= [{...}]` | Protected binary at assignment precedence | On an empty result slot or an empty explicitly controlled constructor member, perform first construction; on a writable varying resident, completely reconstruct it, selecting `+++ replacement` or ordinary `---`/`+++` fallback; return discardable access to the place with the path's qualifications |
| `<routing entries> .= <producer>` | Statement-level result-routing group | Apply `.=` to every existing destination (first construction or replacement) and construct every new declaration; never assigns; produces no expression value |
| `wrapper .= source` / `wrapper .= [{...}]` | Protected binary at assignment precedence | Re-deliver direct or packet construction inputs to an optional payload; return fresh payload access |
| `variant.name .= source` / `variant.name .= [{...}]` | Protected binary at assignment precedence | Select and reconstruct the named variant payload; return fresh payload access |
| `variant .= [{...}]` | Protected binary at assignment precedence | Reconstruct absent or one named-present variant state; return wrapper access |
| `binding kind of value` | Pre-unary phrase at ordinary phrase level | Report the installed callable target mode |
| `reset value` | Pre-unary phrase at ordinary phrase level | Leave an optional or variant absent, release a pointer relationship and leave vacancy, or release a callable representation and leave an unavailable function |
| `vacate value` | Pre-unary phrase at ordinary phrase level | Discard a proved non-owning raw pointer address without disposition and leave vacancy |
| `unsafe vacate value` | Pre-unary phrase at ordinary phrase level | Accept responsibility for an opaque but potentially valid raw-pointer disposition relationship; never available to managed pointers or a proved guaranteed leak |
| `last value` | Pre-unary phrase at ordinary phrase level | Same optional type; pass it on with `last`, and empty the optional when the call ends |
| `move value` | Pre-unary phrase at ordinary phrase level | Same optional type; pass it on with `move`, without emptying the optional |
| `take values[range]` | Pre-unary phrase with one splice component, at ordinary phrase level | On an array: extract the range into a new owning array and remove it from the source. On a slice: shrink the slice and return the taken part, for a range written from the start, to the end, or as `[..]` |
| `last values[range]` | Same skeleton as `take values[range]` | Exactly `(take values[range]) as last`; never separately declared |

`take values[range]` and `last values[range]` are each recognized as one form,
as direct splice assignment is, so `take` acts on the array or slice together
with its range rather than on a temporary slice. For intrinsic arrays and
slices, both are [protected forms](#protected-forms) that no declaration can
redefine; a custom type may declare its own `take` as a
[mixfix](mixfix-operators.md#call-index-and-splice-components). A pre-unary
phrase applies before a following post-unary phrase at the same level, so
`take values[2..<5] as last` means `(take values[2..<5]) as last`. Complete
behavior is defined by
[Zax arrays and slices](arrays-and-slices.md#taking-elements-out-with-take).

Protected optional forms are distinct from generic post-unary stance
restatement. Complete optional behavior and source consequences are defined by
[Zax optional values](optional-values.md). Complete `.=` replacement is defined
by [construction, replacement, and destruction](construction-and-destruction.md#reconstructive-replacement).
Variant `.=` and reset behavior is defined by [Zax variants](variants.md).
Pointer `reset` is defined by
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#resetting-a-pointer).
Pointer `vacate`, function presence/reset, and receiver-presence behavior are
defined by [Zax Nothing instances](nothing-instances.md).

`value is type Type` is an ordinary-phrase-level protected binary form whose
right operand is a concrete type identity. It probes the exact hidden type of an
opaque owner or observer without recovering access.

`value is recoverable as DestinationType` is a separate protected binary form
at the same level. Its right operand is a whole destination type with its
qualifiers and stance, such as `MyType readonly loan &`, and the test is true
only when recovery from the opaque value into that destination would succeed.
The right operand ends at the type, so a following post-unary phrase applies
to the whole test. Complete behavior belongs to
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#opaquereferenceobserver).

Recovering typed ownership without the type check uses the ordinary recovery
`opaque as last` inside a `safe<opaque-type>{...}` claim rather than a
separate phrase; complete behavior belongs to
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#safe-owner-recovery).

`>|>` is the protected callable-composition form, at shift/rotate precedence
with left association. It is one token, so `first >|> second` never reads as
`>` followed by `|>`.
`callable >|> reshape >|> callable` is recognized as one three-component
composition mapping form. `|>` is the protected immediate chaining form at the
same level. Complete behavior belongs to
[Zax lambdas and callable composition](lambdas-and-callable-composition.md).

A postfix `reshape` attaches to the invocation just before it, as `catch` and
`except` clauses do, and it binds more tightly than `|>`. In a chain, it
therefore relabels the stage it is written on, never the chain so far:

```zax
produce final : (head : String, tail : String)() = {
}

consume final : ()(first : String, second : String) = {
}

SwapNames :: reshape {
  head: second:
  tail: first:
}

produce() reshape SwapNames |> consume()   // reshapes produce(), then chains
```

A leading `-<` also has greater precedence than `|>`, so `x |> -< produce()` is one
stage: `x` is carried into `produce()`, and its results become one value before
the chain continues.

Retained `>|>` composition instead recognizes a reshape as its own middle
component, as described above.

`T? ?` is two optional type layers and requires the separating space. Compact
`T??` contains the conditional-expression token. `[{}]` is the canonical
zero-entry construction packet; neither form is an independently overloadable
operator. Their source boundaries are owned by
[Zax source structure](source-structure.md#optional-layers-and-empty-construction-packets).

## Control information: `->`

`.` reaches a value. `->` reaches the information Zax keeps *about* a place:
a pointer's allocation record, its control block, or its containment path, or a
gated place's governing mutex. A `->` call never reads or writes the value
itself, although one of them, `->grant(lock)`, returns a path to it after
checking a lock ([Zax threading](threading.md#taking-a-grant-with-grant)):

```zax
owner : MyValue * strong = @
observer : MyValue * weak = owner

owner.refresh()              // . reaches the MyValue
count := owner->strongCount() // how many strong owners the control block records
alive := observer->alive()    // whether strong ownership is still open
```

Readers coming from C or C++ should note the difference: there, `p->x`
reaches the pointee. In Zax, `p.x` does that, and `p->` calls report on the pointer.

- Every `->` operation is a call, written with parentheses, because each one
  observes or acts at a moment. A count or liveness answer may be stale as soon
  as it returns.
- The language defines which calls exist for each kind of place. Programmer
  types cannot declare `->` calls. Calling one that a place's type does not
  support is a compile error.
- `->` has the precedence of member access. With
  `holder : MyValue * strong * unique`, `holder->isAllocationRoot()` reports on
  the outer `unique` pointer, and `holder.->isAllocationRoot()` reports on the
  inner `strong` pointer that `holder.` reaches.
- A reference has no `->` of its own: `->` on a reference reports on the
  referenced place, as `.` reaches the referenced value.

The pointer calls, what they answer, and how a known answer interacts with
`if compile` are defined by
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#asking-about-a-pointer-with--).
Callable bindings answer `->alive()` as defined by
[Zax lambdas and callable composition](lambdas-and-callable-composition.md).

## Protected forms

A **protected form** is an exact form that user code cannot declare for any
receiver. By contrast, a protected intrinsic signature reserves only the
language's operand domain and leaves the same spelling open for programmer
types.

The transfer-stance forms, structural compatibility and coercion forms,
`anchor`, `unsafe cast`, and the outer-cast forms listed above are protected
forms. So are these query forms:

| Exact form | Receiver/shape | Broad behavior | Deferred refinement |
| --- | --- | --- | --- |
| `type of` | Pre-unary expression | Concrete selected static type without execution | Anonymous/qualified identity, reflection |
| `active size of` | Pre-unary type-identity operand | Byte size in the environment running the code | Complete layout/context |
| `target size of` | Pre-unary type-identity operand | Byte size in the target environment | Complete layout/context |
| `host size of` | Pre-unary type-identity operand | Byte size in the compiler-host environment | Complete layout/context |
| `active alignment of` | Pre-unary type-identity operand | Required alignment in the environment running the code | Complete layout/context |
| `target alignment of` | Pre-unary type-identity operand | Required alignment in the target environment | Complete layout/context |
| `host alignment of` | Pre-unary type-identity operand | Required alignment in the compiler-host environment | Complete layout/context |
| `active offset of`, `target offset of`, `host offset of` | Binary member path and containing type | Byte offset to member path in the named environment | Member-designator grammar/layout |
| `is constant` | Post-unary expression | Whether the expression is a [compile-time value](compile-time-code.md#compile-time-values) | None; the rule is defined there |
| `is final` | Post-unary type-use query | Underlying place final/varying truth | Qualifier reflection |
| `is immutable` | Post-unary value/type-use query | Value-lifetime mutability truth | Qualifier reflection |
| `is readonly` | Post-unary access/type-use query | Access capability truth | Qualifier reflection |

Every layout query names its environment; there is no plain `size of`,
`alignment of`, or `offset of`. Why, and how to choose among `active`,
`target`, and `host`, is explained in
[layout queries name their environment](compile-time-code.md#layout-queries-name-their-environment).

A type-information operation is planned but has no exact words yet. It will
return immutable, readonly, final metadata about a concrete type identity.

## Generated underlying and enum forms

Enums and identities receive immediate-boundary type/value forms:

| Operation | Exact form | Behavior owner |
| --- | --- | --- |
| Immediate underlying type | `MyType underlying type` | Enum or identity type model |
| Immediate underlying value | `myValue underlying value` | Enum or identity type model |

An identity or enum original-definition body additionally receives a private
final post-unary place form:

| Operation | Exact form | Behavior owner |
| --- | --- | --- |
| Private immediate underlying place | `myValue underlying place` | Identity or enum type model |

These forms are regenerated for each outer boundary and are not mechanically
forwarded by identity exposure. `underlying place` remains private to the
original defining authority and requires an instance receiver. Complete enum
owner behavior is defined by [Zax enums](enums.md).

Every enum additionally receives:

| Operation | Exact form | Behavior owner |
| --- | --- | --- |
| Backing projection | `myEnum as UnderlyingType` | Enum owner |
| Raw adoption | `MyEnum unsafe from myRaw` | Enum and safety model |

The exact underlying type argument is required for backing projection. Raw adoption
is a defined unsafe permission that bypasses the enum's ordinary admission
policy and preserves the exact backing representation.

Every enum also receives overridable comparison defaults using the comparison
forms cataloged above. A `flags` enum receives overridable defaults for `|`,
`&`, `^`, `&~`, and their direct mutation forms. Exact availability and
type-specific behavior are defined by [Zax enums](enums.md).

## Iteration protocol phrases

`each from` recognizes these receiver-owned phrase forms:

| Phrase words | Use shape | Protocol role |
| --- | --- | --- |
| `iterate` | `iterate <source>` | Produce an initial cursor or optional cursor |
| `value at` | `value at <cursor>` | Produce the current value, reference, or proxy |
| `advance` | `advance <cursor>` | Mutate to a successor and return `Boolean`, or return a replacement cursor or optional cursor |
| `erase and advance` | `erase and advance <cursor>` | Erase current and mutate to or return a successor |
| `erase` | `erase <cursor>` | Erase current without producing a successor |

These are language-recognized protocol forms that a source or cursor type may
declare on its own receiver. They are not global extension points and do not
create a generic iterator constraint by themselves. Complete acquisition,
result-shape, progression, erasure, and availability behavior is owned by
[Zax iteration](iteration.md#cursor-driven-from-traversal).

An iterable may additionally declare:

| Phrase words | Use shape | Protocol role |
| --- | --- | --- |
| `count` | `<source> count` | Return the exact non-consuming `IndexSize` count for the corresponding traversal |

The `count` operation is optional. A provided operation returns a concrete
count and promises exact agreement with traversal. Array construction may use
it for reservation; complete behavior is in
[Zax arrays and slices](arrays-and-slices.md#iterable-contributions).

The same post-unary `count` phrase also works on a variadic pack and on a
variadic type parameter. The language provides it, rather than the pack or type
parameter declaring it:

| Use shape | Result |
| --- | --- |
| `<pack> count` | The number of items in the pack, as a compile-time `IndexSize` |
| `<type pack> count` | The number of types in the pack, as a compile-time `IndexSize` |

```zax
average final : (result : Float)(values ... : Float)
  requires values count >= 1 = {
}
```

Here `average` uses the count in its `requires` clause to insist on at least
one value. [Zax variadics](variadics.md#inside-the-body) covers packs in full.

## Array capacity forms

Intrinsic arrays provide exact pre-unary query phrases:

```zax
actual := capacity of values
suggested := suggested capacity of values

minimum := minimum length of MyArrayType
maximum := maximum length of MyArrayType
```

`capacity of` returns concrete `IndexSize`. `suggested capacity of` returns
`IndexSize?`, absent when no suggestion is present.

`minimum length of` receives an array type and returns concrete `IndexSize`.
`maximum length of` returns `IndexSize?`, absent for an open maximum. Current
value length uses the ordinary `array.length()` callable.

Mutating reserve, trim, and suggest operations are ordinary array callables
rather than phrase operators.
Complete behavior belongs to
[Zax arrays and slices](arrays-and-slices.md#length-capacity-and-suggestion-are-different).

## Endianness reference

Endian type teaching belongs to [Zax endianness](endianness.md). Endianness is
an intrinsic scalar property rather than an enum boundary. Its compact
conversion surface is:

| Concern | Form |
| --- | --- |
| Numeric conversion | `myLittle as Scalars.Integers.Big.U32` |
| Active-environment conversion | `myBig as U32` |
| Byte-preserving local view | `myLittle as coercive layout Scalars.Integers.Big.U32 &` |
| Representation extraction/adoption | Concept accepted; exact words remain unsettled |

Each concrete-endian specialization receives its scalar family's complete
applicable protected surface. Mixed-endian operands require explicit numeric
conversion.

## Circumfix forms

The closed circumfix catalog begins with:

| Opening/closing | General operation |
| --- | --- |
| `\|` ... `\|` | Required magnitude |
| `\|%` ... `\|` | Wrapping magnitude |
| `\|?` ... `\|` | Optional magnitude |
| `\|!` ... `\|` | Combined magnitude report |
| `\|\|` ... `\|\|` | Norm-like operation |
| `\|\|` ... `\|` | Intent-gated saturating magnitude |

Protected integer behavior is in the
[integer operator catalog](integer-operator-catalog.md).

Natural unacknowledged source is a confusable-form intent error:

```zax
||myValue| // error: explicit intent acknowledgement is required
```

The operation is available when an intent acknowledgement confirms the
asymmetric interpretation:

```zax
intent<asymmetric-saturating-magnitude>{ ||myValue| }
```

The category and its defined-but-suspicious source contract are owned by
[Zax intent acknowledgements](intent-acknowledgements.md). `bare{...}` is the
separate strict keyword-neutral source enclosure defined by
[Zax source structure](source-structure.md#keyword-neutral-bare-source); it does
not acknowledge this form.

`|myValue||` has no assigned operation.

## Assignment and swap forms

Assignment uses:

```zax
myDestination = mySource
```

It is right-associative. Declaration initialization remains separate syntax.
The generated same-type form returns readonly `copy` access to its destination
receiver, allowing:

```zax
myFirst = mySecond = myThird
```

Access returned by protected assignment forms is discardable, so each is also
a complete statement; see
[Zax operators](operators.md#discardable-access-from-assignment-forms).

Custom assignment may declare another result shape. Exact generated signatures
and reconstructive replacement belong to
[construction, replacement, and destruction](construction-and-destruction.md#generated-copy-construction-and-assignment).

Swap uses:

```zax
myLeft <<>> myRight
```

It is left-associative.

Protected integer behavior belongs to the
[integer operator catalog](integer-operator-catalog.md). Lifecycle-specific
assignment/replacement remains with its lifecycle owner. Optional `T? = T?`
assigns state within a mutable continuing wrapper; `T? .= T?` reconstructs the
complete wrapper lifetime; and `T? .= T` or `T? .= [{...}]` reconstructs its
payload within the continuing wrapper. See
[Zax optional values](optional-values.md#construction-wrapper-replacement-and-boxed-assignment).

Complete and contained reconstruction use the same protected form at different
designated lifetime layers:

```zax
value .= [{ constructorInputs }]
optional .= value
variant.text .= value
variant .= [{ .text = value }]
```

`.=` is right-associative at assignment precedence and cannot be overloaded.
An ordinary live varying place designates complete resident reconstruction. A
wrapper owner may instead recognize an optional payload, named variant
alternative, or complete variant selection packet. An empty result slot or an
empty explicitly controlled constructor member designates first construction;
the construction owner defines
[how the compiler decides first construction](construction-and-destruction.md#how-the-compiler-decides-first-construction).
Union whole-value operations retain their protected all-bit-copy behavior.

Protection is required because an overloaded body retains ordinary receiver
qualifications. It cannot shed immutability, end its own resident lifetime, or
gain transitional construction authority. `+++ replacement` is the explicit
hook inside the compiler-owned `.=` lifecycle skeleton.

## Allocation initializers

`@` and `@!` are exact reserved declaration-bound allocation tokens:

| Form | Request failure | Result |
| --- | --- | --- |
| `@` | Panic | An owning pointer holding the new allocation |
| `@!` | Produce a vacant pointer | An owning pointer holding the new allocation on success |

They are not ordinary open unary operators. They require either a declaration
initializer or an existing typed destination, and that destination must be a
pointer that owns its allocation: a raw `move` or `last` pointer, `unique`,
`unique shareable`, or `strong`:

```zax
owner : MyValue * unique = @
ownerInArena : MyValue * unique = @{ myArena }

rawOwner : MyValue * last = @
reset rawOwner
rawOwner = @{ anotherArena }

ordinary : MyValue *
ordinary = @ // error: a borrowing raw pointer can't hold an allocation

missing = @ // error: no typed destination
```

An attached `@{...}` enclosure supplies allocation policy. A following
construction packet remains a separate source component:

```zax
owner : MyValue * strong =
  @{ myArena } [{ endpoint }]
```

A trailing ordinary expression instead supplies an existing allocation whose
resident instance is preserved:

```zax
prepared : MyValue * unique shareable =
  @ originalValue as last
```

The operation allocates only metadata required by the destination role. A
construction packet and trailing source are distinct forms.

Complete behavior is defined by
[Zax pointers, allocation, and arenas](pointers-and-arenas.md#allocate-through-a-declaration).

## Call, index, splice, and mixfix

Call and index are recognized postfix delimited forms:

```zax
myCallable(myArguments)
myContainer[myIndex]
```

They are not generic post-unary delimiter operators.

Each index bracket contains one index. Multidimensional access chains brackets:

```zax
myMatrix[row][column]
```

A bracket containing a range forms splice source:

```zax
myContainer[start..<end]
myContainer[start..end]
```

`..` is inclusive and `..<` is half-open. They are recognized in splice and
other specifically assigned range contexts rather than receiving a general
binary-expression precedence. `start..<` is malformed.

A custom splice declaration uses `operator splice 1`. A mixfix component uses
`call N` for an N-input call or `index 1`/`splice 1` for one bracket component.
Several adjacent brackets appear as several index/splice components.
Complete mixfix matching belongs to [Zax mixfix operators](mixfix-operators.md).
Endpoint normalization, empty ranges, intrinsic bounds, custom results, and
slice behavior belong to [Zax arrays and slices](arrays-and-slices.md#slicing).

## Literal merge and join

Adjacent segments resolving to one literal declaration implicitly merge.
`<|>` is the optional protected, non-overloadable explicit form:

```zax
myImplicit := x"first '" x' second"'
myPayload := x"first '" <|> x' second"'
```

Both combine payload before expression parsing and therefore bind before every
value operator. Every segment must independently resolve to the same literal
declaration. Implicit merge requires ordinary `\` across a physical line;
trailing `<|>` establishes symbolic continuation. Complete source, grouping,
alias, continuation, and empty-operand rules are defined by
[literal source and operators](literal-source-and-operators.md#merge-literal-source).

`<+>` is an open overloadable binary operator. Join chains associate left:

```zax
myText := utf8'first' <+> c'\n' <+> utf8'second'
```

It associates left and uses ordinary left-receiver discovery and callable
selection. Literal use requires the selected implementation to execute during
compilation. String/character result identities and directional admission are
defined by [strings and characters](strings-and-characters.md#compile-time-joining).

`<|>` always forms source before `<+>`. The final placement of `<+>` among
unrelated value-operator levels remains future catalog work; group an expression
that mixes them rather than relying on an unstated precedence.

When both immediate literal operands resolve to one declaration, `<+>` requires
`intent<same-prefix-literal-join>`.

Intrinsic arrays define ordinary runtime `<+>` and its assignment-level
compound `<+>=`:

```zax
combined := left <+> right
left <+>= right
```

Array-specific result and mutation behavior belongs to
[Zax arrays and slices](arrays-and-slices.md#joining-arrays).

## Deferred and unavailable forms

- Legacy `@@` parallel-allocation meaning is superseded. Arena capabilities
  express concurrency requirements.
- Legacy result split/combine `<-` and `->` are superseded by the protected
  `>-`, `-<`, and `-<>-` structural mapping family. `->` now reaches
  [control information](#control-information--).
- Runtime `<+>` behavior outside current intrinsic arrays remains future
  string/operator work.
- Exact multiword, reversal, and masked extraction/deposit words remain numeric
  work.
- Layout, lifetime, allocator, and complete reflection phrases remain their
  concept owners' work.
- `<=>` remains recognized for custom types; protected integer behavior awaits
  an ordering result type.
- Ordinary floating bitwise operations remain unavailable; use the
  representation/coercion surface defined by the floating owner.
- `~&`, `~|`, `~^`, `|~`, and logical punctuation such as `!&&` are not
  aliases for the exact phrase forms.
- `()` and `[]` are call/index forms.
- Quote marks are literal delimiters; a standalone single-quoted
  whitespace-separated form is a phrase fence.

## Costs and diagnostics

Tooling needs to expose:

- selected declaration and discovery domain;
- protected, generated, declared, phrase, circumfix, or mixfix origin;
- eager versus short-circuit behavior;
- operand evaluation and immediate binding;
- copies, moves, references, temporaries, and mutation;
- wrapper-versus-contained lifecycle selection for `=`, `.=` and postfix
  access followed by `=`;
- selected type-specific policy/result owner;
- fallback negation;
- branch-specific selection;
- zero/multiple result misuse; and
- unavailable protected signatures.

Diagnostics distinguish:

- unrecognized form, or a declaration that claims a protected form;
- unsupported fixity;
- incomplete source;
- tree or implementation ambiguity;
- unavailable best candidate;
- protected-signature conflict;
- grouping-required comparison;
- confusable source;
- complete `.=` without a writable varying destination, replacement permission,
  or viable replacement/fallback constructor;
- wrapper-owned `.=` with an invalid optional/variant target shape;
- a variant wrapper `.=` value with no named alternative;
- a `.=` whose target may be either empty or live;
- a `.=` routing group outside statement position;
- invalid shift count; and
- type-specific failure routed to the applicable concept owner.

## Source stability

- Adding an overload may select another body or create ambiguity.
- Adding a direct complement suppresses prior fallback.
- Adding a direct mixfix may replace decomposition.
- Adding/removing/lengthening/reserving a phrase may change validity.
- Adding a protected signature may make unavailable source valid.
- Changing precedence or tokenization may reinterpret source.

Source, declaration, import, or module order never silently resolves these
effects.

## Boundaries and maturity

This catalog is current conceptual design, not formal grammar, a type-specific
numeric reference, a conformance contract, or an implementation mapping.

Complete integer behavior is in the
[integer operator catalog](integer-operator-catalog.md). Fixed and floating
semantics are current in [fixed-point scalars](fixed-point-scalars.md) and
[floating-point scalars](floating-point-scalars.md); exact wording for several
advanced operations remains future catalog work. Literal source and declarations
are current in [literal source and operators](literal-source-and-operators.md).
Runtime joining outside arrays, unbounded numeric, enum, pointer, non-array
indexing, allocation, reflection, panic-recovery, and build-option syntax remain
focused future work.
