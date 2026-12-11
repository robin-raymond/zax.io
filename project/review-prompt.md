# Review prompts for promoted teaching

| Field | Value |
| --- | --- |
| Status | Current project guidance |
| Audience | Agents validating promoted `language/` teaching, and the language maintainer choosing review models |
| Applies To | The two independent reviews that validation requires after a promotion or a teaching rewrite |
| Owns | The pre-check for phrasing in which non-people act, reusable review instructions, the current model choice for each review, and the test case for checking a replacement model |
| Does Not Own | The writing rules themselves ([documentation architecture](documentation.md#write-the-way-you-would-explain-it-to-a-colleague)); when validation is required ([validation](documentation.md#validation)) |

## Why two reviews

A writer who has just worked through a design reads their own text with the
discussion still in mind, so their own check passes sentences a cold reader
would stumble on. Two independent reviews catch different problems:

- **Comprehension review.** A reader who has not seen the discussion reports
  what it cannot follow: leaked history, examples without a purpose, and
  sentences whose meaning it had to infer.
- **Sentence-level rule review.** A reviewer applies the colleague-voice and
  example rules to every changed sentence, example comment, and table cell.
  It finds code written as an actor, pronouns with several referents, vague
  verbs, terms used before they are defined, contradictions between
  sentences, and examples that do not show their errors.

Run both on a different model from the one that wrote the text, when
possible; a reviewer on the writer's model tends to share its blind spots.
The promoting agent reads every finding, decides whether it is right, and
fixes, logs, or rejects it with a reason. A reviewer's suggested rewrite is a
hint, not text to paste: reviewers sometimes invent behavior while
rewording.

## Pre-check: who is doing the action

Run this before either review, on the lines the promotion added or changed.

**Why.** The most common slip in promoted teaching is a sentence whose
grammatical subject is not the one acting: "an owner that will cross threads
says so", "`->` asks about the pointer", "the declaration decides the lock",
"only the code that reaches into a gated member pays for the path". A writer
who has just designed the feature reads these as shorthand for what the
programmer or the compiler does, so they pass the writer's own reading. Both
reviews also tend to pass them, because a model understands the intended
meaning at once and reads past the idiom. A human reader does not: they stop to
ask whether a value really says something, or whether something happens at run
time. The [writing rules](documentation.md#write-the-way-you-would-explain-it-to-a-colleague)
already describe this as "code that acts". This pre-check exists because
reading alone has repeatedly missed it.

**How.** Search the added and changed lines for verbs that describe a person
speaking, deciding, knowing, wanting, owning money, or moving around, for
example:

```text
git diff --cached -U0 -- language | rg '^\+' | rg -i '\b(says?|said|asks?|tells?|decides?|knows?|wants?|cares?|agrees?|refuses?|promises|pays?|brings?|sits?|treats?|honestly)\b'
```

Adjust the diff range to the change being reviewed. For each hit, find the
grammatical subject of the verb and ask who actually performs the action:

- **A person, the compiler, or the program is the subject:** usually fine.
  "The programmer vouches", "the compiler checks", and "the caller takes the
  lock" name a real actor.
- **Anything else is the subject:** rewrite the sentence so the real actor is
  the subject, or use a verb that describes what the thing is or does
  mechanically. Values, declarations, operators, members, claims, types, and
  parentheses do not say, ask, decide, pay, bring, or sit. For example,
  "`->` asks about the pointer" becomes "a `->` call reports on the pointer",
  and "the declaration decides the lock" becomes "the access written on the
  declaration determines the lock".

**What the list is not.** The words are not banned. "The compiler cannot see
the call" and "a caller may pass" are correct. The list only points at
sentences worth reading twice, so judge each hit by its subject, not by the
word. The search is also not complete: a slip can use a verb the list does not
contain. That is why the reviews below still ask for the same check sentence by
sentence. Fix what the pre-check finds before starting the reviews, so that
they can spend their attention on harder problems.

## Comprehension review instructions

Fill in the bracketed parts. Do not add phrases you expect the reviewer to
find; that turns the review into a search for those phrases.

```text
You are an independent cold reader of programming-language documentation for
the Zax language in [repository path]. Work read-only: do not edit, create, or
delete any files. Do not read anything under project/work, project/archive, or
project/raw.

Read fully: [files and sections]. You may consult other language/*.md files
only to look up a term you cannot follow, and say when you had to.

Read as a competent programmer who has never seen the design discussion. Apply
the guidance in project/documentation.md, sections "Write the way you would
explain it to a colleague" and "Example obligations".

Report, by file and section, quoting exact text:
1. anything you could not follow or had to reconstruct;
2. sentences whose meaning you inferred rather than read, with what you think
   they mean;
3. terms used before they are defined;
4. examples without an evident purpose, that rely on later concepts, or that
   disagree with the prose or with each other;
5. design history or discussion wording that leaked into the teaching;
6. contradictions between the sections you read;
7. sentences whose grammatical subject is not the one acting: a value,
   declaration, operator, member, claim, or type that "says", "asks",
   "decides", "pays", "brings", or similar. Report these even when you
   understood the intended meaning at once. A human reader stops at them to
   ask whether something really happens, and you are likely to read straight
   past them, so check the subject of each such verb deliberately.
When you suggest a rewrite, follow the same rules, and do not use em dashes.
```

## Sentence-level rule review instructions

```text
You are reviewing programming-language documentation for readability by human
programmers. Work read-only: do not edit, create, or delete any files.

Repository: [repository path] (documentation for the Zax language).

Step 1. Read the documentation rules you will apply, in
project/documentation.md, these sections in full:
- "Human-developer-facing depth" including "Example obligations"
- "Write the way you would explain it to a colleague" (including its table and
  "Why these slips keep happening")
- "Positive-first promoted teaching"
- "Teachability controls presentation order" and "Direct-entry and
  cross-owner teaching"

Step 2. Read these sections in full: [files and sections]. You may read other
files under language/ when you need a term to understand them; when you do,
say which and why, because needing to leave the section is itself a finding.
Do not read anything under project/work, project/archive, or project/raw.

Step 3. Review every sentence of those sections (prose, example comments, and
tables) as a competent programmer who has never seen the design discussion,
applying the rules from Step 1. Do not sample; go sentence by sentence.
Distinguish clear errors (a sentence that is wrong, contradicts another, or
cannot be understood without guessing) from judgment calls about style.

As part of Step 3, name the grammatical subject of every verb that describes a
person acting: saying, asking, deciding, knowing, wanting, paying, bringing,
sitting, treating, and the like. When that subject is not a person, the
compiler, or the program, report it with the real actor, even if the meaning is
obvious to you. Such sentences are easy for a model to read past and stop
human readers, which is why this check is separate from your general reading.

When you suggest rewrites, follow the same rules yourself, and do not use em
dashes; they read as machine-written. Use commas, colons, parentheses, or
separate sentences instead.

Report back, organized by section: for each finding, the exact quoted text,
the problem, the rule it breaks, a severity (high: blocks understanding or
misleads; medium: makes the reader work; low: polish), and a suggested
rewrite. Then list the five most important problems overall.
```

## Current choices

Models change, so these are current choices, not rules. Revisit them when a
listed model is unavailable or a new one may do better, and record the
evidence for any change.

| Review | Current model | Chosen | Evidence |
| --- | --- | --- | --- |
| Comprehension | Any capable model other than the writer's | 2026-12-01 | No comparison run yet |
| Sentence-level rules | Gemini 4 Neon, high effort | 2026-12-01 | Without hints, it found most of the maintainer's own findings in the test case below, plus an invalid example that two earlier reviews missed |

## Test case for a replacement model

To compare a candidate model, run the sentence-level instructions on the test
text and count how many known findings it reports and how much noise it adds.

**Test text:** in `language/composition.md`, the sections "Visibility of
published names", the "Mental model" paragraph about combined words, and
"Abstract roles and explicit fulfillment" through "Partials keep their own
scope", as they stood before the revision made on 2026-12-01 during work item
`043`. Recover that text from Git history: it is the version committed with
work item `043`'s promotion, before its sentence-level revision.

**Known findings:**

- "A published name otherwise has the visibility of the inner member it
  names." is hard to follow.
- "hides the physical path through it" uses an unclear "it".
- "they say so where they are declared" uses a vague stock phrase.
- "a contract lets its own code call its roles" has several possible
  referents for "its".
- The hook-point example declares `=` with `rhs : MyCatalog readonly loan &`,
  which construction and destruction makes an error.
- "Only a member of a type can take on roles" is false: contract members and
  partials can too.
- "The one declaration-side word a role may carry is `fulfill`" ignores
  `abstract`, `optional`, and `relaxed`.
- "only its path, if any, follows it" ignores path lists and routed `via`
  fulfillments.
- "the nested role" changes meaning between two consecutive sentences.
- "`abstract optional` supplies no ... runtime presence query" contradicts
  contracts' `if ... is fulfilled`.
