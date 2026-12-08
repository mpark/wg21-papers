---
title: "Pattern Matching with `match` and `case`"
document: D2688R7
date: today
audience: Evolution
author:
  - name: Michael Park
    email: <mcypark@gmail.com>
toc: true
toc-depth: 4
highlighting:
  keywords:
    cpp: ["match", "let", "inspect", "do_return", "post", "pre"]
---

# Revision History {- .collapsed}

## R6 → R7 {- .unlisted #r6-to-r7}
  - Declaration-pattern viability now uses restricted initialization.
    Non-reference declarations admit same-type, base-class,
    and restricted pointer relationships; reference declarations require a
    reference-compatible subject.
  - Arithmetic and enumeration value patterns use the operand compatibility
    rules of built-in three-way comparison and compare with built-in equality.
    For example, `true` does not match an `int` or `double`, and an enumeration
    cannot be matched by an integer label. Enumeration patterns do not invoke a
    user-defined `operator==`.
  - Predicate patterns use a parenthesized callee, suppressing
    argument-dependent lookup.
  - Declaration-versus-expression disambiguation follows the outer declarator
    form, preserving `T(x)` and `auto((x))` as expression patterns.
  - Contextual parsing of `match constexpr` now preserves existing
    `constexpr` declarations when `match` names a type.
  - Redundant cases are now well-formed, with a recommended warning.
    Non-viable patterns remain ill-formed. A dependent pattern is rejected
    when no substitution can make it viable.
  - Usefulness now directs case instantiation using cumulative coverage,
    rather than only individual irrefutable cases.
  - Define the dependence model briefly described in R6. All placeholder
    declaration patterns introduce a template region, including direct
    declarations and structured bindings. Earlier cases affect which
    specializations are instantiated, but not whether the case is generic.
  - Fixed declaration pattern packs may now be named, as in `[Types... values]`.
  - Pattern conditions protect the successful controlled statement from
    control-flow entry that would bypass matching and initialization.
  - The grammar restores optional guards for single-pattern tests, as in
    `match(value, case [int x, int y] if (x == y))`. This form was omitted
    from R6's grammar but remained supported by the prototype.
  - The restriction on non-trivial moves does not apply to guarded match test
    expressions. It still applies to guarded match-selection cases. Pattern
    conditions continue to allow non-trivial moves.
  - Clarify that guards are evaluated before matching operations needed only
    by later cases. Equivalent operations can be shared across guard
    evaluation, even when omitting repeated evaluations changes observable
    side effects.
  - Variant's `alternative_traits` discriminator now converts to `size_t`,
    making it usable as a `switch` condition while keeping `.index<I>`.
  - `alternative_info` preserves the supplied reflection. Value labels are
    canonicalized when the protocol is used.
  - Consolidate on *pattern viability* rather than alternating between
    viability and applicability. Viability is distinct from runtime matching,
    usefulness, and the validity of selected initialization.
  - Reorganize the matching rules under their corresponding pattern forms,
    and group viability, exhaustiveness, usefulness, case instantiation, and
    evaluation under Match Semantics.
  - Clarify phrasing and examples throughout, including protocol descriptions,
    required and residual domains, match test expression lifetimes, and
    implementation notes.

## R5 → R6 {- .unlisted #r5-to-r6}
  - Prior to the Hagenberg meeting in January 2025, further implementation
    work was completed.
    - Runtime code generation was fully implemented by Bruno Cardoso Lopes.
    - `match` expressions were implemented in dependent contexts.
    - Parsing was added for `$type-constraint$: $pattern$`.
    - An open type-indexed protocol was added for the
      `$type-id$: $pattern$` alternative pattern.
  - At the Hagenberg meeting in February 2025, the following poll was taken in EWG:

    > Poll: [@P2688R5] - Pattern Matching: `match` Expression: forward to CWG
    > for inclusion in C++26.
    >
    >  SF    F   N   A   SA
    > ----  --- --- --- ----
    >  20   11   6   13  5
    >
    > Result: Not consensus

  - The proposal now targets C++29.
  - Updated the examples in [Appendix A](#comparison-tables) with [@P2392R3]
    syntax.
  - Match cases require `case`.
  - A multi-case match selection is now written with a prefix introducer,
    `match (E1, E2) { /* cases */ }`. One subject is matched directly. Multiple
    subjects form an unnamed product whose elements preserve the value
    categories of the corresponding expressions. In expression-only contexts
    the match selection is an expression. In a statement-or-expression context
    it is a match selection statement, each handler is a normal statement,
    and the match selection does not require a trailing semicolon.
  - Declaration patterns replace `let` patterns. Their restricted declarator
    supports pointer, reference, member-pointer, function-pointer,
    and array-reference forms, with a separate structured-binding form.
    Viability uses exact-match conversions plus direct derived-to-base
    reference binding. An omitted identifier checks the corresponding
    initialization without performing it. R5's combined `P let name` form is
    removed. Whole-value naming is deferred.
  - Add recursively composable or-patterns, written `P1 or P2`. Subpatterns
    may introduce the same names with independently deduced types; the selected
    subpattern determines the types used to instantiate the guard and handler.
  - A constant expression pattern first uses equality. When equality is not
    available, a callable constant can instead act as a predicate pattern.
  - Braces explicitly request alternative projection: `{ P }`, `{ T: P }`,
    `{ C: P }`, `{ .name: P }`, `{ .name }`, and `{}`. An alternative type can
    also provide parameterized names, such as variant's `{ .index<I>: P }` and
    `{ .index<I> }`. Here `C` is a type-constraint applied to the declared
    alternative type.
  - A declaration pattern, including one with an omitted name, applied
    directly to a polymorphic class object can perform a
    `dynamic_cast`-equivalent runtime cast. Pointer declarations remain static; a
    pointer is first dereferenced through its nullable `{ P }` projection
    before its object can be matched polymorphically.
  - The R5 optional pattern is removed. Parenthesized patterns are generalized
    to group every pattern form. The unbraced `T: P` selector is replaced by the
    explicit braced form `{ T: P }`.
  - A single-pattern test is written `match(E1, E2, case P)`. The
    `case` keyword separates the subject list from the pattern, while the
    parentheses delimit both from the surrounding expression. No new
    operator-precedence level is needed. The test is ill-formed when its
    pattern is not viable; `requires` remains the way to ask about viability.
    R5's trailing guard is omitted from this form.
  - Match selection statements accept normal statements as handlers. Match
    selection expressions continue to support result-producing handlers and
    add null, `static_assert`, and jump handlers. A declaration preamble can
    introduce aliases, using declarations, and assertions shared by every case.
  - An expression handler can be marked `not return`. Such a handler is
    evaluated as a discarded-value expression and does not participate in
    result-type deduction.
  - Pattern conditions use `case P = subject` in `if`, `while`, and
    traditional `for` statements, and can be chained with other conditions
    using `&&`.
  - Decomposition patterns and structured-binding declaration patterns support
    fixed and arity-inferred packs, including case-local pack names available
    to the guard and handler.
  - The proposed `alternative_traits` protocol supports closed indexed
    alternative types, named selectors, non-projectable states, and open
    type-indexed alternative types.
  - Non-exhaustiveness and redundant cases are language errors. Coverage
    distinguishes required states from residual states.
  - The Clang prototype now supports dependent case instantiation, runtime and
    constant evaluation, subject lifetime extension, projection reuse,
    structured-binding packs, CFG integration, and pattern-matrix analysis.

The most visible source changes are summarized below. These are representative
spellings rather than mechanical source transformations.

| Facility | R5 | R6 |
|---|---|---|
| Match selection | `value match { P => E; }` | `match (value) { case P => E; }` |
| Single-pattern test | `value match P` | `match(value, case P)` |
| Name introduction | `let value` | `auto&& value` or another declaration |
| Nullable projection | `? P` | `{ P }` |
| Empty nullable state | `_` after an irrefutable `? P` case | `{}` |
| Typed alternative | `T: P` | `{ T: P }` |
| Multiple subjects | an explicit tuple | `match (x, y)` with `[P, Q]` |

## R4 → R5 {- .unlisted}
  - Further progress on [Wording Status].
  - Update the description of [Alternative Pattern] from `std::cast` to ADL-`try_cast`.

## R3 → R4 {- .unlisted}
  - Submitted companion papers for LEWG
    - [@P3521R0]: Pattern Matching: Customization Point for Open Sum Types
    - [@P3527R0]: Pattern Matching: *variant-like* and `std::expected`
  - Further progress on [Wording Status].
  - At the Wrocław meeting in November 2024, the following poll was taken in EWG:

    > Poll: [@P2688R3] - Pattern Matching: `match` Expression, we encourage more work
    > on the language-only paper towards C++26 in the next meeting (note: voting
    > against this poll does not exclude getting pattern matching in C++29)
    >
    >  SF    F   N   A   SA
    > ----  --- --- --- ----
    >  17   16   6   1   9

## R2 → R3 {- .unlisted}
  - Required parentheses for the match guard syntax.
    - Example: `$expr$ match $pattern$ if @[(]{.add}@ $condition$ @[)]{.add}@`
    - Added support for *init-stmt* and condition variables in match guards.
    - See [Guard Syntax] for the current design.
  - Removed support for matching multiple values.
    - This paper now relies on `std::tuple` facilities, with room for the feature
      to be added separately in the future.
    - See [@P2688R3] for details of that revision.
  - Added discussion now reflected in [The `=>` Separator].
  - Added discussion now reflected in [Subject and Lifetime].
  - At the EWG Telecon in October 2024,  the following poll was taken:

    > Poll: [@P2688R2] - Pattern Matching: EWG likes direction of the paper.
    >
    >  SF   F   N   A   SA
    > ---- --- --- --- ----
    >  13   3   1   0   1

## R1 → R2 {- .unlisted}
  - Gained further [Implementation Experience]
  - Started on [Wording Status]
  - Defined the operator precedence used by the R5 postfix syntax.
  - Decided against proposing reflection-based tuple-like and variant-like
    protocols in that revision.
  - At the Tokyo meeting in March 2024, the following poll was taken in EWG:

    > Poll: [@P2688R1] - Pattern Matching: EWG encourages more work on pattern matching, knowing our time is limited.
    >
    >  SF   F   N   A   SA
    > ---- --- --- --- ----
    >  34   9   0   0   0

## R0 → R1 {- .unlisted}
  - At the Kona meeting in November 2022, [@P2688R0] and [@P2392R2]
    were discussed together, and the following poll was taken in EWG:

    > Poll: "EWG prefers composition over chaining in pattern matching syntax."
    >
    >  SF    F   N   A   SA
    > ----  --- --- --- ----
    >  13    9   2   1   0

# Draft Notes {- .collapsed}

These are working notes for R7 and are not part of the proposal.

- Audit the R6-to-R7 revision history once the R7 design is settled.
- Remove the temporary review marker before publishing R7.
- Continue to omit match init-statements and block-scope pattern declarations
  from R7. They are implemented as prototype extensions but are not currently
  part of this proposal.
- Expand [Integration Experience] with the Clang/LLVM migration experience
  and representative real examples from Clang/LLVM and Chromium.
- Add representative `alternative_traits` opt-ins from Folly, LLVM, and
  Thrift to [Integration Experience], showing how existing types can participate
  in pattern matching.
- Clarify which library components are proposed and how they relate to the
  language facility, including [Standard Specializations].
- Clarify whether `match constexpr` requires declaration initialization to be
  constant-evaluated when no pattern test or guard uses the declared object.
  The prototype currently requires a constexpr copy constructor for a by-value
  declaration pattern even when there is no guard.
- Address the concerns raised by P3619R1 in [Design Decisions and Alternatives
  Considered].
- Complete the `alternative_traits` contract: lookup, header availability, a
  feature-test macro, malformed-specialization diagnostics, practical limits
  on the extent of `alternatives`, defaults for omitted members, discriminator
  mapping, and exception and cv/ref requirements.
- Re-audit prototype support for PCH and module serialization, complete CFG
  effects and cleanup, the experimental bytecode interpreter, AST import,
  indexing, clangd, refactoring, libclang, expression mangling, source-versus-
  semantic AST views, hostile protocol specializations, and large closed
  products. Unsupported paths should diagnose or preserve a valid opaque AST
  rather than erase syntax or crash.

# Introduction

This paper proposes pattern matching for C++29, further refining the design
presented in [@P2688R6].

[@P2688R5] was considered for C++26 at the February 2025 Hagenberg meeting but
did not reach consensus for forwarding to CWG. [@P2688R6] made substantial
changes to the design. It kept first-match semantics and recursive composition
of patterns, while replacing `let` with existing declaration syntax, adopting
prefix `match` for statement and expression forms, making alternative matching
explicit with braces, and requiring exhaustiveness and redundancy diagnostics.

# The Proposal in Examples

Let's start with examples with light commentary. It will be a good test for
how intuitive the proposal is, without having to read the full specification.
This is intentionally lighter than what would be a tutorial.

## Using Pattern Matching

[The Rust Programming Language]: https://doc.rust-lang.org/book/ch06-02-match.html

The following coin example is adapted from [The Rust Programming Language] book,
Chapter 6.2:

```cpp
enum class Coin { Penny, Nickel, Dime, Quarter };

int value_in_cents(Coin coin) {
  return match (coin) {
    case Coin::Penny => 1;
    //   ^^^^^^^^^^^  value pattern
    case Coin::Nickel => 5;
    case Coin::Dime => 10;
    case Coin::Quarter => 25;
  };
}
```

This is a `match` expression, so the expression in the selected handler provides
its value. A *value pattern* such as `Coin::Penny` matches if the subject has
the same value. Exhaustiveness checking is required in general. For an `enum`,
every enumerator value is required to be covered. Therefore, omitting
the `Coin::Quarter` case is ill-formed:

> ```text
> error: match expression is not exhaustive; example of a missing case: Quarter
> ```

Next, let's consider a dice roll example from the same chapter:

```cpp
int dice_roll();

void take_turn() {
  match (dice_roll()) {
    case 3 => add_fancy_hat();
    case 7 => remove_fancy_hat();
    case int roll => move_player(roll);
    //   ^^^^^^^^  declaration pattern
  }
}
```

This is a `match` statement, so the statement in the selected handler is
executed. `dice_roll()` is evaluated exactly once. A *declaration pattern*
(`int roll`) matches every other result and initializes `roll` from it.

If every result other than `3` or `7` should simply be re-rolled, its value can
be ignored with a *wildcard pattern* (`_`):

```cpp
match (dice_roll()) {
  case 3 => add_fancy_hat();
  case 7 => remove_fancy_hat();
  case _ => reroll();
  //   ^  wildcard pattern
}
```

Patterns can also be combined with `or`. An *or-pattern* tries its alternatives
against the same subject from left to right and matches when one succeeds:

```cpp
match (dice_roll()) {
  case 1 or 2 => lose_turn();
  //   ^^^^^^  or-pattern
  case 3 => add_fancy_hat();
  case 7 => remove_fancy_hat();
  case int roll => move_player(roll);
}
```

Suppose now that we roll two dice and return them as a `std::pair`:

```cpp
std::pair<int, int> roll_two_dice();

match (roll_two_dice()) {
  case [1, 1] => snake_eyes();
  //   ^^^^^^  decomposition pattern
  case [6, 6] => boxcars();
  case [int r1, int r2] if (r1 == r2) => {
    play_doubles(r1);
  }
  case [int r1, int r2] => {
    move_player(r1 + r2);
  }
}
```

`[P1, P2]` is a *decomposition pattern*. It recursively matches the two
elements. After a pattern matches, if there is an `if` guard present,
the handler is taken if the guard evaluates to `true`. Otherwise,
the next match case is considered.

Alternatively, a `match` can match two separately produced values directly:

```cpp
match (dice_roll(), dice_roll()) {
  case [1, 1] => snake_eyes();
  case [6, 6] => boxcars();
  case [int r1, int r2] if (r1 == r2) => {
    play_doubles(r1);
  }
  case [int r1, int r2] => {
    move_player(r1 + r2);
  }
}
```

Multiple subjects form an unnamed type and are matched together.

Let's shift gears and look at alternative types. Suppose our die may roll off
the table, and its result therefore is a `std::optional`:

```cpp
std::optional<int> try_dice_roll();

match (try_dice_roll()) {
  case { int roll } => move_player(roll);
  //   ^^^^^^^^^^^^  alternative pattern
  case {} => roll_again();
}
```

`{ P }` projects the `int` inside the `optional`, if present, and recursively
applies `P` to it. In this example, `P` is the declaration pattern `int roll`.
`{}` matches the `optional`'s empty state.

A `std::variant` can have several different alternatives:

```cpp
using SearchResult = std::variant<File, Directory>;

void open(const SearchResult& result) {
  match (result) {
    case { const File& file } => open_file(file);
    case { const Directory& directory } => open_directory(directory);
  }
}
```

Each declaration pattern matches an alternative whose payload has
the corresponding type and introduces a name for that payload in the handler.

A `std::expected` result can be matched similarly to a `variant`:

```cpp
std::expected<int, std::string> parse_port(std::string_view text);

match (parse_port(text)) {
  case { int port } => connect(port);
  case { const std::string& message } => report(message);
}
```

Note that the value and error types of `expected` can be the same.
`std::expected<std::string, std::string>` in particular comes up often in
practice. In that case, *named selector*s can be used to distinguish the
alternatives:

```cpp
std::expected<std::string, std::string> read_file(std::string_view path);

auto result = read_file(path);

match (result) {
  case { .value: const auto& contents } => process(contents);
  //     ^^^^^^  named selector
  case { .error: const auto& message } => report(message);
}
```

A declaration pattern can use `dynamic_cast` semantics when applied to a
polymorphic class subject.

```cpp
struct Shape { virtual ~Shape() = default; };

struct Circle : Shape { double radius() const; };

struct Rectangle : Shape {
  double width() const;
  double height() const;
};

double compute_area(const Shape& shape) {
  return match (shape) {
    case const Circle& c => std::numbers::pi * c.radius() * c.radius();
    case const Rectangle& r => r.width() * r.height();
    case _ => throw std::invalid_argument("unknown shape");
  };
}
```

The wildcard covers other classes that may derive from `Shape`.

Patterns can also be used in boolean tests and control-flow conditions:

```cpp
SearchResult result = search(path);

// boolean-yielding match test expression
bool is_file = match(result, case { const File& });

// pattern condition
if (case { const Directory& directory } = result) {
  open_directory(directory);
}
```

`const File&` is a declaration pattern with an omitted name. It tests whether
the corresponding declaration could be initialized, but does not perform that
initialization.

A match test expression produces `bool` according to whether its pattern and
optional guard succeed.
A *pattern condition* additionally makes names introduced by its pattern
available in subsequent conditions and the successful branch.

## Customizing an Alternative Type

The standard-library types above opt into `std::alternative_traits`. Your custom
library alternative type can opt into the same protocol. Suppose
`my::Result<T, E>` has an expected-like interface with `has_value()`, `value()`,
and `error()`.

The smallest useful specialization advertises its two projected types,
identifies the active state via `index()`, and provides the projections
for each state via `get<>()`:

```cpp
template <class T, class E>
struct std::alternative_traits<my::Result<T, E>> {
  static constexpr std::alternative_info alternatives[] = {^^T, ^^E};
  static constexpr bool has_residual_states = false;

  static constexpr std::size_t index(const my::Result<T, E>& result) noexcept {
    return result.has_value() ? 0 : 1;
  }

  template <std::size_t I, class Self>
  static constexpr decltype(auto) get(Self&& self) noexcept {
    if constexpr (I == 0) return std::forward<Self>(self).value();
    else if constexpr (I == 1) return std::forward<Self>(self).error();
    else static_assert(false);
  }
};
```

Each element of `alternatives` describes one state. Here, `^^T` and `^^E`
construct `alternative_info` values that advertise projectable states with
declared types `T` and `E`.

This is enough to support the alternative pattern `{ P }` and exhaustiveness
checking. The protocol operations on the right are illustrative rather than a
specified lowering:

::: cmptable

### User Code {width=.4}

```cpp
my::Result<int, std::string> number =
  read_number();

match (number) {
  case { int v } => {
    use(v);
  }
  case { const std::string& e } => {
    report(e);
  }
}
```

### Illustrative Lowering {width=.6}

```cpp
my::Result<int, std::string> number = read_number();

using AltTraits = std::alternative_traits<decltype(number)>;
switch (AltTraits::index(number)) {
  case 0: {
    int v = AltTraits::get<0>(number);
    use(v);
    break;
  }
  case 1: {
    const std::string& e = AltTraits::get<1>(number);
    report(e);
    break;
  }
}
```

:::

The number of alternatives is the size of the `AltTraits::alternatives` array.
`has_residual_states` records whether runtime states may exist outside
that array. Its role in usefulness checking is discussed in
[Required and Residual Domains].

The `name` in `{ .name: P }` is looked up in the return type of `index()`.
Keeping the same `alternatives` and `has_residual_states`, we can replace
`index()` and `get<>()` with enum-based versions:

```cpp
enum class state : bool { value, error };

static constexpr state index(const my::Result<T, E>& result) noexcept {
  return result.has_value() ? state::value : state::error;
}

template <state State, class Self>
static constexpr decltype(auto) get(Self&& self) {
  if constexpr (State == state::value) {
    return std::forward<Self>(self).value();
  } else if constexpr (State == state::error) {
    return std::forward<Self>(self).error();
  } else {
    static_assert(false);
  }
}
```

The user can then write named selectors, even when both alternatives have
the same type:

```cpp
my::Result<std::string, std::string> file = read_file(path);

match (file) {
  case { .value: const auto& contents } => process(contents);
  case { .error: const auto& message } => report(message);
}
```

The corresponding projections use `get<state::value>(file)` and
`get<state::error>(file)` instead of numeric indices.

The complete protocol also describes empty states, canonical value states,
residual states, templated names, and open alternative types. Those facilities
are specified in [`alternative_traits` Protocol].

# Motivation and Scope

C++ provides the operations underlying pattern matching through separate
language and library facilities: `switch` for integral and enumeration values,
`if` for arbitrary predicates, structured bindings for decomposing tuples,
`std::visit` for selecting alternatives of `std::variant`, and `dynamic_cast`
for class hierarchies. Code that needs more than one of these generally
spreads its tests, decompositions, declarations, and control flow across
several statements.

This proposal brings those operations into one pattern language used by
selections, tests, and conditions. A pattern describes
what a value looks like and introduces names for the relevant pieces. A match
selection dispatches to the corresponding handler when that pattern
succeeds.

The design has two primary goals:

  - Use familiar C++ syntax such as `match (E) { /* cases */ }` and existing
    declaration forms, instead of dedicated syntax such as `let` and
    `? $pattern$`;
  - Increase safety by making non-exhaustive selections ill-formed and
    encouraging implementations to warn about redundant cases.

The paper also preserves the following directions from earlier EWG discussions:

  - Patterns compose recursively rather than forming a chain of separate
    matching operations. EWG expressed a preference for this direction at the
    Kona meeting in November 2022.
  - Pattern matching is available generally in the language. At the July 7, 2021
    EWG teleconference, EWG expressed support for matching outside a dedicated
    `inspect` construct (`match` in this paper).
  - Expressions have the same meaning as elsewhere in C++. Earlier EWG feedback
    emphasized that declarations should visibly introduce names and that an
    identifier should not silently declare or shadow a variable merely because
    it appears in a pattern.

[@P2688R5] used `let` to make name introduction explicit. This paper keeps that
distinction between declarations and expressions while using existing
declaration syntax to express type, ownership, references, and forwarding.
A bare identifier remains an expression that refers to an existing name.

The library portion introduces a new customization point,
`std::alternative_traits`, and standard specializations for nullable,
alternatives, type-erased, comparison-category, and calendar types.
[`alternative_traits` Protocol] presents the protocol and representative
specializations. The full set of definitions will be a separate paper targeted
for LEWG.

Extractors, range patterns, named-member decomposition, matching types
themselves as subjects, and pattern combinators such as `and` and `not` remain
future work.

# Design Overview

The proposal introduces several constructs where pattern matching takes place.

Let's start with `match` selection, both *statement* and *expression* forms:

::: cmptable

### Match Selection Statement

```cpp
match ($subjects$) {
  case $pattern$ => $statement$
  // ...
}
```

### Match Selection Expression

```cpp
auto result = match ($subjects$) {
  case $pattern$ => $expr-or-braced-init-list~opt~$ ;
  // ...
};
```

:::

Match cases have source-order priority. A match selection selects the first
case whose pattern and guard, if present, succeed. Each subject expression is
evaluated exactly once. Cases do not fall through. Every match selection must
be exhaustive. Redundant cases are allowed, but implementations are encouraged
to warn on them.

A *match-test-expression* is a boolean expression that produces `true` if its
pattern and optional guard succeed, and `false` otherwise.

```cpp
match($subjects$, case $pattern$ $guard~opt~$)
```

It is ill-formed if the pattern is not viable for the subject(s). It does not
introduce names outside of its own scope.

A *pattern-condition* is a *condition* and can appear anywhere *condition* can
appear, except within a `switch`:

::: cmptable

### `if`

```cpp
if (case $P$ = $E$) {
  // ...
}
```

### `while`

```cpp
while (case $P$ = $E$) {
  // ...
}
```

### `for`

```cpp
for ($init$; case $P$ = $E$; $incr$) {
  // ...
}
```

:::

A pattern condition has the same matching semantics as
`match($subject$, case $pattern$)`, but keeps the subject alive through the
enclosing control statement.

Pattern conditions participate in a left-to-right `&&` chain. Names introduced
by one condition are available to subsequent conditions and the successful
controlled statement:

```cpp
if (case { const Directory& directory } = search(path) &&
    should_open(directory)) {
  open_directory(directory);
}
```

The patterns proposed are:

| Pattern | Form | Purpose |
|:---------------:|:----------------------------:|-----------------------------------------|
| Wildcard | `_` | Match and ignore the current subject |
| Value or predicate | `E` | Compare with a constant value, or invoke a predicate |
| Declaration | `T x`<br>`C auto x`<br>`T`<br>`auto [x, y]`<br>`auto [...xs]` | Test restricted declaration matching semantics, optionally introducing names |
| Parenthesized | `(P)` | Group a pattern |
| Or | `P1 or P2` | Match either pattern |
| Decomposition | `[]`<br>`[P@~1~@, /* ... */, P@~n~@]`<br>`[P@~1~@, ..., P@~n~@]`<br>`[P@~1~@, auto&& ...xs, P@~n~@]`<br>`[P@~1~@, auto&& ..., P@~n~@]`<br>`[xs...]`<br>`[Ts...]` | Recursively match structural elements, optionally consuming or expanding a pack |
| Alternative | `{ P }`<br>`{}`<br>`{ T: P }`<br>`{ C: P }`<br>`{ .name: P }`<br>`{ .name }` | Select an alternative and optionally project it |

Patterns are constructed recursively via composition. Patterns such as a
decomposition pattern (e.g. `[P1, P2]`) have nested sub-patterns. For example,
`[0, int x]` is a decomposition pattern with the value pattern `0` and the
declaration pattern `int x` as its nested sub-patterns.

Every pattern matches against its current subject. A single top-level subject
expression supplies the initial current subject directly. Multiple subject
expressions form an unnamed product, matched by a decomposition pattern.

A decomposition pattern obtains the elements of its current subject through
the structured-binding protocol and passes each to the corresponding nested
sub-pattern. As an example, for a `std::pair` with elements
`a` and `b` matched by pattern `[0, int x]`, the current subject of `[0, int x]`
is the whole `std::pair`, while the current subject of sub-pattern `0` is `a`,
and for `int x` it is `b`.

An alternative pattern `{ P }` selects an alternative and passes its
projection as the current subject for `P`. For class types, this uses
`std::alternative_traits`, which describes their states and projections.
Parentheses and or-patterns do not change the current subject.

For example:

```cpp
std::optional<std::pair<int, int>> point = /* ... */;

match (point) {
  case { [0, int y] } => on_y_axis(y);
  case { [int x, int y] } if (x == y) => on_diagonal(x);
  case {} => no_point();
  case _ => elsewhere();
}
```

In the first case, the braces project the `pair` when the `optional` is engaged,
and `[0, int y]` matches against that `pair`. `{}` matches the empty state, and
`_` handles any remaining value.

A declaration pattern always applies directly to its current subject. It does
not implicitly project an alternative. Thus `case auto&& whole` binds
the `optional` itself, while `case { auto&& payload }` binds the `pair` when
it is engaged.

Name introduction follows existing declaration syntax. `case x` refers to an
existing entity, while `case auto x` introduces a new `x`. Named declarations
initialize only after the complete pattern matches. Their names are
available in the guard and handler. Declaration matching uses restricted
initialization rather than general implicit conversion.
Declaration patterns can also match polymorphic class subjects using
`dynamic_cast` semantics.

The language directly supplies the matching domains for `bool`, enumeration
types, and pointers, including nullable projection for pointers.

A placeholder declaration pattern introduces a generic case, even when its
current subject has a known type. An alternative pattern such as `{ auto x }`
can give `x` different types for different alternatives. Coverage from earlier
cases can determine which instantiations are needed, but does not change
whether the case is generic.

The following sections describe [Pattern Matching Constructs], [Patterns], and
[`alternative_traits` Protocol]. [Match Semantics] covers checking, case
instantiation, and evaluation.

# Pattern Matching Constructs

This section describes the constructs that contain patterns. The `$pattern$`
grammar is described in [Patterns].

The new constructs enter the existing grammar at these locations:

```diff
$selection-statement$:
    @`if constexpr`~opt~@ ( $init-statement~opt~$ $condition$ ) $statement$
    // ...
    @`switch`@ ( $init-statement~opt~$ $condition$ ) $statement$
+   $match-selection-statement$

$primary-expression$:
    $literal$
    // ...
    $splice-expression$
+   $match-selection-expression$
+   $match-test-expression$

$condition$:
    $expression$
    $condition-declaration$
+   $pattern-condition-chain$
```

The subject *expression-list* of a match selection or match test expression is
non-empty. Each *initializer-clause* must be an *assignment-expression* rather
than a *braced-init-list*. [Multiple Subjects] describes how the subjects are
matched.

`match` denotes an identifier token whose spelling is `match`. It is not
reserved as a keyword. The overlap with existing C++ syntax is resolved as
described in [Contextual Parsing of `match`].

## Match Selection Statements and Expressions

```cpp
$match-selection-statement$:
    match constexpr$~opt~$ ( $expression-list$ ) {
        $match-preamble-declaration-seq~opt~$
        $attribute-specifier-seq~opt~$ case $pattern$ $guard~opt~$ => $statement$
        // ...
    }

$match-selection-expression$:
    match constexpr$~opt~$ ( $expression-list$ ) $trailing-return-type~opt~$ {
        $match-preamble-declaration-seq~opt~$
        $attribute-specifier-seq~opt~$ case $pattern$ $guard~opt~$ => $match-selection-expr-handler$
        // ...
    }

$match-preamble-declaration-seq$:
    $match-preamble-declaration$
    $match-preamble-declaration-seq$ $match-preamble-declaration$

$match-preamble-declaration$:
    $using-declaration$
    $using-enum-declaration$
    $using-directive$
    $alias-declaration$
    $namespace-alias-definition$
    $static_assert-declaration$
```

In a statement-or-expression context, the prefix introduces a match selection
statement. Otherwise, in an expression context, it introduces a match
selection expression.

`match constexpr` requires the tests and guards used to select a case to be
constant expressions and discards the unselected handlers.

The optional declaration preamble must appear before the first case. Each
declaration is in scope from its point of declaration through the remainder of
the match selection. A case does not make its names visible to the preamble or
to another case.

A match selection statement does not require a trailing semicolon.
Parentheses force expression form where a match selection statement would
otherwise be recognized.

For example:

```cpp
// expression
(match (value) -> int {
  case 0 => 1;
  case _ => -1;
});

// statement
match (value) {
  case 0 => record_zero();
  case _ => record_other();
}
```

The rules for checking, instantiating, and evaluating a complete match are
described in [Match Semantics], including the detailed rules for
[`match constexpr`].

## Handlers and Result Types

```cpp
$match-selection-expr-handler$:
    $expr-or-braced-init-list~opt~$ ;
    ! return $expression$ ;
    $static_assert-declaration$
    $jump-statement$
```

A match selection statement has no result type, and each handler is any
*statement*. This includes declaration statements, compound statements,
control statements, and jump statements. An expression statement has its
value discarded in the normal way.

Only the selected handler is evaluated. Cases do not fall through.

A handler is a protected control-flow entry. A `goto` or enclosing `switch`
cannot jump directly to a label inside a handler and bypass pattern selection.
Jumps out perform normal cleanup. The `match` itself is not a target for an
unlabelled `break` or `continue`. These jumps keep their normal targets.

A null handler is written `=> ;`. A jump statement must be valid in the
enclosing context.

The optional *trailing-return-type* specifies the result type of a match
selection expression, e.g. `-> int`. Omitting it is equivalent to specifying
`-> auto`.

Result-type deduction follows function return-type deduction. Each
participating handler must deduce the same type. Other placeholders, such as
`decltype(auto)`, use their normal deduction rules. A braced initializer
cannot deduce a placeholder result type.

A null handler and a successful `static_assert` handler contribute `void` and
require a `void` result.
A jump statement, a `not return` handler, and a handler discarded by
`match constexpr` do not participate in result-type deduction. If no handler
participates, an omitted result type defaults to `void`.

With an explicit non-placeholder result type other than `void`, each yielding
handler must initialize that type as a return statement would. The handler
expressions need not have the same type. With `-> void`, expression handlers
are evaluated as discarded-value expressions.

The match expression's value category follows its result type, as for a
function call.

A `not return` handler asserts that evaluation of its expression does not
complete normally. If the expression completes normally, the behavior is
undefined.

[@P2806R5]{.title} would be used with `match` when a handler needs a statement
block that yields a value:

```cpp
return match (var) -> int {
  case { int x } => do {
    log(x);
    do_return x;
  };
  case _ => -1;
};
```

Result deduction is performed separately for each enclosing specialization:

```cpp
constexpr auto result(auto value) {
  return match (value) {
    case int integer  => integer;
    case string& text => text.size();
    case _ => static_assert(false, "unsupported type");
  };
}
```

The last case is instantiated only for types not covered by the earlier
declaration patterns, as described in [Case-Local Instantiation].

## Guards

```cpp
$guard$:
    if ( $init-statement~opt~$ $condition$ )
```

For example:

```cpp
match (value) {
  case int x if (x > 0) => process(x);
  case _                => reject();
}
```

A name introduced by a match case's pattern is visible in that case's guard
and handler, but not in another case. Declarations introduced by the guard's
init-statement or condition follow normal `if` scope rules and are visible
in the selected handler.

The coverage rules for guarded cases are described in
[Viability, Exhaustiveness, and Usefulness].

## Match Test Expressions

```cpp
$match-test-expression$:
    match( $expression-list$ , case $pattern$ $guard~opt~$ )
```

A match test expression tests a single pattern. The `case` keyword ends the
subject list and introduces the pattern and its optional guard. Pattern names
are visible in that guard, but no names introduced by the expression are
visible outside it.

A match test expression requires its pattern to be viable. A non-viable
pattern makes the expression ill-formed rather than producing `false`.
Dependent viability requirements are checked after substitution.

The expression has type `bool`. Each subject is evaluated once. The guard is
evaluated only if the pattern matches. The result is `true` if the pattern
and optional guard succeed, and `false` otherwise.

For example:

```cpp
bool equal = match(pair, case [int x, int y] if (x == y));
```

[Strict Viability] discusses the requirement for a viable pattern and the
corresponding use of a *requires-expression* for detection.

## Pattern Conditions

```cpp
$pattern-condition$:
    case $pattern$ = $inclusive-or-expression$

$pattern-condition-chain$:
    $pattern-condition-operand$
    $pattern-condition-chain$ && $pattern-condition-operand$

$pattern-condition-operand$:
    $inclusive-or-expression$
    $pattern-condition$
```

A *pattern-condition-chain* contains at least one *pattern-condition*.

Pattern conditions have the same viability requirements as [Match Test
Expressions]. They can appear in `if`, `while`, and traditional `for` statements,
but not in `switch`:

```cpp
if (case pattern = subject) statement
while (case pattern = subject) statement
for (init-statement; case pattern = subject; expression) statement
```

Pattern conditions can participate in a left-to-right built-in conjunction:

```cpp
if (ready && case [int x, int y] = first &&
    x < y && case { string text } = second && !text.empty()) {
  use(x, y, text);
} else {
  // x, y, and text are not in scope
}
```

Names introduced by one pattern condition are visible in later `&&` elements
and the successful controlled statement, but not in `else`. In a traditional
`for`, they are also visible in the iteration expression.

A pattern name is introduced before its subject is parsed, so using the same
name on the right is self-initialization:

```cpp
int x = 42;

void test() {
  if (case int x = x) { }   // error: self-initialization
  if (case int x = ::x) { } // explicitly names the global object
}
```

The successful controlled statement of a pattern condition is a protected
control-flow entry. A `goto` or enclosing `switch` cannot jump directly to a
label inside it and bypass condition evaluation and initialization of its
pattern names.

The first top-level `=` separates the pattern from the subject. This is
unambiguous because an unparenthesized assignment expression is not a pattern.
The subject is an *inclusive-or-expression*, so a logical-and, logical-or,
conditional, or assignment expression must be parenthesized:

```cpp
if (case auto value = (ready ? first : second) && valid(value))
  use(value);
```

An `if` pattern guard is not accepted in this form. A subsequent `&&` condition
serves the purpose of a pattern guard.

`if constexpr (case P = E)` does not turn the pattern condition into a detection
operation. The `constexpr` applies after the condition has been formed.

[Subject and Lifetime] describes the lifetimes of pattern declarations and
their hidden subjects.

## Multiple Subjects

Match selections and match test expressions can match several subjects.

For example:

```cpp
match (first, second) {
  case [0, int value] => use(value);
  case [int value, 0] => use(value);
  case [_, _]         => fallback();
}

bool both_zero = match(first, second, case [0, 0]);
```

One subject is matched directly. Several subjects form an unnamed,
exposition-only product whose elements preserve the original value categories.
For this product, the top-level pattern must be a decomposition pattern,
a structured-binding declaration pattern, or a wildcard, including grouped and
or-pattern combinations of those forms. A declaration such as `auto whole`
cannot expose the unnamed product type.

A bit-field is represented by value because it cannot initialize a reference
member. A pack expansion still forms a product even when it expands to zero
or one element:

```cpp
match (values...) {
  case [auto&& ...elements] => use(elements...);
}
```

In particular, a one-element expansion does not collapse to direct matching.
The extra decomposition level remains visible:

```cpp
constexpr int classify(auto... values) {
  return match (values...) {
    case [1, 1]   => 0; // two subjects
    case [[1, 1]] => 1; // one subject that is a two-element product
    case _        => 2;
  };
}

static_assert(classify(1, 1) == 0);
static_assert(classify(std::pair(1, 1)) == 1);
```

This preserves arity matching for every pack size: `[]`, `[_]`, and `[_, _]`
continue to distinguish zero, one, and two subjects.

A comma expression remains one subject when parenthesized:

```cpp
match ((first(), second())) {
  case P => action();
}
```

## Contextual Parsing of `match`

`match` remains an identifier and can already name a type, function, or
object. A parser therefore recognizes a prefix match selection tentatively and
returns to normal parsing if the prefix does not select the match grammar.
This classification does not build the subject, perform overload resolution,
or emit diagnostics.

For valid programs, the recognition flow is:

```
start at '@`match`@', then skip an optional '@`constexpr`@'
|
+- next token is not '@`(`@' => normal parsing
`- scan through the balanced non-empty '@`( tokens )`@'
   |
   +- no matching '@`)`@' => normal parsing
   +- next token is '@`{`@'
   |  |
   |  +- in $expr-only$ context => match selection expression
   |  `- in $stmt-or-expr$ context
   |     +- next token is '@`case`@', '@`[[`@', or a preamble declaration
   |     |  => match selection statement
   |     +- '@`match`@' is not a type name => match selection statement
   |     `- tentatively parse '@`( E )`@' as a $declarator$
   |        |
   |        +- is a $declarator$ => normal parsing
   |        +- not a $declarator$ => match selection statement
   |
   +- next token is '@`->`@'
   |  |
   |  +- in $stmt-or-expr$ context => normal parsing
   |  `- in $expr-only$ context
   |     +- tentatively parse $type-id$ followed by '@`{`@' => match selection expression
   |     `- otherwise => normal parsing
   |
   `- anything else => normal parsing
```

The tentative declarator branch preserves existing declarations such as:

```cpp
struct match { constexpr match(int) {} };

match first(0);
match (second) { 0 };
match constexpr (third) { 0 };
```

A single `[` does not commit to a match selection because a braced initializer
can begin with a lambda. `[[` does commit because it begins an attributed
match case.

A trailing result type is recognized only when a complete *type-id* is
followed by `{`. This preserves normal member access:

```cpp
return match (value) -> Result { case _ => Result{}; }; // match selection
return match(value)->result;                            // member access
```

In a match test expression, a top-level comma followed by `case` separates
the subject list from the pattern:

```cpp
match(value, case a * b) // expression pattern
match(value, case T * x) // declaration pattern if T names a type
match(value, case a) * b // multiplication outside the test
```

# Patterns

This section describes the individual patterns and their semantics in detail.
The following is a simplified, informal overview of their grammar:

```cpp
$pattern$:
    $or-pattern$

$or-pattern$:
    $primary-pattern$
    $or-pattern$ || $primary-pattern$

$primary-pattern$:
    $wildcard-pattern$
    $expression-pattern$
    $declaration-pattern$
    $parenthesized-pattern$
    $decomposition-pattern$
    $alternative-pattern$
```

## Wildcard Pattern

```cpp
$wildcard-pattern$:
    _
```

A wildcard pattern always matches any *subject*.

The `_` is interpreted as a wildcard even if an existing variable named `_` is
present. To use such an identifier as an expression pattern, use an explicit
expression spelling such as `auto(_)` or `+_`.

The choice of `_` is discussed in [Wildcard and Value Patterns].

## Value and Predicate Patterns

```cpp
$expression-pattern$:
    $inclusive-or-expression$
```

Value and predicate patterns describe different matching behaviors for an
expression pattern. A value pattern tests the current subject against the
value `$E$`, while a predicate pattern invokes `$E$` on the current subject.
Value matching has priority over predicate matching, and is reflected in
the matching conditions below.

[The grammar leaves top-level `or` to [Or-pattern] and reserves `and` for a
future extension and consistency.]{.note}

The expression `$E$` is required to be a constant expression as specified in
[expr.const], e.g. a literal, `constexpr` variable, enumerator, function, or
`constexpr` function object. Note that the invocation of a predicate is not
required to be a constant expression.

Let `$S$` be the current subject. Matching is defined as follows:

1. Let `$AT$` denote the `std::alternative_traits` specialization for `$S$`.
   If `$AT$` is a complete type with a member named `alternatives` and
   `$AT$::alternatives[I].info` reflects a constant with the same canonical
   type and value as `$E$` for one or more `I`s, the value pattern matches
   if `$AT$::index($S$)` identifies any of those states. See [Advertised Values].
2. Otherwise, if both `$E$` and `$S$` have arithmetic or enumeration type, use
   the operand compatibility and conversion rules of built-in `<=>`
   ([expr.spaceship]).
   The pattern is not viable if these rules reject the operands. If they accept
   the operands, compare the converted operands using built-in equality.
   See [Built-in Value Comparisons].
3. Otherwise, if `$E$ == $S$` is well-formed and contextually convertible to
   `bool`, use that comparison. The pattern matches if the comparison result
   contextually converted to `bool` is `true`.
4. Otherwise, if the *call-expression* `($E$)($S$)` is well-formed and
   contextually convertible to `bool`, invoke `$E$` as a predicate. The pattern
   matches if the invocation result contextually converted to `bool` is `true`.

   [The parenthesized `($E$)` is intentional, to suppress
   argument-dependent lookup.]{.note}
5. Otherwise, the pattern is not viable.

In the following example, `0` is compared with `value`, while `is_even` is
invoked as a predicate with `value` as the argument:

```cpp
bool is_even(int value) { return value % 2 == 0; }

std::string_view classify(int value) {
  return match (value) -> std::string_view {
    case 0       => "zero";
    case is_even => "even";
    case _       => "odd";
  };
}
```

Predicate patterns are useful with classification APIs such as reflection:

```cpp
consteval std::string_view classify(std::meta::info entity) {
  return match (entity) -> std::string_view {
    case std::meta::is_type => "type";
    case std::meta::is_variable => "variable";
    case std::meta::is_function => "function";
    case _ => "other";
  };
}

static_assert(classify(^^int) == "type");
```

### Built-in Value Comparisons

These rules prevent a `bool` value from matching other arithmetic types, require
enumeration operands to have the same enumeration type, and reject narrowing
conversions other than integral-to-floating conversions.

For example, given a `variant<bool, int>`, the patterns `{ true }` and
`{ false }` match only the `bool` alternative:

```cpp
using V = std::variant<bool, int>;

int classify(const V& v) {
  return match (v) {
    case { true }       => 0;
    case { false }      => 1;
    case { int number } => number;
  };
}
```

Enumeration values are compared using built-in equality rather than `==`,
consistent with `switch`:

```cpp
enum Mode { Read, Write };

bool operator==(Mode, Mode); // not used by switch or match

int classify(Mode mode) {
  return match (mode) {
    case Read  => 0;
    case Write => 1;
  };
}
```

A guard can be used to explicitly invoke `operator==`:

```cpp
match (mode) {
  case Mode m if (m == Read) => selected();
  case _                     => other();
}
```

### Advertised Values

`bool` and enumeration types have built-in advertised values. For `bool`,
these are `true` and `false`. For an enumeration type, they are its distinct
enumerator values. `std::alternative_traits` allows a user-defined type to
advertise values in the same way.

Matching an advertised value tests the active state rather than comparing the
subject with the value.

When the specialization does not advertise `$E$`, matching continues with the
remaining steps above. For example, `case 0` matching a subject `opt` of type
`optional<int>` still goes to step 3 and performs `0 == opt`.

The proposed `alternative_traits` specialization for `std::partial_ordering`
advertises its four values, making this `match` exhaustive without a wildcard.
Without the specialization, these value patterns would invoke `operator==` which
would not contribute to exhaustiveness coverage.

```cpp
std::string_view describe(std::partial_ordering order) {
  return match (order) -> std::string_view {
    case std::partial_ordering::less => "less";
    case std::partial_ordering::equivalent => "equivalent";
    case std::partial_ordering::greater => "greater";
    case std::partial_ordering::unordered => "unordered";
  };
}
```

The coverage rules are described in [Viability, Exhaustiveness, and Usefulness],
and the choice of expressions as patterns is discussed in
[Wildcard and Value Patterns].

## Declaration Pattern

Declaration patterns use existing variable and structured-binding declaration
forms, such as:

```cpp
case int i
case const Widget& ref
case auto&& fwd
case auto&& [x, y]
case std::integral auto j
case int T::* mem
case int (*fn)()
case int (&arr)[5]
```

A declaration pattern first tests whether its declaration is viable for the
current subject. Viability has more restrictive conditions than normal
declaration initialization. For example, `case bool b` is not viable for an
`int` subject even though `bool b = 42;` would be well-formed.

Let `$S$` be the current subject expression and `$D$` the declared type after
placeholder deduction, if any. The declaration is statically viable when the
implicit conversion sequence for copy-initializing `$D$` from `$S$` is a
standard conversion sequence and one of the following holds:

1. `$D$` is not a reference type and, after removing top-level cv-qualifiers,
   `$D$` is the subject type or an unambiguous base class of the subject type.
2. `$D$` is not a reference type, `$D$` and the subject are pointer or
   pointer-to-member types, and, after any lvalue-to-rvalue conversion, they
   differ only by the permitted standard pointer, function-pointer, and
   qualification conversions.
3. `$D$` is a reference type and the type referred to by `$D$` is
   reference-compatible with the type of `$S$` as specified in [dcl.init.ref].

Static declaration matching does not require a runtime test. If it does not
apply, a class declaration can use the runtime cast described in
[Polymorphic Class Matching]. The pattern is then viable only if the cast is
well-formed, and matches only if the cast succeeds.

If the pattern matches and the declaration has a name, it is copy-initialized
from the subject or the adjusted result of the runtime cast.

For example:

```cpp
match (42) {
  case int value => use(value);
}
```

Base-class accessibility and initialization are checked in the context of the
`match`. Promotions, numeric conversions, and user-defined conversions do not
make a declaration pattern viable.

The derived-to-base case does not require a polymorphic type. A reference
binds the base subobject. A non-reference declaration copies or moves that
subobject and may slice.

Pointer declarations require the subject itself to have pointer or
pointer-to-member type. This excludes conversion from `std::nullptr_t`, integer
null pointer constants, array-to-pointer conversion, and function-to-pointer
conversion:

```cpp
int* pointer = nullptr; // normal initialization permits conversion

match (nullptr) {
  case int* p => use(p); // not viable: subject is std::nullptr_t
}
```

The allowed pointer conversions point to the same object, a base subobject,
or the same function. For example, a `const int*` declaration pattern can match
an `int*` subject:

```cpp
match (pointer) {
  case const int* value => use(value);
}
```

These conversions do not invoke user code. To match a null pointer value, use
`nullptr`. Arrays and functions can be captured by corresponding reference
declarations.

Reference compatibility prevents a reference declaration from binding to a
temporary produced by converting the subject to another type. It does not
prevent materializing a prvalue of the same type:

```cpp
match (42) {
  case const int& r => use(r); // binds to the materialized int
}
```

A broader base-class or pointer declaration can make a later narrower
declaration redundant. Cases have source-order priority, rather than the
ranking of an overload set, as described in [Case Selection and Initialization].

Viability does not imply that the selected initialization is well-formed.
A viable declaration can still require a deleted copy constructor. Unless its
instantiation is skipped by the coverage rules in [Case-Local Instantiation],
an invalid initialization is an error rather than a failed match.
[Dependent Case Matching] illustrates this in templates.

A declared name is introduced immediately for lookup, but using it from the
same pattern is ill-formed. Pattern names are results of a successful match and
are available to its guard and handler. They are not inputs to other parts of
the pattern.

A declaration pattern has no nested pattern. A structured-binding declaration
can recursively introduce names for its elements, but cannot simultaneously
name a whole value and match it with another pattern. Whole-value naming is
discussed in [And-Pattern and Whole-Value Naming Patterns].

[Restricted Initialization] discusses these restrictions and the precedent
from exception handler matching.

### Omitted Names

A declaration pattern can omit its identifier. It has the same viability
and well-formedness requirements as the corresponding named declaration,
including access, deleted constructors, and reference binding, but does not
perform the initialization:

```cpp
case Widget          // checks whether `Widget _` would be valid
case Widget _        // initializes and destroys an ignored object
case const Widget&   // checks whether the reference could bind
case std::integral auto
case std::ranges::viewable_range auto&&
case [auto&&, auto&&]
```

Because the initialization is not evaluated, no object is created or
destroyed, the subject cannot be moved from, and the hypothetical operation
does not contribute to the exception specification. Invalid hypothetical
initializations are diagnosed as for named declaration patterns.

`void` and cv-`void` are explicitly supported. This matters for dependent
`void` expressions and `expected<void, E>` projections.

### Polymorphic Class Matching

A declaration pattern first applies the static matching rules above. If they
do not apply, a class declaration can apply the corresponding pointer-form
`dynamic_cast` to a polymorphic class subject.

This includes casts to public derived targets, virtual inheritance, pointer
adjustment, and valid cross-casts. A failed cast is a non-match. After a
successful cast, the declaration's cv/ref spelling has its normal effect:
`Circle&` binds the adjusted object, while `Circle` copies or moves from it.

For example:

```cpp
void draw(Shape& shape) {
  match (shape) {
    case Circle& circle       => draw_circle(circle);
    case Triangle& triangle   => draw_triangle(triangle);
    case Rectangle& rectangle => draw_rectangle(rectangle);
    case _                    => draw_unknown(shape);
  }
}
```

Pointer declaration patterns do not perform runtime polymorphic casts.
To match a pointee's runtime type, first use an alternative pattern to project
the non-null state and then apply a class declaration pattern to that object.
[Pointer Subjects] discusses this choice.

Matching must also account for derived classes defined elsewhere. If `Square`
derives from `Rectangle` in another translation unit or shared library, a
`Square` passed as `Shape&` must still match `Rectangle&`. Comparing exact
dynamic types or vtable pointers is not enough. Listing every currently known
derived class is not exhaustive, so a base-class or wildcard fallback is
still required.

`auto&&` matches the current `Shape` subject. It does not acquire the unknown
most-derived type. A `Circle&` declaration can use static matching in one
instantiation and a runtime polymorphic cast in another:

```cpp
void dispatch(auto& value) {
  match (value) {
    case Circle& circle => use(circle);
    case _              => fallback(value);
  }
}

Circle circle;
dispatch(circle);                       // exact binding
dispatch(static_cast<Shape&>(circle));  // runtime polymorphic cast succeeds
```

A generic function can constrain the static types that it accepts:

```cpp
void dispatch_statically(auto& value) {
  match (value) {
    case std::same_as<Circle> auto& circle => use(circle);
    case _                                 => fallback(value);
  }
}
```

The constrained placeholder deduces `Circle` from a `Circle&` subject and
`Shape` from a `Shape&` subject. The latter fails the constraint rather than
requesting a runtime polymorphic cast.

### Declaration vs Expression Ambiguity

Declaration patterns use existing declarator forms. If the outer
`$noptr-declarator$` is a terminal `( $ptr-declarator$ )`, the result is an
expression pattern. An outer function or array suffix instead makes it
declaration syntax. Parentheses within the enclosed `$ptr-declarator$` are
handled recursively:

```cpp
case T(value)          // expression pattern
case auto((value))     // expression pattern
case T* value          // declaration pattern
case R (*function)()   // declaration pattern
case R ((*function))() // declaration pattern
case T (&array)[N]     // declaration pattern
```

A functional cast such as `auto(R(*function)())` forces the expression
interpretation.

The resulting declaration must declare a variable. For example,
`T(function)()` has declaration syntax but is ill-formed because it declares a
function. The grammar also admits structured-binding declarations, but not
storage-class forms such as `static` and `thread_local`. The disambiguation is
discussed further in
[Declaration-Pattern Syntax](#declaration-pattern-syntax).

At the start of a pattern, `[[` is interpreted as an attribute only when a
complete attribute can continue a declaration pattern. Otherwise, it begins
a nested decomposition pattern.

## Parenthesized Pattern

```cpp
$parenthesized-pattern$:
    ( $pattern$ )
```

A parenthesized pattern groups a pattern without changing its current subject.
It is viable when its nested pattern is viable, matches when that pattern
matches, and introduces the same names.

```cpp
match (direction) {
  case (north or south) => vertical();
  case _ => horizontal();
}
```

An opening `(` selects pattern grammar. The closing `)` ends that pattern,
which cannot be continued as a postfix or binary expression. An expression
beginning with `(` can instead be written inside a functional cast, such as
`auto((value) + 1)`.

The reasons for general pattern grouping are discussed in
[Parentheses and Or-pattern Syntax].

## Or-pattern

```cpp
$or-pattern$:
    $primary-pattern$
    $or-pattern$ || $primary-pattern$
```

An or-pattern applies its viable subpatterns to the same subject from left to
right and succeeds on the first match. It is viable when at least one
subpattern is viable for its current subject.

For example:

```cpp
match (direction) {
  case Direction::north or Direction::south => vertical();
  case Direction::east or Direction::west   => horizontal();
}
```

It composes recursively, so several values can share one projection:

```cpp
match (response) {
  case { .error: timeout or cancelled } => retry();
  case _ => fail();
}
```

Every subpattern must introduce the same ordered names and pack structure.
The corresponding declarations need not have the same type. The selected
subpattern determines their types, and the declaration, guard, and handler are
instantiated together for that subpattern:

```cpp
match (value) {
  case { int value } or { const std::string& value } => use(value);
}
```

When the complete pattern matches, only the selected subpattern's named
declarations are initialized. If its guard fails, matching continues with the
next source case, not with another subpattern of the same or-pattern.

The punctuator `||` has the same grammatical meaning as the alternative token
`or`. Parentheses still group a pattern, so matching the result of a logical
expression requires an unambiguous expression spelling:

```cpp
case first or second       => either_pattern();
case (first or second)     => grouped_pattern();
case bool(first || second) => boolean_expression();
```

The choice of `or` and its interaction with expression syntax are discussed in
[Parentheses and Or-pattern Syntax].

## Decomposition Pattern

```cpp
$decomposition-pattern$:
    [ $decomposition-pattern-list~opt~$ ]

$decomposition-pattern-list$:
    $decomposition-pattern-element$
    $decomposition-pattern-list$ , $decomposition-pattern-element$

$decomposition-pattern-element$:
    $pattern$
    ...
    $inclusive-or-expression$ ...
```

`[P@~1~@, /* ... */, P@~n~@]` decomposes the current subject using the
structured-binding rules, then matches each component recursively.

A decomposition pattern is viable when the subject can be decomposed to the
required number of elements and each nested pattern is viable for its
corresponding element. It matches when every nested pattern matches its
corresponding element.

For example:

```cpp
match (point) {
  case [0, 0] => origin();
  case [int x, 0] => on_x_axis(x);
  case [0, int y] => on_y_axis(y);
  case [int x, int y] => elsewhere(x, y);
}
```

The empty decomposition pattern `[]` matches a subject that decomposes to
zero elements:

```cpp
case [] => empty_product();
```

Each component has the type and cv-qualification given by the
structured-binding rules. Its value category as the current subject of a
nested pattern is determined as follows:

- Array elements and non-reference data members are accessed through the
  current subject. They are lvalues when the subject is an lvalue and xvalues
  otherwise.
- Reference data members are lvalues regardless of the subject's value
  category.
- For tuple-like decomposition, the reference initialized by `get<I>`
  determines the category. An lvalue reference gives an lvalue subject,
  while an rvalue reference gives an xvalue subject. A prvalue result is
  materialized as required by that reference initialization.

The unnamed product used for [Multiple Subjects] keeps each subject's
individual value category. The motivation for this forwarding behavior is
discussed in [Decomposition and Forwarding].

A decomposition pattern does not impose an evaluation order between its nested
patterns. For `[1, 2]`, either nested pattern may be tested first.
[Matching Operation Order and Reuse] describes the rules for a complete match.

An expression beginning with `[` must use an unambiguous expression spelling,
such as `auto([] { return 1; }())`, rather than decomposition syntax.

### Packs

At most one arity-inferred subpattern pack is allowed:

```cpp
case [auto&& first, auto&& ...middle, auto&& last]
case [auto&& first, auto&& ..., auto&& last]
case [auto&& first, ..., auto&& last]
```

The first form introduces a local pack name whose types are deduced
independently. The second is an omitted-name placeholder declaration pack. It
checks each declaration but performs no initialization. A bare `...` is a
wildcard pack, the pack form of `_`, and ignores an arity-inferred sequence of
elements. Each arity-inferred pack can be empty, and its size is the
decomposition arity minus the fixed prefix and suffix.

An enclosing expression pack expands to a fixed number of value patterns:

```cpp
template <int... Values>
void classify(const auto& tup) {
  match (tup) {
    case [Values...] => exact_sequence();
    case _ => different();
  }
}
```

An enclosing type pack similarly expands to a fixed number of declaration
patterns. Following function parameter pack syntax, the declaration pack can
introduce a local pack name:

```cpp
template <typename... Types>
void classify(const auto& tup) {
  match (tup) {
    case [Types... values] => typed_sequence(values...);
    case _ => different();
  }
}
```

Omitting the name as `[Types...]` performs the same checks without initializing
the declarations. Both forms can expand to an empty sequence.

A declaration such as `Widget... xs` is ill-formed when `Widget` names a single
type rather than a type pack.

Named declaration packs can be expanded in their case's guard and handler.
Declaration patterns can themselves contain structured-binding packs:

```cpp
case auto [...elements] => (... + elements);
```

Subpattern packs are only allowed as decomposition-list elements. They cannot be
parenthesized, used outside a decomposition pattern, or combined directly with
`or`. An or-pattern can still combine complete decomposition patterns
containing packs:

```cpp
case [0, auto&& ...values] or [auto&& ...values, 0] => use(values...);
case [auto&& ...values or _] => use(values...); // error
```

Subpattern packs are leaf patterns by design. They cannot apply an arbitrary
nested pattern repeatedly. For example, this does not match a tuple of
pair-like elements:

```cpp {.not_proposed}
case [...[auto x, auto y]] => use(x..., y...);
```

## Alternative Pattern

```cpp
$alternative-pattern$:
    { $pattern$ }
    { $type-id$ : $pattern$ }
    { $type-constraint$ : $pattern$ }
    { $named-selector$ : $pattern$ }
    { $named-selector$ }
    { }

$named-selector$:
    . $identifier$
    . $simple-template-id$
```

For an alternative type, braces request alternative selection. A projecting
form then applies its nested pattern to the selected projection.

A projecting form is viable when its nested pattern is viable for at least
one projection selected by the form. It matches when selection succeeds and
the nested pattern matches that projection. A form without a nested pattern
matches when selection succeeds.

For example, an `optional<int>` projects its contained `int` when engaged,
while `{}` matches its empty state:

```cpp
optional<int> value;

match (value) {
  case { int integer } => use(integer);
  case {}              => empty();
}
```

A declaration outside braces instead matches the current subject. For a
`variant`, `auto& whole` binds the whole `variant`, while `{ auto& payload }`
binds its active alternative.

For a polymorphic class that also provides `alternative_traits`, a bare
declaration uses the rules in [Declaration Pattern], including a runtime cast
when applicable. Braces instead request the alternative protocol.

### Closed Alternative Types

A closed alternative type advertises a finite set of states. `{ P }` considers
every projectable state for which `P` is viable. Matching tests whether one of
those states is active using `index(subject)`. If so, `P` matches against its
`get<State>(subject)` projection.

```cpp
void consume_whole(variant<int, string>&);

void consume_payload(int&);
void consume_payload(string&);

variant<int, string> value;

match (value) {
  case auto& whole => consume_whole(whole);
}

match (value) {
  case { auto& payload } => consume_payload(payload);
}
```

The payload case and its handler are instantiated separately for `int` and
`string`, as described in [Case-Local Instantiation].

The projection performed by the braces can be illustrated with `std::visit`:

::: cmptable

#### Alternative Projection {width=.42}

```cpp
match (var) {
  case { P1 } => E1;
  case { P2 } => E2;
}
```

#### Illustrative Comparison {width=.58}

```cpp
std::visit([](auto& payload) {
  match (payload) {
    case P1 => E1;
    case P2 => E2;
  }
}, var);
```

:::

On the right, `std::visit` explicitly projects the alternative and `match`
applies `P1` and `P2` directly to that projection. Braces perform both steps
without requiring the user to write the generic visitor or call `std::visit`.

The comparison illustrates projection, not all source-case checking rules.
For a known alternative type, each source case must still have a viable
projection. An extra `{ char }` case on `variant<int, string>` is ill-formed,
whereas the generic visitor can omit its `char` case in each specialization.
See [Dependent Case Matching].

The comparison covers only advertised alternatives. Handling the valueless
state of `variant` is described in [Required and Residual Domains].

A nested pattern can be viable for more than one index, including repeated
alternatives of the same type:

```cpp
variant<int, int> value;

match (value) {
  case { const int& integer } => use(integer); // covers both indices
}
```

Qualification adjustments can also make one declaration apply to several
alternatives. [Case-Local Instantiation] describes which pattern, guard, and
handler instantiations are needed. The protocol operations are described in
[Closed Protocol].

### Selectors

- `{ P }` considers each projectable state and applies `P` to its projection.
- `{ T: P }` considers each projectable state whose advertised alternative
  type is exactly `T`, then applies `P` to the selected projection. Repeated
  alternatives are considered independently. Selection is by the exact
  advertised type. `T` is not itself a declaration pattern.
- `{ C: P }`, where `C` is a type-constraint, considers each projectable state
  whose declared alternative type satisfies `C`, then applies `P` to its
  projection.
- `{ .name: P }` selects a named state and applies `P` to its projection.
- `{ .name }` selects a named state without requiring its projection.
- A provider can expose parameterized names. For example, variant provides
  `.index<I>` for each declared index `I`; `{ .index<I>: P }` applies `P` to
  that alternative's projection, while `{ .index<I> }` selects the state
  without requiring a projection.

Named selectors are looked up in the type returned by `index(subject)`. For a
scoped enumeration, `.name` names an enumerator. For a class type, `.name` or
`.name<I>` names a constant state value supplied by that type. An integral
discriminator provides no named selectors. The named value identifies the
selected state, and a projecting form uses that state's `get` operation.
See [Named State Values] for how a provider exposes these values.

Named projection chooses an advertised state before matching its projection:

```cpp
expected<int, Error> result;

match (result) {
  case { .value: int value }    => use(value);
  case { .error: Error& error } => report(error);
}
```

Type selectors distinguish alternatives when their behavior differs. When
alternatives share behavior, the selectors can be omitted and one nested
pattern can cover every projection for which it is viable:

::: cmptable

### Exact Type Selectors {width=.6}

```cpp
variant<tuple<int, int>, pair<int, int>> value;

match (value) {
  case { tuple<int, int>: auto& [x, y] } => use_tuple(x, y);
  case { pair<int, int>: auto& [x, y] } => use_pair(x, y);
}
```

### Shared Structural Pattern {width=.4}

```cpp
variant<tuple<int, int>, pair<int, int>> value;

match (value) {
  case { auto& [x, y] } => use_product(x, y);
}
```

:::

### Empty and Non-Projectable States

`{}` matches an advertised empty state, identified by `empty == true` in
`alternatives`. It does not match every non-projectable state.

Raw pointers have a built-in null/non-null alternative model. The null state
is empty. For a non-void pointee, the non-null state projects the pointee by
dereferencing the subject:

```cpp
Widget* pointer = find_widget();

match (pointer) {
  case { Widget& widget } => use(widget);
  case {}                 => absent();
}
```

For a `void*`, the non-null state has type `void`. `{ void }` selects it without
dereferencing the pointer.

In the pointer and `optional` models, the value patterns `nullptr` and `nullopt`
select the same states as `{}`, respectively. Their state selection follows
[Advertised Values].

A value-selected state is non-projectable but need not be empty. For example,
the connection states in [States and Projections] have constant labels but
are not selected by `{}`.

`expected<T, E>` is modeled as value/error, not value/empty. Both states are
projectable, including a successful state of type `void`. Such a state is not
empty:

```cpp
expected<void, Error> result;

match (result) {
  case { void } => completed();
  case { Error& error } => report(error);
}
```

### Open Alternative Types

An open alternative type such as `any` cannot enumerate all of its possible
types. It still uses braces to make the runtime access explicit.

A bare `case int integer` does not look inside the `any`; it tries to match
the `any` object itself and fails. The projecting forms instead use the
following operations:

- `{ T: P }` calls `try_cast<T>(subject)`.
- A direct declaration such as `{ const string& text }` calls
  `try_init<const string&>(subject)`.
- `{}` calls the optional `has_value(subject)` operation and matches when its
  result is contextually false.

The projecting pattern is viable when the protocol call is well-formed and
its nested pattern is viable for the projection.

A projection result is materialized once and tested as an lvalue. A false
result is a non-match. Otherwise, the result is dereferenced with the value
category of the original call expression and the nested pattern is matched
against that projection.

For example:

```cpp
any value;

match (value) {
  case {}                     => empty();
  case { int: auto& integer } => use(integer);
  case { const string& text } => print(text);
  case _                      => unknown();
}
```

Both projection operations receive their type argument unchanged. This lets a
specialization interpret it as a selected type in the first form and as a
declaration type in the second. For example, `any` can reject the selector
`{ int&: P }` while supporting the declaration `{ int& value }`.

An open alternative type cannot give its unknown remainder one static
projection type. In the form `{ P }`, `P` must therefore be a declaration with
a concrete declared type. Forms such as `{ auto&& value }` and `{ _ }` are
ill-formed, as are type-constraint, named, and indexed selectors. `{}` is
ill-formed when the specialization omits `has_value`.

[Open Protocol] describes the operation contracts and example specializations.
The syntax and alternatives considered are discussed in
[Alternative Projection and Polymorphic Casts].

---

# `alternative_traits` Protocol

This section describes how a type advertises its states and supplies their
projections. The information is used by [Value and Predicate Patterns],
[Alternative Pattern], and [Viability, Exhaustiveness, and Usefulness].

Two forms of the protocol are proposed: **closed** and **open**.
The closed protocol supports examples such as `optional`, `expected`,
and `variant`, while the open protocol supports examples such as `any`
and `exception_ptr`.

A specialization with a member named `alternatives` uses the closed indexed
protocol. Otherwise, it uses the open protocol.

## Closed Protocol

A complete closed customization for the expected-like `my::Result<T, E>`
looks as follows:

```cpp
template <class T>
struct alternative_traits;

struct alternative_info {
  meta::info info;
  bool empty;

  consteval alternative_info(meta::info info = {}, bool empty = false);
};

template <class T, class E>
struct alternative_traits<my::Result<T, E>> {
  static constexpr alternative_info alternatives[] = {^^T, ^^E};
  static constexpr bool has_residual_states = false;

  enum class state : bool { value, error };

  static constexpr state index(my::Result<T, E> const& value) noexcept {
    return value.has_value() ? state::value : state::error;
  }

  template <state State, class Self>
  static constexpr decltype(auto) get(Self&& self) {
    if constexpr (State == state::value) {
      return std::forward<Self>(self).value();
    } else if constexpr (State == state::error) {
      return std::forward<Self>(self).error();
    } else {
      static_assert(false);
    }
  }
};
```

### States and Projections

The `alternatives` array describes the advertised state domain. Element `I`
describes state `I`. Its `info` is one of:

- null, for a state with no advertised type or value;
- a reflected type, for a projectable state; or
- a reflection for which `meta::constant_of(info)` can be evaluated as a
  constant expression, for a state with a value label.

The `alternative_info` constructor stores the supplied reflection. A value
label is identified by the type and value obtained from `meta::constant_of(info)`,
not by the declaration it reflects. [Advertised Values] describes how a value
pattern uses that label.

A state is projectable if and only if its `info` reflects a type, including
`void`. It requires a compatible projection and must have `empty == false`.
States with null `info` and value-selected states are not projectable, even if
the specialization provides `get` for them. `empty == true` identifies an empty
state. Such a state can also advertise a value, as for `nullopt`, or it can
have null `info`.

The remaining members have the following contracts:

- `index(subject)` identifies the active state and is `noexcept`.
- `get<State>(subject)` provides the projection for a projectable state. It is
  called only when that state is active and preserves the cv-qualification and
  value category specified by the customization.
- `has_residual_states` states whether runtime states can exist outside the
  advertised set. [Required and Residual Domains] describes their role in
  checking a match.

A connection can expose a closed domain without making the connection itself
comparable with its state labels:

```cpp
namespace my {
  enum class ConnectionState { disconnected, connecting, connected };

  class Connection {
  public:
    ConnectionState state() const noexcept;
  };
}

template <>
struct std::alternative_traits<my::Connection> {
  static constexpr alternative_info alternatives[] = {
    ^^my::ConnectionState::disconnected,
    ^^my::ConnectionState::connecting,
    ^^my::ConnectionState::connected,
  };
  static constexpr bool has_residual_states = false;

  static constexpr my::ConnectionState
  index(const my::Connection& connection) noexcept {
    return connection.state();
  }
};
```

The advertised values can then be used directly:

```cpp
void monitor(const my::Connection& connection) {
  match (connection) {
    case my::ConnectionState::disconnected => wait_for_connection();
    case my::ConnectionState::connecting   => show_progress();
    case my::ConnectionState::connected    => begin_work();
  }
}
```

No `get` operation is provided because these states are value-selected and
non-projectable.

### Named State Values

The type returned by `index(subject)` can expose constant state values for the
named selectors described in [Selectors]. The `my::Result` specialization above
exposes `state::value` and `state::error`. A class discriminator can instead
provide member constants or variable templates, as in the `variant`
specialization below.

These names denote values of the same discriminator, rather than a separate
set of state identifiers. A type that wants synonyms defines names for the
same value. [Required and Residual Domains] describes how aliases affect
coverage.

## Open Protocol

An open alternative type omits the finite state list:

```cpp
template <>
struct alternative_traits<any> {
  static bool has_value(const any& value) noexcept;

  template <class T, class Self>
  static auto try_cast(Self&& self) noexcept;

  template <class T, class Self>
  static auto try_init(Self&& self) noexcept;
};
```

`try_cast<T>` and `try_init<T>` supply typed projections. Their use by patterns
is described in [Open Alternative Types]. The result must support a
contextual conversion to `bool` as an lvalue and dereferencing with the value
category of the call expression. Its dereference operation supplies the
projection and can preserve the subject's cv-qualification and value category.

An open specialization can additionally provide `has_value(subject)`. If
present, its result is contextually convertible to `bool` and indicates whether
the subject is engaged. The empty state is distinct from every successful
`try_cast` and `try_init`.

For `any`, both operations can use the same small result type:

```cpp
template <>
struct alternative_traits<any> {
  template <class Self, class Pointer>
  struct result {
    Pointer pointer;

    explicit operator bool() const noexcept { return pointer != nullptr; }

    decltype(auto) operator*() && noexcept {
      return forward_like<Self>(*pointer);
    }
  };

  static bool has_value(const any& value) noexcept {
    return value.has_value();
  }

  template <class T, class Self>
  static auto try_cast(Self&& self) noexcept {
    auto* pointer = any_cast<T>(addressof(self));
    return result<Self, decltype(pointer)>{pointer};
  }

  template <class T, class Self>
  static auto try_init(Self&& self) noexcept {
    auto* pointer = any_cast<remove_reference_t<T>>(addressof(self));
    return result<Self, decltype(pointer)>{pointer};
  }
};
```

`try_cast` preserves the explicit selector. `try_init` removes only the
reference used by the declaration before querying `any_cast`; cv-qualification
continues to constrain the resulting projection.

The `exception_ptr_cast` proposed by [@P2927R3] makes the corresponding
`exception_ptr` specialization smaller:

```cpp
template <>
struct alternative_traits<exception_ptr> {
  static bool has_value(const exception_ptr& value) noexcept {
    return bool(value);
  }

  template <class T>
  static const auto* try_cast(const exception_ptr& value) noexcept {
    return exception_ptr_cast<T>(value);
  }

  template <class T>
  static const auto* try_init(const exception_ptr& value) noexcept {
    return exception_ptr_cast<remove_cvref_t<T>>(value);
  }
};
```

The prototype implements the `any` specialization. Its library does not yet
provide `exception_ptr_cast`, so the `exception_ptr` specialization remains a
design sketch.

## Standard Specializations

The proposed standard specializations are:

| Subject | Model | Required states | Residual state |
|:--------------------:|-------------------------------|:--------------------------:|:------------------:|
| `T*` | built-in closed nullable type | null, value | none |
| `unique_ptr<T, D>` | closed nullable type | null, value | none |
| `shared_ptr<T>` | closed nullable type | null, value | none |
| `optional<T>` | closed nullable type | null, value | none |
| `expected<T, E>` | closed value-or-error type | value, error | none |
| `variant<Ts...>` | closed indexed alternative type | every declared index | valueless |
| `any` | open type-indexed alternative type | empty and selected types | open remainder |
| `exception_ptr` | open type-indexed alternative type | empty and selected types | open remainder |
| comparison category | closed value domain | every distinct result | none |
| `chrono::month` | finite value domain | the twelve named months | values outside the advertised domain |
| `chrono::weekday` | finite value domain | the seven named weekdays | values outside the advertised domain |

Raw pointers use built-in language semantics. We still provide an
`alternative_traits<T*>` specialization so that a smart pointer with exactly
the same state mapping can explicitly reuse it. A user-defined type does not
acquire that closed two-state domain just by providing pointer-like operations.
The non-array `unique_ptr` and `shared_ptr` specializations inherit this model.

`variant` uses its index and a projection whose precondition is the selected
index. `optional` advertises null index 0 and value index 1.
`expected` advertises value index 0 and error index 1. A binary alternative type
with named states can use a `bool`-backed enumeration as its index type.

The built-in pointer behavior is equivalent to the following specialization:

```cpp
template <class T>
struct alternative_traits<T*> {
  static constexpr alternative_info alternatives[] = {
    {meta::reflect_constant(nullptr), /*empty=*/true},
    ^^T,
  };
  static constexpr bool has_residual_states = false;

  enum class state : bool { null = false, value = true };

  static constexpr state index(auto const& value) noexcept {
    return value ? state::value : state::null;
  }

  template <state State, class Self>
    requires (State == state::value)
  static constexpr decltype(auto) get(Self&& self) noexcept {
    if constexpr (is_void_v<T>)
      return;
    else
      return *std::forward<Self>(self);
  }

};
```

```cpp
template <class T>
struct alternative_traits<optional<T>> {
  static constexpr alternative_info alternatives[] = {
    {^^nullopt, /*empty=*/true},
    ^^T,
  };

  enum class state : bool { null = false, value = true };

  static constexpr state index(optional<T> const& value) noexcept {
    return value.has_value() ? state::value : state::null;
  }

  template <state State, class Self>
    requires (State == state::value)
  static constexpr decltype(auto) get(Self&& self) noexcept {
    return *std::forward<Self>(self);
  }
};
```

The pointer specialization templates the parameter of `index` so that a smart
pointer with the same state mapping can inherit the implementation. Its `get`
operation follows the built-in projection rules described in
[Empty and Non-Projectable States].

`optional` defines its own specialization because its null state is spelled
`nullopt`.

`expected` advertises two projectable states, including `void` for a successful
`expected<void, E>`:

```cpp
template <class T, class E>
struct alternative_traits<expected<T, E>> {
  static constexpr alternative_info alternatives[] = {^^T, ^^E};
  static constexpr bool has_residual_states = false;

  enum class state : bool { value = false, error = true };

  static constexpr state index(expected<T, E> const& value) noexcept {
    return value.has_value() ? state::value : state::error;
  }

  template <state State, class Self>
  static constexpr decltype(auto) get(Self&& self) {
    if constexpr (State == state::value)
      return *std::forward<Self>(self);
    else
      return std::forward<Self>(self).error();
  }
};
```

`expected` exposes only the state names `value` and `error`, without synonyms
such as `err` or a parameterized name `.index<I>`.

Variant advertises every declared index, exposes those indices through the
parameterized name `.index<I>`, and has a residual valueless state:

```cpp
template <class... Types>
struct alternative_traits<variant<Types...>> {
  static constexpr alternative_info alternatives[] = { ^^Types... };
  static constexpr bool has_residual_states = true;

  struct state {
    size_t value;

    template <size_t I>
    static constexpr size_t index = I;

    constexpr operator size_t() const noexcept { return value; }
  };

  static constexpr state index(variant<Types...> const& value) noexcept {
    return {value.index()};
  }

  template <size_t I, class Self>
  static constexpr decltype(auto) get(Self&& self) noexcept {
    return /* unchecked projection of alternative I */;
  }
};
```

The discriminator is a class so that it can provide the parameterized selector
`.index<I>`. Its conversion to `size_t` makes it directly comparable with those
selector values and usable as the condition of a `switch`. The selected index
is passed directly to `get<I>`.

`.index<I>` exists because `variant`'s discriminator provides a variable
template mapping `I` to its state, not because positional selection is
implicit in every `alternative_traits` specialization. Since the language has
already checked and saved the index, the standard-library specialization can
use a private operation with that precondition without adding a new public
`variant` API.

# Match Semantics

Individual pattern forms specify how they match their current subjects. This
section describes how a complete match is checked, instantiated, and
evaluated.

## Viability, Exhaustiveness, and Usefulness

A pattern is *viable* for a subject when the static matching requirements of
its pattern form are satisfied. Viability is independent of the subject's
runtime value and preceding cases. A case in a non-dependent match whose
pattern is not viable is ill-formed:

```cpp
variant<int, string> value;

match (value) {
  case { char character } => use(character); // error: not viable
  case _                  => fallback();
}
```

Viability does not imply that a selected declaration's initialization is
well-formed, as described in [Declaration Pattern]. Guards
and handlers are checked separately as described in [Case-Local Instantiation].

Coverage from a preceding case cannot turn a non-viable pattern into a
redundant one. In a dependent match, a pattern is ill-formed only when it can be
established that no substitution can make it viable. Otherwise, case
instantiations for which it is not viable are omitted as described in
[Dependent Case Matching]. A dependent or opaque matching operation is
considered potentially viable unless the pattern can be proven
non-viable without evaluating that operation.

Exhaustiveness asks whether the cases cover every required value in the
subject's domain. A non-exhaustive match selection is ill-formed:

```cpp
bool value;

match (value) {
  case true => yes();
}; // error: example of a missing case: false
```

Usefulness additionally considers the coverage of preceding unguarded cases.
A viable case that cannot be selected is redundant. Such a source case is
well-formed, and implementations should warn:

```cpp
match (value) {
  case true  => yes();
  case false => no();
  case _     => impossible();
}; // warning: redundant case
```

Usefulness also affects case instantiation, as described in [Case-Local
Instantiation]. A source case can be useful overall even when some of its
case instantiations are not.

Guarded cases do not contribute coverage, even when a guard is manifestly
`true`. This keeps coverage independent of arbitrary constant evaluation and
avoids changing exhaustiveness when a guard expression is refactored. A guarded
case can nevertheless be redundant when preceding unguarded cases cover its
pattern.

Coverage uses the structural matching information supplied by each pattern
form. An advertised value pattern covers the states selected by its label,
including every state with the same canonical label. User-defined equality
comparisons and predicate invocations do not contribute coverage, even when
the pattern expression is constant.

### Required and Residual Domains

Every advertised state is required, and covering every required state is
sufficient for exhaustiveness. `has_residual_states` does not change that rule.
Instead, it says whether runtime states may remain after the advertised
states have been covered. Those residual states participate in usefulness
even though they are not required for exhaustiveness.

An advertised domain can also be narrower than the return type of its
discriminator. Exhaustiveness is checked against the advertised states, not
every value of that return type. [Integration Experience] illustrates this
distinction with Clang's `DeclContext`.

For example, `expected<T, E>` advertises its value and error states and sets
`has_residual_states` to `false`. After both states have been covered, there is
nothing left for a wildcard to match:

```cpp
void match_expected(std::expected<int, std::string> result) {
  match (result) {
    case { int value } => use(value);
    case { std::string error } => report(error);
    case _ => ; // warning: redundant case
  }
}
```

`variant<Ts...>` also requires only its advertised alternatives for
exhaustiveness, but sets `has_residual_states` to `true` for
`valueless_by_exception`. A wildcard following every advertised alternative
therefore remains useful:

```cpp
void match_variant(std::variant<int, std::string> value) {
  match (value) {
    case { int i } => use(i);
    case { std::string s } => use(s);
    case _ => ; // may cover a residual state
  }
}
```

Both selections would remain exhaustive without their wildcard. The difference
is that only the `expected` wildcard is redundant and should produce a warning.

The valueless state has no projection, but can be handled with a whole-subject
case:

```cpp
match (value) {
  case auto&& whole if (whole.valueless_by_exception()) => recover();
  case { auto&& alternative } => use(alternative);
}
```

`std::visit` instead throws `std::bad_variant_access` for a valueless `variant`.

More generally:

- `bool` requires `true` and `false`.
- integer types require their full value domain.
- an enum requires each distinct declared enumerator value, regardless of
  attributes on the enumerators. Other legal values in its underlying range
  are residual unless explicit constants cover them.
- `variant` requires each advertised index; valueless-by-exception is residual.
- exhaustive closed traits such as `optional` and `expected` require every
  advertised state and have no residual state.
- an open alternative type requires a top-level wildcard; typed projections cannot prove
  coverage of its open domain.

The presence of `has_value` does not close an open domain. The open protocol
does not by itself establish overlapping coverage between `try_cast<T>` and
`try_init<T>`.

For an enum whose enumerators cover its full legal range, a trailing wildcard
is redundant. Otherwise it remains useful for unnamed values even after every
enumerator is covered.

Aliases denote the same value and therefore have the same coverage:

```cpp
enum class state : bool {
  value = false, ok = false,
  error = true, err = true,
};

match (state_value) {
  case state::value => handle_value();
  case state::error => handle_error();
  case state::err => handle_err(); // warning: redundant
}
```

The first two cases are exhaustive because the enum's full value range is
`false` and `true`. Replacing `error` with `err` has the same coverage.

The same applies to a specialization whose discriminator exposes these names.
Both `.error` and `.err` select state 1, so `{ .err }` makes a later
`{ .error }` case redundant. [Named State Values] describes how a provider
exposes such aliases.

Diagnostics should give examples of missing patterns:

```text
false
{ string }
{ false }
{}
[{ int }, false]
```

The diagnostic says "example" because more than one value may be missing.

## Dependence and Case Instantiation

### Dependent Case Matching

A dependent match selection can contain a case whose pattern is viable in one
specialization and not another. In a non-dependent match, the corresponding
non-viable case is an error:

```cpp
match (42) {
  case int i         => ;
  case std::string s => ; // error: not viable
}
```

The same cases are permitted when the current subject is dependent:

```cpp
[](auto value) {
  match (value) {
    case int i         => ;
    case std::string s => ;
  }
}(42);
```

The `std::string` case can match another specialization of the lambda's call
operator, so it is permitted in the definition and omitted for the `int`
specialization. Calling the lambda with `42` does not change the context in
which its body was written.

The same rule applies recursively after alternative projection:

```cpp
template <class V>
int classify_variant(V value) {
  return match (value) {
    case { int }         => 0;
    case { std::string } => 1;
    case { char }        => 2;
  };
}
```

For `variant<int, std::string>`, the `char` case is not instantiated. It remains
potentially viable because another specialization could contain `char`. The
same case on a non-dependent `variant<int, std::string>` is ill-formed because
its pattern is not viable.

Reference binding can also make a pattern viable only in some
specializations:

```cpp
template <class T>
int classify(variant<T> value) {
  return match (std::move(value)) {
    case { T& reference } => 1;
    case _                => 2;
  };
}
```

For a `variant<T>`, projecting from `std::move(value)` produces
`T&&`. The `T&` declaration is not viable, so its case is omitted for that
specialization and the wildcard is selected.

This does not make a `T&` pattern generally non-viable for an rvalue
alternative type. In C++26, `optional<T&>` is valid and dereferencing it
produces `T&` even when the `optional` itself is an rvalue:

```cpp
template <class T>
int classify(optional<T> value) {
  return match (std::move(value)) {
    case { T& reference } => 1;
    case _                => 2;
  };
}

int value = 42;
classify(optional<int>{42});     // 2
classify(optional<int&>{value}); // 1
```

This permissiveness is specific to dependent matching. In the corresponding
non-dependent match on an rvalue `optional<int>`, `{ int& }` cannot match any
projectable state and is diagnosed even when a later wildcard is present.

By contrast, if the pattern is viable but its selected initialization is
invalid, the specialization is ill-formed:

```cpp
struct Job {
  Job() = default;
  Job(Job&&) = default;
  Job(const Job&) = delete;
};

void process(auto&& value) {
  match (std::forward<decltype(value)>(value)) {
    case Job job => execute(std::move(job));
    case _      => report_unsupported();
  }
}

Job job;
process(Job{}); // moves
process(job);   // error: selected Job initialization requires a copy
```

Silently choosing the wildcard case in the second call would turn an ownership
error into different program behavior.

Some dependent patterns are nevertheless provably non-viable. A built-in
array has a fixed, non-customizable decomposition arity:

```cpp
template <class T>
int classify(T (&value)[2]) {
  return match (value) {
    case [T first, T second, T third] => 1;
    case _                            => 2;
  };
}
```

No substitution can make this three-element pattern match the two-element
array, so the program is ill-formed. By contrast, `{ char }` is potentially
viable for a dependent `variant<T>` because `T` can be `char`.

Exhaustiveness is checked for each concrete specialization:

```cpp
constexpr size_t arity(auto value) {
  return match (value) {
    case auto&& [...elements] => sizeof...(elements);
  };
}

static_assert(arity(tuple(1, 2)) == 2);
// arity(0); // error: the instantiated match is not exhaustive
```

### Case-Local Instantiation

A placeholder declaration pattern introduces a template region for the
case's pattern, guard, and handler. This includes direct declarations such as
`case auto whole`, structured bindings such as `case auto& [x, y]`, and nested
declarations such as `case [auto x, auto y]` and `case { auto x }`. Omitting a
name or adding a selector does not change this rule.

The region is dependent even when the current subject has a known type.
Placeholder deduction uses its normal rules in each required specialization.
A direct declaration still deduces from its current subject, rather than
projecting an alternative. Earlier cases affect which specializations are
needed, but do not change whether the case is generic.
[Placeholder Declarations] discusses this choice.

Matching requirements that do not depend on placeholder deduction are still
checked when the case is written. For example, `[auto x, auto y, auto z]` is
ill-formed for a known `pair<int, int>` subject. Non-dependent names and
expressions follow the normal checking rules for templates.

A candidate fixes the alternative selections and, for or-patterns containing
declarations, the subpatterns used to check a source case. A direct
`auto x` on a known `int` subject has one candidate, while `{ auto x }` on
`variant<int, string>` has separate candidates for its two projections.
Rejecting an incompatible projection does not reject the source case if
another selected projection is viable, as described in [Alternative Pattern].

In a dependent match selection, the preamble is instantiated once for the
enclosing specialization, before any viable source case is instantiated
for alternative projections. It is not duplicated for each such case
instantiation.

When needed, the guard and handler are instantiated with the pattern's
bindings. Result deduction, `decltype`, constraints, local statics,
diagnostics, and structured-binding packs are handled separately in each case
instantiation.

An earlier case can determine which later case instantiations are needed:

```cpp
variant<int, string, vector<int>> value;

auto result = match (value) {
  case { int integer } => integer;
  case { auto&& data } => static_cast<int>(data.size());
};
```

The second handler is instantiated for `string` and `vector<int>`, not for
`int`. This gives us the useful instantiation behavior of an overloaded visitor
without turning the cases into an overload set.

The same rule applies to a direct placeholder on a known subject:

```cpp
match (42) {
  case int i  => ;
  case auto x => ; // warning: redundant case
}
```

No specialization of the second case is needed. If it were needed, `x` would
be deduced as `int`. Unlike the non-viable `std::string` case in
[Dependent Case Matching], this is a generic case whose specialization is
omitted because it is covered. Its dependent checks and handler are not
instantiated.

Coverage is cumulative. Several refutable patterns can together make a later
case instantiation useless:

```cpp
variant<bool, string> value;

auto result = match (value) {
  case { true }        => 1;
  case { false }       => 0;
  case { auto&& data } => static_cast<int>(data.size());
};
```

The third handler is instantiated for `string`, but not for `bool`. The first
two patterns together cover the `bool` alternative.

We also check coverage before specializing a candidate's pattern, since
specialization itself can be ill-formed.

A *candidate domain* is a conservative upper bound on the values represented
by one potential case instantiation before its pattern is specialized. It
records the alternative state and structural path that identify the candidate,
while treating pattern constraints not needed to identify it as wildcards. It
is not necessarily a type. Candidate domains distinguish repeated alternatives
of the same type, empty states, and paths through products and nested
alternatives.

If the preceding unguarded patterns cover the entire candidate domain, its
pattern is not specialized, and its guard and handler are not instantiated.
Otherwise, the pattern is specialized and then checked for usefulness before
its guard and handler are instantiated. A case instantiation that is not
useful does not instantiate its guard or handler.

If usefulness cannot be determined, the guard and handler are instantiated.

## Match Evaluation

### Subject and Lifetime

- Each subject expression is evaluated exactly once.
- Multiple subject expressions are indeterminately sequenced, as for function
  arguments. Their evaluation order is unspecified.
- An lvalue subject continues to denote the original object.
- A prvalue subject is materialized in hidden storage.
- The subject is passed to a projection operation with its original value
  category. The projection operation determines the category of its result.
- In a match selection expression or match test expression, the hidden subject
  survives through the containing full-expression. In a match statement it
  survives through the statement.
- In an `if` pattern condition, the hidden subject survives through the entire
  `if` statement, including the `else` path.
- In a `while` or traditional `for` pattern condition, it survives through the
  current condition evaluation and iteration, including the `for` iteration
  expression. It is destroyed before the next condition evaluation.

Objects declared by a match test expression are destroyed at the end of the
containing full-expression.

Objects declared by pattern conditions remain alive through the successful
controlled statement and any `for` iteration expression. If a later `&&`
operand fails, those objects are destroyed before entering `else` or leaving
the loop. This does not shorten the hidden subjects' lifetimes. Their names
have the scope described in [Pattern Conditions].

A match case does not introduce a function-return boundary. A selected
reference result is diagnosed according to how the complete match selection
expression is used.

### Case Selection and Initialization

Match cases have source-order priority. The selected case is the first one whose
complete pattern matches and whose guard, if present, evaluates to `true`.

Once a case's pattern matches:

1. Named declarations initialize in source order.
2. The guard *init-statement* and *condition* are evaluated.
3. On success, the handler is evaluated.
4. On guard failure, case-local declarations are destroyed and matching
   continues with later cases.

Delaying declaration initialization until the complete pattern matches
prevents an early by-value declaration from moving out of the subject before a
later nested pattern succeeds:

```cpp
match (std::move(subject)) {
  case [Widget value, 0] => use(value);
  case _                 => fallback();
}
```

If the second component is not zero, `value` is not initialized.

A failed guard does not undo side effects. A named declaration pattern in a
guarded match-selection case is ill-formed if its initialization invokes a
non-trivial move constructor. Without this restriction, a failed guard could
leave the subject in a moved-from state before a later case is tested:

```cpp
match (std::move(value)) {
  case Widget owned if (owned.satisfies()) => use(std::move(owned)); // error
}
```

To test the guard before moving from the subject, bind a reference:

```cpp
match (std::move(value)) {
  case Widget&& candidate if (candidate.satisfies()) =>
      use(Widget(std::move(candidate)));
}
```

Copies, reference bindings, scalar initialization, and trivial moves remain
valid in guarded cases. Non-trivial moves remain valid in
unguarded cases, where successful pattern selection cannot continue to a later
case. An omitted-name declaration pattern has no initialization and is
therefore not subject to the guarded-move restriction.

### Matching Operation Order and Reuse

Within a pattern, the relative order of matching operations is unspecified
except where the pattern imposes an order. For example, in the decomposition
pattern `[1, 2]`, it is unspecified whether `1` or `2` is matched first. For an
alternative pattern, its state or cast result is tested before projection.

Matching operations needed only by later cases are not evaluated until earlier
cases have been ruled out. Results already obtained while testing an earlier
case may be reused after guard evaluation.

For a tuple-like `item`:

```cpp
return match (item) {
  case _ if (cond) => 0;
  case [0] => 1;
  case _ => 0;
};
```

If `cond` is `true`, the first case returns `0` without calling the
getter, even if it would throw. Otherwise, `get<0>()` is needed to test `[0]`.

The following matching operations can be shared:

- closed alternative discriminators and selected projections;
- tuple-like `get<I>`;
- open alternative calls, Boolean tests, and successful projections;
- runtime-checked polymorphic casts and their adjusted pointers;
- built-in comparisons used by value patterns that require no user-defined
  conversion.

Predicate invocations and value comparisons that call a user-defined operator
or conversion function are not shareable. Each source occurrence is evaluated
separately when needed.

Two occurrences are equivalent when they apply the same operation, with the
same state or type arguments, to the same subject or projection result. An
implementation can evaluate them separately or share a saved result.

As with copy elision in [class.copy.elision], reuse is permitted even when
omitting an evaluation changes observable side effects. A source occurrence
whose result is not shared is evaluated at most once. The number of evaluations
is unspecified within these bounds.

User-provided matching operations can have side effects, but must remain valid
when each source occurrence is evaluated separately. An evaluation cannot
consume state needed by a later occurrence.

A saved result remains alive through its last use. This does not extend the
lifetime of an object to which the result refers.

Distinct built-in value comparisons on one subject can be combined into one
multiway test, provided this respects the ordering and reuse rules above.

For example:

```cpp
match (item) {
  case [1] if (guard()) => one();
  case [2] => two();
  case _ => other();
}
```

If `get<0>()` returns an `int` by value, an implementation can save the result
for both patterns and use a `switch`. When the saved value is `1` and the guard
fails, the switch calls `other()`, even if the guard modifies `item`.

If the getter instead returns an `int&`, saving the reference does not save
the integer's value. The comparison with `2` after a failed guard reads its
value at that point. A `switch` must preserve this behavior. The as-if rule
still permits reordering when it preserves observable behavior.

### Unmatched Residual Execution

Exhaustiveness normally rules out unmatched required states. We still need a
rule for residual states:

- an unmatched void-yielding match falls through;
- an unmatched non-void match terminates;
- an unmatched execution cannot succeed during constant evaluation.

This handles `variant::valueless_by_exception()` without requiring a
projection for that rare state.

### `match constexpr`

`match constexpr` requires the operations and guards used to select a case to
be constant expressions. Like `if constexpr`, it discards the unselected
handlers. It does not make an invalid pattern into a failed match.

```cpp
template <Format format>
auto parse(std::string_view input) {
  return match constexpr (format) {
    case Format::text   => parse_text(input);
    case Format::binary => parse_binary(input);
    case _ => static_assert(false, "unsupported format");
  };
}
```

`match constexpr` can also select an alternative:

```cpp
struct IPv4 { unsigned char octets[4]; };
struct IPv6 { unsigned short segments[8]; };
using Address = std::variant<IPv4, IPv6>;

constexpr Address v4 = IPv4{{127, 0, 0, 1}};
constexpr Address v6 = IPv6{{0, 0, 0, 0, 0, 0, 0, 1}};

template <const Address& address>
constexpr auto concrete_address() {
  return match constexpr (address) {
    case { const IPv4& value } => value;
    case { const IPv6& value } => value;
  };
}

constexpr auto loopback4 = concrete_address<v4>();
constexpr auto loopback6 = concrete_address<v6>();
```

`concrete_address<v4>()` returns an `IPv4`, while `concrete_address<v6>()`
returns an `IPv6`. Only the selected handler participates in result-type
deduction. A `match` without `constexpr` would require both handlers to deduce
the same result type.

The selection is similar to an `if constexpr` on the discriminator, with the
projection and binding in the selected branch:

```cpp
if constexpr (address.index() == 0) {
  const IPv4& value = std::get<0>(address);
  return value;
} else {
  const IPv6& value = std::get<1>(address);
  return value;
}
```

# Design Decisions and Alternatives Considered

This section explains the choices behind the rules in the preceding sections
and discusses alternatives to those choices.

## Match Selection Syntax

### Declaration Preamble

Cases often need names that are useful only within that match selection.
Without a preamble, we have to repeat those declarations or put them in a
wider scope. Enumerator imports are the most direct example:

```cpp
match (token.kind()) {
  using enum token_kind;
  using result_type = parse_result;
  static_assert(sizeof(result_type) <= 2 * sizeof(void*));

  case identifier => result_type::identifier();
  case number     => result_type::number();
  case _          => result_type::invalid();
}
```

We allow namespace aliases, type aliases, using declarations, using directives,
and `static_assert`. These affect compile-time interpretation and require no
runtime execution when control enters the match selection. The preamble gives
them the narrowest useful scope while making the names available to every
guard and handler.

All preamble declarations come before the cases. Allowing declarations between
cases would make visibility depend on case order even though control does not
flow from one case to the next. Putting them first gives every case the same
environment and leaves case order relevant only to matching.

We do not allow object declarations in the preamble. If we did, we would have
to say whether initialization happens before or after subject evaluation,
whether it happens when no case can match, and how the object's lifetime
interacts with a selected handler or an escaping statement:

```cpp {.not_proposed}
match (value) {
  Widget helper = make_helper(); // not a preamble declaration
  case P => use(helper);
}
```

Such state can already be declared in the enclosing block. Excluding object
declarations also avoids a second init-statement mechanism with different
control-flow rules.

We also leave `consteval` blocks out of this proposal. They permit much more
than introducing names or checking an invariant, and we do not yet have a
match-specific use that justifies importing their statement and scope rules.

### Statement and Expression Forms

R5 used one postfix expression form. Even when its result was discarded, that
form still performed result deduction, diagnosed unused handler values, and
required a semicolon after a braced construct:

```cpp {.not_proposed}
value match {
  case 0 => zero();
  case _ => other();
};
```

This proposal instead lets the surrounding context determine the form. In a
direct statement context it is a match selection statement. The right operand
of each `=>` is a normal statement and the closing brace needs no semicolon:

```cpp
match (value) {
  case 0 => zero();
  case _ => other();
}
```

In an expression-only context it is a match selection expression with normal
result-type deduction:

```cpp
int result = match (value) {
  case 0 => 1;
  case _ => 2;
};
```

A match selection statement can use handlers with unrelated expression types
without deducing a common result. The cost is that context determines whether
the same prefix begins a statement or an expression.
[Contextual Parsing of `match`] describes that distinction and how we preserve
existing declarations and calls named `match`.

The corresponding match test expression is `match(E1, E2, case P)`. It uses
the same subject and pattern rules as a match selection and does not introduce
a separate `is` expression.

### Why not `switch`?

This paper proposes using `match` as a contextual keyword for pattern matching.
Some other languages however, C# and Java in particular, extended their existing
"traditional" `switch` with pattern matching capabilities rather than
introducing a new construct such as `match`. So why don't we do the same?

Let's start with a couple of surface-level reasons:

> **Boolean single pattern match syntax**: For the `match($S$, case $P$)` form
> proposed in this paper, Java reuses its existing `instanceof`{.java} and C#
> reuses its existing `is`{.csharp} operator. We don't have anything similar
> in C++ to reuse. `match` serves dual-purpose as proposed in this paper, and
> reads fairly well. I believe this direction is better than (1) coming up with
> a new word for the test or (2) using `switch` with dual-purpose,
> as `switch($S$, case $P$)` is reads awkwardly at best.

> **`match` enables reclaiming `break`**: As proposed, within `match`, the use of
> `break` and `continue` both apply to the applicable surrounding construct
> (e.g. `for`). This is a nice improvement over extending `switch`, where one
> may write code such as `case State::Stop => break;` inside of a `for` loop.
> If `switch` were extended for pattern matching instead, `break` would/should
> likely break out of the `switch`, while `continue` would continue to apply to
> the applicable surrounding construct.

For the `switch` expression and statement, we will explore extending
the `switch (x)` syntax. This is the path that C# and Java both took.

::: note
While options such as `switch [x]` (using brackets, as proposed in [@P2940R0])
and `switch {x}` (using braces) are more straightforward, the foreignness of
the syntax I believe make them worse options than `match (x)`.
:::

**Subject handling**: Given `switch ($subject$)`, if the value of *subject* is
of class type, it goes through contextual implicit conversion to an integral or
enumeration type, followed by any integral promotions ([stmt.switch]/2),
regardless of `case` labels. If *subject* is an lvalue, the conversion may
produce a temporary, and the `switch` would operate on the temporary instead of
the original object. Alternatively, if *subject* is a temporary, the lifetime of
the temporary ends at the end of the full-expression, before `switch` executes.

For pattern matching, ideally we want to match the subject **directly** rather
than having it go through any implicit conversions, and also keep the lifetime
of the subject maintained until the end of the statement (since we may create
references into it with patterns).

Java does not perform any conversion or promotion on the subject. C# does
perform conversions on the subject, but only considers user-defined conversions.
This can be disabled by casting the subject to `object`{.csharp}. Neither
language has the lifetime concerns C++ does.

A Java-like approach is simply not possible due to existing `switch` semantics.
A C#-like approach would be to "always convert/promote the subject if
possible, and leave it alone otherwise". This does not seem all that feasible
nor attractive, since C++ `switch` considers standard conversions as well.
This would mean switching on a `char`, and matching with `case auto x` would
bind against a converted `int`, rather than `char`. This seems bad enough to
stop here. My conclusion from this is that supporting `case $expression$:` and
`case $pattern$:` (both colons) is infeasible.

Let's continue, but with a design that uses `case $pattern$ =>` (arrow).
Like Java, mixing would not be allowed.

The viable strategy may be to **defer** adding the implicit conversions and
promotions as well as temporary cleanup to the *subject* AST node until either
a `case $expression$:` is encountered or the `switch` ends without encountering
any cases (i.e. `switch ($subject$) {}` still performs the conversion).

::: note
Determining the flavor of `switch` by looking ahead to find the `:` or `=>`
would require arbitrary lookahead. Traditional `switch` holds an unstructured
*statement* with `case` labels inside it, while the pattern matching version
allows a *preamble* where an arbitrary number of `using` declarations
(for example) can appear before the first `case`.
:::

After seeing `switch ($subject$) {`, an implementation would try to parse it
as a pattern matching `switch`. Once it encounters anything that does not fit,
it would continue to parse the rest as a regular *compound statement*.
This strategy could enable a version of `switch` with `case $pattern$ =>` to
not convert/promote the subject, and keep the subject alive until the end of
the statement.

While this seems likely feasible technically, this also seems like quite
a large **semantic difference** that hinges on `:` or `=>` inside of `switch`.

**Multiple subjects**: `switch (a, b)` currently contains a comma expression and
switches on `b`. Thus, matching on multiple subjects proposed as `match (a, b)`
would need to be spelled something else. Perhaps something like
`switch ({a, b})`, which is certainly not a blocker. Minor concern for how often
folks will intuitively reach for `switch (a, b)` and be surprised.

**Case labels**: Given `case $expression$:` and `case $pattern$ =>` both inside
a `switch`, upon encountering `case`, we don't actually know whether to parse
what comes next as an *expression* or a *pattern*. While *expression* is
generally allowed in a *pattern*, there are some differences.

Some examples are:

1. `case _:` refers to an existing `_` vs `case _ =>` which is a wildcard
   pattern.
2. `case 0 || 1:` is a logical-or expression vs `case 0 || 1 =>` which is
   an or-pattern that matches `0` or `1`.
3. `case T (&x)[2]:` is an expression that casts `&x` to `T` and indexes into
   it with `2` vs `case T (&x)[2] =>` is a declaration of a reference to array.

There are a couple of approaches to resolve these issues:

a. lookahead upon encountering `case` to find `:` or `=>` to determine which
   syntax to parse, or
b. modify the pattern grammar such that **all** expressions are **always**
   expressions.

The most challenging alternative pattern grammar to find I believe is (2).
For (1), we could use `default =>` at the top-level and keep `case _ =>`
referring to an existing `_`. For (3), we could restrict to `case type x` form
of declaration, and require `using A = T [2];` for `case A& x` to mean
a reference to an array.

For (2), Java only supports or-pattern at the top-level using `case A, B ->`
syntax, and C# uses `or` which is a different token from `||`. We don't have
the luxury of C#, and while restricting or-patterns to top-level is feasible,
it's rather restrictive. Rust for example started out only supporting top-level
or-pattern, but ended up adding support for general or-pattern later.

**Conclusion**: While I believe that a dual-mode `switch` is feasible,
I'm not convinced that it is less complex than a contextual `match` keyword.
Implementation and semantic complexity aside, `switch` still does not offer
a satisfying spelling for the boolean single pattern syntax, and being able to
use `break` naturally is a plus for `match`.

In the end, this paper still pursues the direction of a contextual `match`.

## Handler and Case Syntax

### Statement Handlers

A match selection statement can use the existing *statement* grammar directly
for its handlers:

```cpp
match (value) {
  case 0 => {
    first();
    second();
  }
  case 1 => if (ready()) proceed(); else wait();
  case _ => return;
}
```

This avoids a growing list of special handler forms. Declarations, compound
statements, control statements, and `static_assert` all work without involving
result-type deduction. Match selection expressions still use their narrower,
result-producing handler grammar.

An alternative is to distinguish the two forms with `:`:

```cpp
match (value) {
  case 0: {
    first();
    second();
  }
  case 1: return;
  default: ;
}
```

That spelling makes the statement grammar visible and resembles `switch`,
Python, and Swift. It also avoids using `=>` for two grammatically different
operands.

We nevertheless propose `=> statement`. A colon in C++ strongly suggests
`switch` semantics: fallthrough, stacked labels, and a construct targeted by
`break`. A match case has none of those properties. Cases never fall through,
or-patterns replace stacked labels, and an unlabelled `break` in a handler
continues to target an enclosing loop or `switch`. The colon also becomes
visually dense next to alternative selectors:

```cpp
case { .value: int value }: consume(value);
```

Using `=>` marks a non-fallthrough match case in both statement and expression
forms. It also lets a case be moved between the two forms without changing its
separator. The tradeoff is that the grammar to the right of the same token
depends on whether the enclosing match selection is a statement or an
expression. That dependence already exists for the match selection itself
and is explicit in [Pattern Matching Constructs].

The control-flow rules are described in [Handlers and Result Types].

### Non-Returning Expression Handlers

A non-returning case in a match selection expression should not participate in
result-type deduction:

```cpp
return match (status) -> int {
  case fatal => not return std::terminate();
  case _     => 42;
};
```

`not return` is a handler action, parallel to `return expression`. In the
grammar it is spelled `! return expression`, following the `if ! consteval`
precedent established by [@P1938R3]. Its evaluation rules are described in
[Handlers and Result Types].

The action follows `=>` because it describes only the selected handler. An
attribute before `case` would appear to describe the whole match case,
including a pattern or guard that can fail. `[[noreturn]]` would additionally
make an essential type-system property look like an ignorable attribute.

An exception-enabled workaround is `throw (std::terminate(), 0)`: the throw
expression contributes no result type, while the comma expression supplies an
otherwise unreachable operand. This is both obscure and unavailable under
`-fno-exceptions`. The general diverging-expression model in [@P3549R0] is the
better solution. `not return` is deliberately provisional and should be
removed if that proposal is adopted for C++29.

### Case Introducers

R5 allowed a pattern to begin a case directly. We now require `case`. It gives
the parser a reliable recovery point and makes empty and statement handlers
easier to parse. It also leaves more room to extend the pattern grammar later.

The introducer separates attributes on a match case from attributes on a
declaration pattern:

```cpp
[[likely]] case [[maybe_unused]] int value => use(value);
```

It also makes the beginning of each case easy to find in a larger selection.
The same `case P` form appears in match selections, match test expressions,
and pattern conditions.

The introducer also helps distinguish a match selection from a normal
declaration such as `match (value) { 0 };`. [Contextual Parsing of `match`]
discusses this ambiguity and the corresponding codebase audit.

### The `=>` Separator

[@P2971R2] proposes an implication operator using the same token. If that work
is adopted, `=>` should remain the case separator in the syntactically delimited
match-case context. An implication expression can still be used as a pattern by
parenthesizing it:

```cpp
match (value) {
  case condition => consequence => handler();
  case (condition => consequence) => matched_implication();
}
```

The first line parses as a pattern `condition` followed by an implication
expression handler. This follows the general rule that a rare expression which
conflicts with the pattern boundary can be parenthesized. `->`, `:`, and a new
token such as `~>` were considered, but do not offer a compelling improvement:
`->` has the same issue, `:` is already heavily used by alternative names and
labels, and a new token would be unfamiliar.

## Wildcard and Value Patterns

### `_` as the Wildcard

This paper uses `_` as the wildcard spelling. This follows [@P2392R2] and the
broad language precedent in Python, Rust, Scala, Swift, C#, Erlang, Prolog,
Haskell, OCaml, and others. [@P1371R3] used `__`, following [@P1110R0], while
[@P1469R0] proposed restricting `_` as an identifier in structured bindings.

The wildcard remains distinct from a C++26 placeholder variable:

```cpp
match (value) {
  case _      => ignore_without_initialization();
  case auto _ => initialize_an_unnamed_object();
}
```

The special interpretation means that a bare `_` cannot refer to an outer
variable in pattern position:

```cpp
int _ = 42;

match (value) {
  case _ => always_matches();
}
```

We can still perform that comparison through a guard:

```cpp
match (value) {
  case auto&& current if (current == _) => equal_to_outer_underscore();
  case _ => different();
}
```

I believe this is a small cost for using the wildcard spelling that everyone
expects.

### Expressions as Patterns

Without expression patterns, the facility could not replace even the simplest
`switch`. Restricting the syntax to literals would still exclude named
constants and enumerators:

```cpp
enum class color { red, green, blue };
constexpr int protocol_version = 7;

match (value) {
  case color::red        => handle_red();
  case protocol_version  => handle_current_version();
  case _                 => fallback();
}
```

Once literals, unqualified names, qualified names, and constant expressions
are allowed, we have to distinguish an expression that refers to an existing
name from a declaration that introduces a new one. This paper does not make a
bare identifier introduce a name. Expressions and declarations keep their
normal C++ meaning.

Expression patterns also provide a constrained predicate facility. Advertised
states and structural arithmetic or enumeration values are handled first. For
other values, we try `$E$ == $S$` before invoking the pattern. This ordering
matters because generic call operators are frequently unconstrained: an invocation
expression can appear well-formed even when instantiating its body would fail.
It also ensures that adding callability to an equality-comparable value does not
change the meaning of existing patterns.

Both operations are meaningful for a few types. For example,
`reference_wrapper<F>` can compare with `F` and invoke `F`. Such a pattern uses
equality. A lambda or a declaration pattern with a guard requests predicate
semantics unambiguously.

## Parentheses and Or-pattern Syntax

Functional casts provide an expression spelling when the leading tokens would
otherwise select pattern grammar, as described in [Wildcard Pattern],
[Parenthesized Pattern], and [Decomposition Pattern]:

```cpp
case (north or south)         // parenthesized or-pattern
case (_)                      // parenthesized wildcard pattern
case ([int x, int y])         // parenthesized decomposition pattern
case (Widget value)           // parenthesized declaration pattern

case int(value)               // functional-cast expression pattern
case auto(value)              // placeholder functional-cast expression pattern
case auto(_ + 1)              // expression using an outer `_`
case auto((value)++)          // postfix expression pattern
case auto((int)value)         // C-style cast expression pattern
case auto([] { return 1; }()) // lambda-call expression pattern
case auto(({ int x = 1; x; })) // GNU statement-expression pattern
```

General grouping lets a macro or future pattern abstraction wrap an arbitrary
pattern without knowing its outer grammar:

```cpp
#define GROUP_PATTERN(...) (__VA_ARGS__)

match (value) {
  case GROUP_PATTERN(0 or 1) => small();
  case GROUP_PATTERN([int x, int y]) => pair(x, y);
  case GROUP_PATTERN(_) => fallback();
}
```

These explicit expression spellings preserve grouping of `(A or B)` while
still permitting logical-or, an outer `_`, and lambda invocations as
expression patterns.

The cross-language comparison in [Pattern Combinators] shows that recursively
composable or-patterns and general pattern grouping are both common. Grouping
becomes especially important when an or-pattern is combined with a
whole-value naming or another future pattern operator.

This paper uses `or`, rather than `|`, because bitwise-or expressions are
already common case values. LLVM and Chromium contain many cases
such as `case Read | Write`. Preserving that meaning gives a useful visual
distinction:

```cpp
case Read | Write  => combined_value();
case Read or Write => either_value();
```

### Pattern Combinators

General or-patterns are provided by Rust, Scala, Haskell as an extension, F#,
OCaml, Python, and C#. Swift and Java can group alternatives in a case but do
not provide the same recursively composable operation.

| Language | OR | AND | NOT | Grouping `(P)` |
|---|---|---|---|---|
| Swift | Limited | No | No | Yes |
| Rust | Yes, `P1 | P2` | No | No | Yes |
| Scala | Yes, `P1 | P2` | No | No | Yes |
| Haskell | Extension | No | No | Yes |
| F# | Yes, `P1 | P2` | Yes, `P1 & P2` | No | Yes |
| OCaml | Yes, `P1 | P2` | No | No | Yes |
| Python | Yes, `P1 | P2` | No | No | Yes |
| Java | Limited | No | No | No |
| C# | Yes, `P1 or P2` | Yes, `P1 and P2` | Yes | Yes |
| C++ (this paper) | Yes, `P1 or P2` | No | No | Yes |

## Declaration Patterns {#declaration-pattern-syntax}

R5 used `let` to introduce names. But "why does C++ need `let`?" was by far
the most common first question. C++ declarations already express copies,
moves, references, forwarding, constraints, and `decltype`. Those distinctions
matter when a pattern introduces a name.

Declaration patterns are more familiar:

```cpp
case const string& text
case auto&& value
case std::integral auto integer
```

This comes with more rules. We have to specify copying, moving, reference
binding, deleted constructors, explicit constructors, and conversions. I
believe that is better than introducing a second declaration language for C++.

### Declaration Syntax

The disambiguation in [Declaration Pattern] preserves familiar functional
casts such as `T(x)`, `T()`, `bool(x)`, and `auto(x)` without excluding
array-reference and function-pointer declarations. It reaches the same result
as the *nofun-type-id* direction in CWG issue 2228 for `(T())`, while still
allowing `(T value)` to group a declaration pattern.

A placeholder functional cast supplies an explicit escape where declaration
syntax would otherwise win:

```cpp
case R(*function)()        // declaration pattern
case auto(R(*function)())  // expression pattern
```

The `[[` ambiguity also occurs between attributes and nested structured
bindings. [Declaration Pattern] describes how it is resolved for patterns.

The distinction between a whole subject and its projected payload is discussed
in [Alternative Projection and Polymorphic Casts].

### Restricted Initialization

Match cases have source-order priority rather than overload ranking.
Allowing general implicit conversions would make this surprising:

```cpp
variant<int, double> value;

match (value) {
  case { int integer } => use(integer);
  case { double real } => use(real);
}
```

If arbitrary conversions were admitted, the `int` declaration could match a
`double` and make the second case redundant. This paper instead uses the
restricted type relationships in [Declaration Pattern] and lets usefulness
analysis diagnose domination among the conversions that remain.

Exception handlers provide precedent for using a restricted set of structural
type relationships in source-ordered selection rather than general implicit
conversion, as specified in [except.handle]/3:

```cpp
try {
  throw 42;
} catch (bool b) {
  // ...
} catch (int i) {
  // ...
}
```

Even though `bool b = 42;` would be well-formed, `catch (bool b)` does not
catch the `42`.

Exception handlers are not the specification model. Exception matching operates
on an exception object, has special rules for pointer-reference handlers,
requires public bases independently of context, and permits `std::nullptr_t`
to match pointer handlers. Those properties are not appropriate for a
declaration initialized from a subject for pattern matching.

In particular, permitting reference initialization when the referred-to and
subject types are not reference-compatible would make source order silently
replace overload ranking:

```cpp {.not_proposed}
match (short_value) {
  case const int& value   => use_integer(value);
  case const short& value => use_short(value);
}
```

The first case would match every `short` by binding to a converted `int`
temporary. The same issue is more surprising after alternative projection:

```cpp {.not_proposed}
variant<short, string> value;

match (value) {
  case { const int& converted }  => use(converted);
  case { const short& original } => use(original); // unreachable for short
  case { const string& text }    => use(text);
}
```

### Viability and Initialization

The distinction between viability and initialization follows normal
overload resolution:

```cpp
struct Job {
  Job(const Job&) = delete;
};

void select(int&);
void select(Job);
void select(...);

void examples(Job& job) {
  select(0);   // selects `select(...)`: `int&` is not viable
  select(job); // error: `select(Job)` is selected, but copying fails
}
```

A declaration pattern follows the same two stages. A reference that cannot
bind makes the pattern non-viable; a selected by-value declaration whose
copy is deleted is an error rather than a failed match.

### Copies and Moves

A named by-value declaration really copies or moves. Allowing only
reference declarations would simplify failed cases and permit more projection
reuse, but it would prevent a case from naturally consuming its subject.
`auto value` copies an lvalue and moves from an rvalue. `auto&& value` is the
forwarding spelling. In a guarded match-selection case, a named declaration
cannot invoke a non-trivial move constructor before testing the guard. Bind a
reference and move in the handler instead. An omitted-name declaration
pattern only checks whether that initialization would be well-formed.

## Decomposition and Forwarding

A structured-binding name is an lvalue expression, regardless of the value
category used to initialize the structured binding. Its special `decltype`
rule preserves the referenced type, but not that original value category.
Consequently, neither `decltype((x))` nor `std::forward_like<Tuple>(x)` is a
general forwarding spelling for a binding `x`:

```cpp
template <typename Tuple>
decltype(auto) naive_forward_binding(Tuple&& tuple) {
  auto&& [x] = std::forward<Tuple>(tuple);
  return std::forward_like<Tuple>(x);
}
```

For `std::tuple<int&>`, this produces `const int&` from a const lvalue tuple
and `int&&` from an rvalue tuple. Both should remain `int&`. The forwarding
rules in [Decomposition Pattern] provide this behavior directly, so users do
not need to reconstruct it from a structured-binding name.

## Placeholder Declarations

R6 illustrated alternative projection with a generic visitor passed to
`std::visit`. This revision defines a uniform dependence model for placeholder
declaration patterns.

An `optional<int>` has only one projectable state. We could treat its projected
placeholder declaration like a local declaration whose initializer has a
known type:

```cpp
void consume(std::optional<int>& source) {
  match (source) {
    case { auto value } => use(value);
    case {}             => ;
  }
}
```

Under that approach, `value` would be deduced as `int`, and the case would
remain non-dependent. Counting projectable states in `alternatives` would be
sufficient to determine this, without considering preceding cases.

The same argument could apply after earlier cases have covered some
alternatives:

```cpp
void consume(std::variant<int, std::string>& source) {
  match (source) {
    case { int i }      => use(i);
    case { auto value } => use(value);
  }
}
```

Only `string` remains for the second case, so we could argue that `value`
should be non-dependent here as well. Counting the advertised projectable
states would not give that answer. We would need usefulness analysis to
determine dependence.

We already use that analysis to determine which types instantiate the second
case, so this is feasible. However, removing the first case would then change
whether the second case is generic. Its name lookup and checking of discarded
statements would depend on a preceding case, even though its own pattern and
handler were unchanged.

A generic lambda provides a simpler model:

```cpp
[](auto value) { use(value); }(42);
```

Its call operator is a template even though it is immediately called with one
value of one known type. We follow that model for placeholder declaration
patterns. Their form introduces dependence, independently of the number of
projectable states or the coverage of earlier cases. Usefulness determines
which specializations are instantiated, not whether the definition is generic.

We also considered allowing local deduction for named projections, since a
named selector identifies one state. For `optional<int>`, these spellings
would then select the same payload but have different checking semantics:

```cpp
case { auto x }         => use(x); // generic
case { .value: auto x } => use(x); // non-generic under that approach
```

Adding the explicit selector could make dependent `requires` expressions or
discarded `if constexpr` branches ill-formed. We instead keep projected
placeholders generic. Selectors narrow the states considered without changing
the checking model.

Keeping direct placeholders non-generic would similarly give `auto value` and
`{ auto value }` different checking rules. Adding an `optional` wrapper could
require changing a member template call from `value.get<int>()` to
`value.template get<int>()`. We instead make all placeholder declaration
patterns generic, including direct structured bindings.

We also considered checking a direct generic case eagerly when its subject
type is known, even if an earlier case covers it. This would give direct and
projected placeholders different instantiation requirements. We instead apply
the same usefulness rule to both, as described in [Case-Local Instantiation].

## Alternative Projection and Polymorphic Casts

A declaration pattern should have one meaning. Given
`variant<int, string> value`, `auto&& selected` cannot simultaneously name
the variant and whichever alternative is active. This proposal makes the
projection visible:

```cpp
match (value) {
  case auto&& whole       => consume(whole);
  case { auto&& payload } => consume(payload);
}
```

The first case makes the second unreachable. Braces, not the declaration's
spelling, request alternative projection.

The same distinction applies recursively. `[int x, int y]` decomposes its
current subject; `{ [int x, int y] }` first selects an alternative and then
decomposes its payload. This keeps every nested pattern independent of how its
subject was obtained.

R5's `? P` combined a nullable test and dereference. This proposal replaces it
with `{ P }` and `{}`, using the same alternative model as `variant` and
`expected`.
R5's unbraced `T: P` becomes `{ T: P }`. The braces perform alternative
selection, `T` selects an exactly advertised type, and `P` matches the
projection. Variant's `.index<I>` selects a particular state when several
alternatives have the same type.

Braces are required for open alternative types such as `any` as well. Otherwise,
a normal-looking `int value` could silently perform a type-erased runtime
operation. Polymorphic classes are different: a derived object is the same
object denoted by the base reference, not a separately stored payload.

We considered making selected states transparent to value patterns. That
would make this exhaustive:

```cpp
match (optional_bool) {
  case true         => yes();
  case false        => no();
  case std::nullopt => empty();
}
```

This does not generalize to every alternative type. It works for `optional`,
but pointer equality compares addresses rather than pointees, and an
`expected` error would require a transformation between `unexpected<E>` and
`E`. The explicit form remains `{ true }` and `{ false }`.

We also considered one implicit `as` operation for testing, conversion, and
name introduction. The conversion problem is the same as described in
[Restricted Initialization].

### Polymorphic Cast Syntax

We considered requiring braces for runtime polymorphic casts:

```cpp
match (shape) {
  case { Circle& circle } => draw(circle);
  case _                  => draw_unknown(shape);
}
```

The argument for braces is straightforward:

- a bare declaration would always match statically;
- braces would visibly mark every runtime operation, including `variant`,
  `any`, and polymorphic casts; and
- a representation changed from a class hierarchy to a closed alternative type
  could preserve more match case syntax.

It also suggested a concise recursive selector such as
`{ Circle: auto&& [x, y] }`, combining a polymorphic cast and decomposition.

The object reached by a successful polymorphic cast is not a value stored
inside its source object. The adjusted reference still denotes a subobject of
the same most-derived object. Declaration-shaped runtime polymorphic casts are
also familiar from other languages.

`variant` provides the generic payload projection described in
[Closed Alternative Types]. There is no way to give that projection the unknown
most-derived type of an open class hierarchy.

In the code we looked at, a successful cast was normally followed by member
access or function calls. Immediately decomposing the derived object was rare,
and often would not work because the class has base classes or private state.

Braces would make some migrations between a hierarchy and a `variant` easier.
We found little evidence for such migrations, and they generally require other
ownership and API changes anyway.

Without braces, there is no direct form that combines a polymorphic cast
with a nested pattern. The resulting object has to be named and then
inspected in the handler. We did not find enough examples of this to justify
putting braces on every polymorphic case.

The generic example in [Polymorphic Class Matching] illustrates a drawback:
a small type change introduces a runtime cast.

A generic use of `typeid` also changes from static to dynamic behavior based
on its instantiated operand type. `typeid(expression)` observes the dynamic
type only when the expression is a glvalue of polymorphic class type:

```cpp
const std::type_info& get_type_info(auto& value) { return typeid(value); }

int integer;
Circle another_circle;
get_type_info(integer);                              // static type `int`
get_type_info(static_cast<Shape&>(another_circle));  // dynamic type `Circle`
```

We think the direct object syntax is worth that cost. Compiler diagnostics and
AST dumps should still make the runtime cast visible.

### Pointer Subjects

Applying runtime polymorphic matching to pointer declarations would make null
pointers difficult to interpret. Consider a generic pointer match:

```cpp
template <class T>
int classify(T* pointer) {
  return match (pointer) {
    case int* value    => value ? 1 : 2;
    case double* value => value ? 3 : 4;
    case _             => 5;
  };
}
```

This is static dispatch on `T`. `classify<int>(nullptr)` should select the
`int*` case and initialize `value` with a null pointer.

Now what should `Circle*` mean when the subject is a `Shape*`?
`dynamic_cast<Circle*>(pointer)` returns null when the object is not a `Circle`,
but it also returns null when `pointer` is null. If that is a successful match,
we enter a `Circle*` case with a null pointer. If it is a failed match, an exact
`Shape*` declaration and a runtime-checked `Circle*` declaration behave
differently for null despite looking the same. In a template, the same pattern
could also change from static type selection to a nullable runtime test as `T`
changes.

We therefore do not perform runtime polymorphic casts from one pointer type to
another. Pointer declarations admit the restricted static pointer relationships
in [Declaration Pattern], but no runtime downcast. To test the
pointee's runtime type, first match the non-null state and then match the
resulting object:

```cpp
void draw_shape(Shape* shape) {
  match (shape) {
    case {}                  => null_shape();
    case { Circle& circle }  => draw_circle(circle);
    case { Square& square }  => draw_square(square);
    case { Shape& unknown }  => draw_unknown(unknown);
  }
}
```

The braces above only perform the pointer's null/non-null projection.
`Circle&` then matches the resulting `Shape&` using the polymorphic class
matching rules. If the pointer is itself stored inside another alternative type,
both projections are visible:

```cpp
variant<Shape*, int> value;

match (value) {
  case { { Circle& circle } } => draw_circle(circle);
  case { int integer }        => use(integer);
  case _                      => other();
}
```

For a known `Shape*` subject, a bare `Circle*` pattern is not viable and is
ill-formed. In a dependent match it follows the general rules for a
potentially viable declaration case; it does not acquire runtime
polymorphic pointer-cast semantics:

```cpp
template <class T>
int match_pointer(T* pointer) {
  return match (pointer) {
    case Circle* circle => 1;
    case _              => 0;
  };
}

Circle circle;
match_pointer(&circle);                    // 1: exact Circle* declaration
match_pointer(static_cast<Shape*>(&circle)); // 0: no polymorphic pointer cast
```

This difference is intentional. `{ Circle& }` asks about the runtime type of
the pointee. References do not have the null problem because a reference always
denotes an object.

## Strict Viability

We considered making an invalid dependent match test expression evaluate to
`false`. This is convenient for shape detection, but combines two questions:

- can the operation be formed?
- does this runtime value match?

C++ normally answers the first with `requires` and the second with a Boolean
expression. We keep those questions separate. This also prevents a typo in a
required pattern condition from silently selecting `else`.

```cpp
requires { match(E, case P); } // Is the pattern test well-formed?
match(E, case P)               // Does this value match?
```

A simple requirement checks whether the pattern test is well-formed without
evaluating the subject. This includes viability and any required declaration
initialization:

```cpp
template <class T>
concept is_two_element = requires (T& value) {
  match(value, case [_, _]);
};

static_assert(is_two_element<std::pair<int, double>>);
static_assert(!is_two_element<int>);
```

Dependent match selections behave differently: a non-viable source case is
discarded for that specialization. A well-formed unguarded match test
expression is therefore equivalent in value to:

```cpp
(match (E) { case P => true; case _ => false; })
```

An unguarded test with an irrefutable pattern makes the alternative appear
especially tempting. Once such a pattern is viable, it always matches, so
`false` would uniquely mean that the pattern was not viable. The expression
would nevertheless remain an evaluated context: `match(do_work(), case P)`
evaluates `do_work()` and any required matching operations. By contrast,
`requires { match(do_work(), case P); }` asks whether the test is well-formed
and does not call `do_work()`. We keep that separation even for irrefutable
patterns.

An explicit `match requires` mode was also considered. It makes generic
structural dispatch convenient, but gives us two nearly identical forms of
`match`. It also does not remove the need to distinguish a non-viable case
from a selected declaration whose initialization is invalid. We keep
match test expressions strict and handle dependent match cases separately.

This changes the strict static-condition rule explored in R5. That rule caught
mistakes such as a string literal in a character match:

```cpp
template <class Operator>
void evaluate(const Operator& op) {
  match (op.kind()) {
    case '+' => add();
    case '-' => subtract();
    case "/" => divide(); // probably meant '/'
    case _   => unknown();
  }
}
```

If `op.kind()` is dependent, the `"/"` case does not apply when the result is
`char`. This behavior is needed for generic cases over a dependent alternative
type, but it does make this typo harder to find. A strict match test expression
and an explicit `requires` expression can still ask whether a pattern is
valid. We should discuss whether dependent match selections also need an
opt-in strict mode.

## Multiple Subjects and Match Test Expressions

Prefix syntax lets us match several subjects in one test. The product
interpretation described in [Multiple Subjects] applies to every pack size,
including zero- and one-element expansions.

The corresponding Boolean test is:

```cpp
match(value, case P)
match(first, second, case [P, Q])
```

The comma before `case` ends the subject list, and the closing parenthesis ends
the pattern. Logical operators can therefore follow the test without becoming
part of its pattern:

```cpp
match(value, case A or B) || ready
```

The `or` is an or-pattern and `||` is a logical operator.
Logical expressions used as value patterns remain explicit,
for example `match(value, case bool(A || B))`.

R5 instead used the postfix test `value match P`. Once `or` became an
or-pattern, `value match A or B` could mean either one pattern or a logical
disjunction. It also needed a new operator precedence and did not extend
naturally to several subjects. Dropping `case` or writing `value match
(case P)` did not resolve those problems.

We also considered `match(value; case P)` and `match(value) { case P }`. The
semicolon would unambiguously separate the subjects from the pattern, but is
unfamiliar in the common one-subject form. Using braces without a handler
would make a test look like a match selection even though it has different
exhaustiveness and result-type requirements. `match(value, case P)` reads like
a function call while `case` remains an unambiguous pattern introducer.

A pattern condition remains a separate facility because it makes its declared
names available in later `&&` conditions and the successful controlled
statement:

```cpp
if (case int value = input)
  use(value);

bool is_integer = match(input, case int);
```

## Pattern Contexts

Rust uses patterns in selections, conditions, declarations, function and
closure parameters, and iteration. The following table compares those
contexts with this proposal and existing C++ facilities:

| Context | Rust | C++ with this proposal |
|---------|------|------------------------|
| Selection | `match $E$ { /* cases */ }` | `match ($E$) { /* cases */ }` as a statement or expression |
| Boolean test | `matches!($E$, $P$)` macro | `match($E$, case $P$)` |
| Conditional binding | `if let $P$ = $E$`, `while let $P$ = $E$` | Pattern conditions in `if`, `while`, and traditional `for` |
| Unconditional binding | `let $P$ = $E$;` | Declarations and structured bindings |
| Binding with an early exit | `let $P$ = $E$ else { /* exits */ };` | No standalone counterpart in this proposal |
| Function and closure parameters | Irrefutable patterns | Parameters, with structured bindings in the body |
| Iteration | `for $P$ in $E$` | Range-based `for` declarations, including structured bindings |

Rust requires irrefutable patterns in `let` declarations without `else`,
parameters, and `for` bindings. These are primarily used to introduce names
and decompose values. C++ already has declarations and structured bindings for
those uses:

```cpp
auto&& [first, second] = pair;

for (auto&& [key, value] : entries)
  use(key, value);
```

[Pattern Matching Constructs] covers selections, tests, and conditional
bindings. We could also allow standalone pattern declarations:

```cpp {.not_proposed}
case P = E;
case P = E else S;
```

The main use case for `case P = E;` is destructuring, which is already
supported by structured bindings. Allowing arbitrary patterns here would also
require us to decide what happens when a pattern fails.

`case P = E else S;` provides an early exit when the pattern fails, while
keeping the declared names in scope afterward. A pattern condition instead
keeps its names within the successful controlled statement and later `&&`
conditions. The standalone form is useful, but a bit more novel in C++. It can
be added later, so we leave it out of this revision. Both standalone forms are
implemented as prototype extensions, but are not proposed here.

# Deferred Extensions

This proposal deliberately leaves the following facilities for later work.
Their syntax and interaction with introduced names should not be fixed
accidentally by this paper.

## Relational and Range Patterns

Patterns such as `< 0`, `1..10`, or a general range test would make numeric
classification substantially more expressive. They also raise questions about
open and closed endpoints, floating-point values, overloaded comparisons, and
exhaustiveness. This proposal uses predicate objects for these cases.

## And-Pattern and Whole-Value Naming Patterns

An and-pattern could apply several predicates to the same subject:

```cpp
case std::meta::is_function and std::meta::is_deleted =>
  handle_deleted_function();
```

It could also name a whole value selected by another pattern:

```cpp
case (Direction::North or Direction::South) and auto direction =>
  use(direction);
```

The prototype implements both forms. Its and-pattern matches both subpatterns
against the same subject, from left to right, and covers the intersection of
their matching domains. `and` binds more tightly than `or`. Declarations from
a successful left subpattern are initialized before the right subpattern is
tested, then destroyed if it fails. As with declarations initialized before a
guard, a left subpattern cannot perform a non-trivial move. Names become
available to the guard and handler after the complete pattern succeeds; they
are not inputs to another subpattern.

Our LLVM migration did not find a compelling use for and-patterns. They are
attractive, but R7 does not need them. A future proposal can revisit the
prototype's choices together rather than making them part of this revision.

This paper makes `P and Q` ill-formed, reserving that syntax for such an
extension. A logical-and expression can still be written unambiguously as
`bool(P && Q)`. R7 includes only `or`.

Other languages instead provide dedicated whole-value naming forms such as
Rust's `name @ P` and OCaml's `P as name`.

## Extractors and Sequence Patterns

Extractors could permit user-defined structural views that are not naturally
modeled as alternative types or structured bindings. Dynamic slice and
sequence patterns would similarly extend decomposition beyond statically known
arity. Neither is needed for the product and alternative model proposed here.

## Further Customization

The alternative protocol proposed here uses reflection to describe states, but
runtime discrimination still uses `index(subject)` and projection uses `get`.
A fully reflection-driven projection protocol remains possible future work.

# Implementation Experience

We have implemented the proposal in Clang. The implementation is available at
<https://github.com/mpark/llvm-project/tree/p2688-pattern-matching> and on
[Compiler Explorer](https://godbolt.org) as
`x86-64 clang (pattern matching - P2688)`{.default}. It is enabled with
`-fpattern-matching`.

## What Is Implemented

- Parsing and AST representation for match expressions, cases, patterns, and
  pattern conditions.
- Declaration, type, value, decomposition, alternative, pointer, and
  polymorphic object patterns, including closed and open protocols, recursive
  type selectors, and parameterized selectors such as variant's `.index<I>`.
- Dependent semantic case instantiation, including case-local packs and
  alternative-dependent types.
- Constant evaluation and runtime code generation, including decision-tree
  planning for nested patterns and coalesced switch dispatch for suitable
  closed discriminators and built-in integral value patterns.
- Subject evaluation and lifetime extension.
- Multiple-subject products, including dependent packs and preservation of
  each subject's value category.
- Projection reuse, including discriminator caching.
- Structured-binding and subpattern packs.
- Arbitrary statement handlers for match selection statements, and result deduction,
  null handlers, `static_assert`, non-returning expression handlers, jump
  actions, and `do` expressions for match selection expressions.
- Pattern-matrix exhaustiveness and usefulness diagnostics, with examples of
  missing patterns.
- CFG and several analysis integrations.

## Integration Experience

Clang's `DeclContext::getDeclKind()` returns `Decl::Kind`, but only some values
of that enumeration identify `DeclContext` classes. The historical
`DeclContextPrinter` switched on this value and used an unreachable default:

```cpp
switch (DC->getDeclKind()) {
  case Decl::Namespace: // ...
  case Decl::CXXRecord: // ...
  // ...
  default:
    llvm_unreachable("a decl that inherits DeclContext isn't handled");
}
```

The switch omitted `ClassTemplateSpecializationDecl` and
`ClassTemplatePartialSpecializationDecl`, causing a runtime crash. LLVM commit
[`eebc494a577a`](https://github.com/llvm/llvm-project/commit/eebc494a577adb3d67a778c6fa1488299016ee88)
added both cases. A generated `alternative_traits<DeclContext>` lists the
concrete `DeclContext` classes. A match is checked against that list, rather
than every value of `Decl::Kind`. Either omission can then be diagnosed as a
non-exhaustiveness error without requiring a wildcard, as described in
[Required and Residual Domains].

## Implementation Notes

### Parsing Selections and Patterns

The prototype implements [Contextual Parsing of `match`] with
`isPrefixMatchSelection`. It scans the balanced subject list, uses Clang's
existing tentative declarator and type-id facilities only in the ambiguous
cases, restores the parser, and then runs either the existing parser or the
match-selection parser normally. Diagnostic recovery can recognize additional
ill-formed match-shaped input without changing the classification of valid
programs.

An audit of Chromium and LLVM found no types named `match` and hundreds of
functions named `match`, mostly in LLVM matching libraries. It found no
existing statement or expression using `match (...) {` or `match (...) ->`
syntax. Normal function calls leave the classifier before its tentative
declarator and trailing-result-type branches.

The token following the subject can be arbitrarily far from `match`. C++
already requires this kind of decision for declarations and expressions:

```cpp
T (*****x) = y;   // declaration
T (*****x) == y;  // expression
```

A production parser can avoid repeated work in deeply nested cases by caching
matching delimiters. For malformed programs, the implementation can run the
real trailing-return-type parser tentatively, including normal recovery and
typo correction, and then rewind to issue a match-specific diagnostic.
Similarly, a top-level `=>` in a declaration-shaped body can support a focused
missing-`case` diagnostic without changing the grammatical classification.

Declaration patterns use `TryParseDeclarationPatternSyntax` for the
disambiguation described in [Declaration Pattern], then Clang's existing
declarator parser. The `[[` probe is shared with nested structured-binding
parsing.

### Source Cases and Case Instantiations

One source case can produce several differently typed case instantiations. The
prototype initially tried to mutate and reuse source AST nodes. This was
fragile during later tree transformations. It now separates source cases from
`MatchCaseInstantiation` objects. The wording needs to describe the resulting
case-local instantiation semantics without exposing those implementation
objects.

The prototype currently represents the multiple-subject product as an
implicit anonymous `CXXRecordDecl` with reference fields, and records its
identity in `Sema` so recursive decomposition can restore each element's value
category. That is sufficient for experimentation, but a production
implementation should use a durable AST representation or marker. The current
registry is not suitable for serialization, module import, or AST cloning in a
different semantic context.

### Exhaustiveness Checking

[@P2211R0] previously developed Maranget-based exhaustiveness checking for
C++ pattern matching. This proposal extends the model with
`std::alternative_traits`, redundancy diagnostics, and case-local
instantiation.

The prototype's coverage analysis uses an adapted Maranget/Rust
pattern-matrix algorithm. This analysis is separate from runtime decision-tree
lowering. The standard should specify the observable behavior rather than
refer to either implementation algorithm.

The same matrix is built incrementally during dependent case instantiation,
as described in [Case-Local Instantiation]. One analysis determines which case
instantiations are needed, reports redundant cases, and checks final
exhaustiveness.

### Decision-Tree Lowering

Runtime code generation separates planning from emission. After semantic
analysis produces the case instantiations, `MatchDecisionTree` represents
their remaining tests as rows and columns. For example, consider two integer
subjects:

```cpp
match (first, second) {
  case [1, _] => one();
  case [_, 2] => two();
  case [_, _] => other();
}
```

Each case contributes a row, and each subject has a column:

| Case | `first` | `second` |
|------|---------|----------|
| `one()` | `1` | No test |
| `two()` | No test | `2` |
| `other()` | No test | No test |

The wildcard contributes no test. The planner keeps rows in source order and
stores only columns that have tests. Decomposition exposes columns for its
components, and a successful alternative test exposes columns for the selected
payload.

The planner considers branchable columns in the first remaining row. It follows
the first-clause strategy and greedy approach to limiting duplication described
by [Jules Jacobs](https://julesjacobs.com/notes/patternmatching/patternmatching.pdf).
The prototype uses the heuristic from [Yorick Peterse's
implementation](https://gitlab.com/yorickpeterse/pattern-matching-in-rust/-/tree/main/jacobs2021):
choose the first-row column whose subject is tested most frequently across the
remaining rows.

The emitter currently handles the resulting plan as follows:

| Planned operation | Current lowering |
|---|---|
| Closed alternatives on one discriminator | Cache the discriminator and combine consecutive tests into a switch when its type is integral or enumeration |
| Compatible consecutive built-in integral values on one subject | Combine the tests into a switch when the comparison conversions agree |
| Open projections, type tests, and polymorphic casts | Share binary tests and materialize a projection only when its test succeeds |
| Nested decomposition and multiple subjects | Test each nested subject recursively |
| Compatible unguarded case instantiations | Share the handler and merge reference bindings of the same type using PHIs |
| Remaining tests and declarations | Emit the remaining candidates in source order |

The rules for guard evaluation and reuse are described in
[Case Selection and Initialization] and [Matching Operation Order and Reuse].
The frontend emits the dispatch directly,
rather than obtaining it by inlining `std::visit`. Library-defined
discriminators and projections can still require inlining for efficient code.

The prototype builds a tree, not a fully shared DAG. Rows that do not test the
selected subject can occur in both subtrees, so some tests may be duplicated.

### Dynamic Class Matching

Polymorphic declaration patterns use the `dynamic_cast` semantics described in
[Polymorphic Class Matching], including open-world derived
classes and pointer adjustment. Reuse follows [Matching Operation Order and
Reuse]. The compiler can reuse repeated targets, derive a base match from a
successful more-derived match, optimize casts to final classes, and use LTO or
profile-guided caches while preserving those semantics.

### Caching Discriminators and Projections

A discriminator can often be shared more broadly than a projected object. In
a product match, a sibling alternative discriminator may be independent of an
earlier alternative selection, while its projected reference is created only
inside a particular dominated branch. The prototype therefore distinguishes
cache identity for discriminators from cache identity for selected projections.

# Proposed Wording

## [lex]{.sref} {- .unlisted}

### [lex.operators]{.sref} {- .unlisted}

Add to [lex.operators]/1:

::: wording

> 1. The lexical representation of C++ programs includes a number of
> preprocessing tokens that are used in the syntax of the preprocessor or are
> converted into tokens for operators and punctuators:
> 
> ```diff
> $preprocessing-op-or-punc$:
>     $preprocessing-operator$
>     $operator-or-punctuator$
> 
> $preprocessing-operator$: one of
>     #        ##       %:       %:%:
> 
> $operator-or-punctuator$: one of
>     {        }        [        ]        (        )        [:       :]
>     <:       :>       <%       %>       ;        :        ...
>     ?        ::       .        .*       ->       ->*      ^^       ~
>     !        +        -        *        /        %        ^        &        |
>     =        +=       -=       *=       /=       %=       ^=       &=       |=
>     ==       !=       <        >        <=       >=       <=>      &&       ||
>     <<       >>       <<=      >>=      @[=>]{.add}@       ++       --       ,        
>     and      or       xor      not      bitand   bitor    compl
>     and_eq   or_eq    xor_eq   not_eq
> ```

:::

### [lex.name]{.sref} {- .unlisted}

Add to [lex.name]/2, Table 4:

::: wording

> 2. The identifiers in Table 4 have a special meaning when appearing in
> a certain context. When referred to in the grammar, these identifiers are used
> explicitly rather than using the *identifier* grammar production. Unless otherwise
> specified, any ambiguity as to whether a given *identifier* has a special meaning
> is resolved to interpret the token as a regular *identifier*.
>
> : Table 4: Identifiers with special meaning [tab:lex.name.special]{.sref}
>
> -------  --------  --------  ----------  ------  -----  ---------------
> `final`  `import`  `module`  `override`  `post`  `pre`  [`match`]{.add}
> -------  --------  --------  ----------  ------  -----  ---------------

:::

## [basic]{.sref} {- .unlisted}

## [expr]{.sref} {- .unlisted}

### [expr.prim]{.sref} {- .unlisted}

#### [expr.prim.grammar]{.sref} {- .unlisted}

Add to [expr.prim.grammar]:

> ```diff
> $primary-expression$:
>     $literal$
>     this
>     ( $expression$ )
>     $id-expression$
>     $lambda-expression$
>     $fold-expression$
>     $requires-expression$
>     $splice-expression$
> +   $match-expression$
> ```

::: add

### 7.7 Pattern matching [expr.match] {- .unlisted}

#### 7.7.1 General [expr.match.general] {- .unlisted}

::: wording

#. A *match-expression* provides a concise way to compare a value or multiple
   values against a sequence of patterns, executing the handler of the first
   case whose pattern matches and whose guard, if any, is satisfied.

```
$match-subject-list$:
    $assignment-expression$ ...$~opt~$
    $match-subject-list$ , $assignment-expression$ ...$~opt~$

$match-preamble-declaration-seq$:
    $match-preamble-declaration$
    $match-preamble-declaration-seq$ $match-preamble-declaration$

$match-preamble-declaration$:
    $using-declaration$
    $using-enum-declaration$
    $using-directive$
    $alias-declaration$
    $namespace-alias-definition$
    $static_assert-declaration$

$match-condition$:
    $pattern$ $match-case-guard~opt~$

$match-case-head$:
    $attribute-specifier-seq~opt~$ case $match-condition$

$match-case-guard$:
    if ( $init-statement~opt~$ $condition$ )
```

```
$match-expression$:
    $match-test-expression$
    $match-selection-expression$

$match-test-expression$:
    match ( $match-subject-list$ , $match-case-head$ )

$match-selection-expression$:
    match constexpr$~opt~$ ( $match-subject-list$ ) $trailing-return-type~opt~$
        { $match-preamble-declaration-seq~opt~$ $match-selection-expr-case-seq$ }

$match-selection-expr-case-seq$:
    $match-selection-expr-case$
    $match-selection-expr-case-seq$ $match-selection-expr-case$

$match-selection-expr-case$:
    $match-case-head$ => $match-selection-expr-handler$

$match-selection-expr-handler$:
    $expr-or-braced-init-list~opt~$ ; 
    $jump-statement$
    ! return $expression$ ;
    $static_assert-declaration$
```

#. A *match-condition* succeeds if the *pattern* matches
   the *match-subject-list* and the optional *match-case-guard* is satisfied,
   and fails otherwise.

#. A *match-test-expression* is a prvalue of type `bool`. The result is `true`
   the *match-condition* succeeds, and `false` otherwise

#. The type of a *match-selection-expression* is the *trailing-return-type*.
   If the *trailing-return-type* is not present, it is considered to be
   `-> auto`. If the *trailing-return-type* contains a placeholder type,
   the type is deduced from the *match-selection-expr-handler* of 
   *match-selection-expr-case*s, as described in [decl.spec.auto].

#. A *match-selection-expression* is an lvalue if the result type is an lvalue
   reference type or an rvalue reference to function type, an xvalue if
   the result type is an rvalue reference to object type, and a prvalue
   otherwise.

#. The result of the *match-selection-expression* is the result of
   the possibly-converted *match-selection-expr-handler* of the first *match-selection-expr-case* 
:::

#### 7.7.2 Subject [expr.match.subject] {- .unlisted}

### 7.8 Patterns [expr.pattern] {- .unlisted}

```
$pattern$:
    $or-pattern$

$or-pattern$:
    $primary-pattern$
    $or-pattern$ || $primary-pattern$

$primary-pattern$:
    _
    $inclusive-or-expression$
    ( $pattern$ )
    $declaration-pattern$
    $decomposition-pattern$
    $selection-pattern$

$declaration-pattern$:
    $attribute-specifier-seq~opt~$ $decl-specifier-seq$ $declarator$
    $attribute-specifier-seq~opt~$ $decl-specifier-seq$ $abstract-declarator~opt~$
    $structured-binding-declaration$

$decomposition-pattern$:
    [ $decomposition-element-list~opt~$ ]

$decomposition-element-list$:
    $decomposition-element$
    $decomposition-element-list$ , $decomposition-element$

$decomposition-element$:
    $pattern$
    ...
    $inclusive-or-expression$ ...

$selection-pattern$:
    { $pattern$ }
    { $type-id$ : $pattern$ }
    { $type-constraint$ : $pattern$ }
    { $named-selector$ : $pattern$ }
    { $named-selector$ }
    { }

$named-selector$:
    . $identifier$
    . $simple-template-id$
```

::: wording

#. A *declaration-pattern* whose *declarator-id* contains an ellipsis or whose *abstract-declarator*
   is an *abstract-pack-declarator* shall appear as a *decomposition-element*.

:::

:::

## [stmt]{.sref} {- .unlisted}

### [stmt.select]{.sref} {- .unlisted}

#### [stmt.select.general]{.sref} {- .unlisted}

Add to [stmt.select.general]:

::: wording

> #. Selection statements choose one of several flows of control.
> 
> ```diff
> $selection-statement$:
>     if constexpr$~opt~$ ( $init-statement~opt~$ $condition$ ) $statement$
>     if constexpr$~opt~$ ( $init-statement~opt~$ $condition$ ) $statement$ else $statement$
>     if !$~opt~$ consteval $compound-statement$
>     if !$~opt~$ consteval $compound-statement$ else $statement$
>     switch ( $init-statement~opt~$ $condition$ ) $statement$
> +   $match-statement$
> ```

:::

::: add

#### 8.5.4 The `match` statement [stmt.match] {- .unlisted}

::: wording

#. A *match-statement* provides a concise way to compare a value or multiple
   values against a sequence of patterns, executing the handler of the first
   case whose pattern matches and whose guard, if any, is satisfied.

```
$match-statement$:
    match constexpr$~opt~$ ( $init-statement~opt~$ $match-subject-list$ )
        { $match-preamble-declaration-seq~opt~$ $match-statement-case-seq$ }

$match-statement-case-seq$:
    $match-statement-case$
    $match-statement-case-seq$ $match-statement-case$

$match-statement-case$:
    $match-case-head$ => $statement$
```

:::

:::

# Appendix A: Four-Way Comparison Tables {#comparison-tables}

The following are 4-way comparison tables between C++23, [@P1371R3], [@P2392R3],
and this paper.

## Matching Integrals

::: cmptable

### C++23
```cpp
switch (x) {
  case 0: std::println("got zero"); break;
  case 1: std::println("got one"); break;
  default: std::println("don't care");
}
```

### P1371R3
```cpp
inspect (x) {
  0 => std::println("got zero");
  1 => std::println("got one");
  __ => std::println("don't care");
};
```

:::

::: cmptable

### P2392R3
```cpp
inspect (x) {
  is 0 => std::println("got zero");
  is 1 => std::println("got one");
  is _ => std::println("don't care");
};
```

### This Paper
```cpp
match (x) {
  case 0 => std::println("got zero");
  case 1 => std::println("got one");
  case _ => std::println("don't care");
}
```

:::

## Matching Strings

::: cmptable

### C++23
```cpp
if (s == "foo") {
  std::println("got foo");
} else if (s == "bar") {
  std::println("got bar");
} else {
  std::println("don't care");
}
```

### P1371R3
```cpp
inspect (s) {
  "foo" => std::println("got foo");
  "bar" => std::println("got bar");
  __ => std::println("don't care");
};
```

:::

::: cmptable

### P2392R3
```cpp
inspect (s) {
  is "foo" => std::println("got foo");
  is "bar" => std::println("got bar");
  is _ => std::println("don't care");
};
```

### This Paper
```cpp
match (s) {
  case "foo" => std::println("got foo");
  case "bar" => std::println("got bar");
  case _ => std::println("don't care");
}
```

:::

## Matching Tuples

::: cmptable

### C++23
```cpp
auto&& [x, y] = p;
if (x == 0 && y == 0) {
  std::println("on origin");
} else if (x == 0) {
  std::println("on y-axis at {}", y);
} else if (y == 0) {
  std::println("on x-axis at {}", x);
} else {
  std::println("at {}, {}", x, y);
}
```

### P1371R3
```cpp
inspect (p) {
  [0, 0] => std::println("on origin");
  [0, y] => std::println("on y-axis at {}", y);
  [x, 0] => std::println("on x-axis at {}", x);
  [x, y] => std::println("at {}, {}", x, y);
};
```

:::

::: cmptable

### P2392R3
```cpp
inspect (p) {
  is [0, 0] =>
    std::println("on origin");
  is [0, _ y] =>
    std::println("on y-axis at {}", y);
  is [_ x, 0] =>
    std::println("on x-axis at {}", x);
  is [x, y] =>
    std::println("at {}, {}", x, y);
};
```

### This Paper
```cpp
match (p) {
  case [0, 0] =>
    std::println("on origin");
  case [0, int y] =>
    std::println("on y-axis at {}", y);
  case [int x, 0] =>
    std::println("on x-axis at {}", x);
  case [int x, int y] =>
    std::println("at {}, {}", x, y);
}
```

:::

## Matching Variants

::: cmptable

### C++23
```cpp
struct visitor {
  void operator()(int32_t i32) const {
    std::println("got int32: {}", i32);
  }
  void operator()(int64_t i64) const {
    std::println("got int64: {}", i64);
  }
  void operator()(float f) const {
    std::println("got float: {}", f);
  }
  void operator()(double d) const {
    std::println("got double: {}", d);
  }
};
std::visit(visitor{}, v);
```

### P1371R3
```cpp
inspect (v) {
  <int32_t> i32 =>
    std::println("got int32: {}", i32);
  <int64_t> i64 =>
    std::println("got int64: {}", i64);
  <float> f =>
    std::println("got float: {}", f);
  <double> d =>
    std::println("got double: {}", d);
};
```

:::

::: cmptable

### P2392R3
```cpp
inspect (v) {
  as int32_t i32 =>
    std::println("got int32: {}", i32);
  as int64_t i32 =>
    std::println("got int64: {}", i64);
  as float f =>
    std::println("got float: {}", f);
  as double d =>
    std::println("got double: {}", d);
};
```

### This Paper
```cpp
match (v) {
  case { int32_t i32 } =>
    std::println("got int32: {}", i32);
  case { int64_t i64 } =>
    std::println("got int64: {}", i64);
  case { float f } =>
    std::println("got float: {}", f);
  case { double d } =>
    std::println("got double: {}", d);
}
```

:::

## Matching Variant Alternatives with Concepts

This example matches variant alternatives using concepts.

::: cmptable

### C++23
```cpp
struct visitor {
  void operator()(
      std::integral auto i) const {
    std::println("got integral: {}", i);
  }
  void operator()(
      std::floating_point auto f) const {
    std::println("got float: {}", f);
  }
};
std::visit(visitor{}, v);
```

### P1371R3
```cpp
inspect (v) {
  <std::integral> i =>
    std::println("got integral: {}", i);
  <std::floating_point> f =>
    std::println("got float: {}", f);
};
```

:::

::: cmptable

### P2392R3
```cpp
// not supported






```

### This Paper
```cpp
match (v) {
  case { std::integral auto i } =>
    std::println("got integral: {}", i);
  case { std::floating_point auto f } =>
    std::println("got float: {}", f);
}
```

:::

## Matching Polymorphic Types

```cpp
struct Shape { virtual ~Shape() = default; };
struct Circle : Shape { int radius; };
struct Rectangle : Shape { int width, height; };
```

::: cmptable

### C++23
```cpp
virtual int Shape::get_area() const = 0;

int Circle::get_area() const override {
  return 3.14 * radius * radius;
}
int Rectangle::get_area() const override {
  return width * height;
}
```

### P1371R3
```cpp
int get_area(const Shape& shape) {
  return inspect (shape) {
    <Circle> [r] => 3.14 * r * r;
    <Rectangle> [w, h] => w * h;
  };
}
```

:::

::: cmptable

### P2392R3
```cpp
int get_area(const Shape& shape) {
  return inspect (shape) {
    as Circle [r] => 3.14 * r * r;
    as Rectangle [w, h] => w * h;
  };
}
```

### This Paper
```cpp
int get_area(const Shape& shape) {
  return match (shape) {
    case const Circle& circle =>
      3.14 * circle.radius * circle.radius;
    case const Rectangle& rectangle =>
      rectangle.width * rectangle.height;
    case _ => throw UnknownShape{};
  };
}
```

:::

## Matching Nested Structures

```cpp
struct Rgb { int r, g, b; };
struct Hsv { int h, s, v; };

using Color = variant<Rgb, Hsv>;

struct Quit {};
struct Move { int x, y; };
struct Write { string s; };
struct ChangeColor { Color c; };

using Command = variant<Quit, Move, Write, ChangeColor>;

Command cmd = ChangeColor { Hsv { 0, 160, 255 } };
```

::: cmptable

### C++23
```cpp
struct CommandVisitor {
  void operator()(Quit) const {}
  void operator()(const Move& move) const {
    const auto& [x, y] = move;
    // ...
  }
  void operator()(const Write& write) const {
    const auto& text = write.s;
    // ...
  }
  void operator()(
      const ChangeColor& cc) const {
    struct ColorVisitor {
      void operator()(const Rgb& rgb) {
        const auto& [r, g, b] = rgb;
        // ...
      }
      void operator()(const Hsv& hsv) {
        const auto& [h, s, v] = hsv;
        // ...
      }
    };
    std::visit(ColorVisitor{}, cc.c);
  }
};
std::visit(CommandVisitor{}, cmd);
```

### P1371R3
```cpp
inspect (cmd) {
  <Quit> _ => // ...
  <Move> [x, y] => // ...
  <Write> [text] => // ...
  <ChangeColor> [<Rgb> [r, g, b]] => // ...
  <ChangeColor> [<Hsv> [h, s, v]] => // ...
};
```

:::

::: cmptable

### P2392R3
```cpp
inspect (cmd) {
  is Quit => // ...
  as Move [x, y] => // ...
  as Write [text]  => // ...
  as ChangeColor as [Rgb] [[r, g, b]] => // ...
  as ChangeColor as [Hsv] [[h, s, v]] => // ...
}
```

### This Paper
```cpp
match (cmd) {
  case { Quit } => // ...
  case { Move: auto& [x, y] } => // ...
  case { Write: auto& [text] } => // ...
  case { ChangeColor: [{ Rgb: auto& [r, g, b] }] } => // ...
  case { ChangeColor: [{ Hsv: auto& [h, s, v] }] } => // ...
}
```

:::

This example is adapted from
[Destructuring Nested Structs and Enums](https://doc.rust-lang.org/book/ch18-03-pattern-syntax.html#destructuring-nested-structs-and-enums)
in the Rust documentation.

# Acknowledgements

Thank you to all of the following folks:

- Corentin Jabot, Richard Smith, and Daveed Vandevoorde for their input
  on matching multiple values and implementation concerns.
- Matt Godbolt, for helping to get the implementation online on Compiler Explorer.
- Folks on the LLVM Discord who helped with the Clang implementation.
  - Specific thanks to \@Ætérnal, \@cor3ntin, and \@Aaron Ballman.
- Jens Maurer, for the time, effort, and guidance for wording work.
- Bruno Cardoso Lopes, specifically for his contributions to the prior implementation work.
- Bjarne Stroustrup for authoring [@P3332R0] and email discussions regarding it.
- Zach Laine, Barry Revzin, and Bruno Cardoso Lopes for the encouragement and
  long discussions over much of what is proposed and discussed in this paper.
- David Sankel, Sergei Murzin, Bruno Cardoso Lopes, Dan Sarginson, and
  Bjarne Stroustrup for our prior work on [@P1371R3].
- Herb Sutter for valuable feedback and the work done in [@P2392R2].
- David Sankel, Sergei Murzin, Alex Chow, Yedidya Feldblum, and Jason Lucas for previous discussions.
- Everyone else who have had discussions about pattern matching and provided
  feedback in prior meetings and telecons!
