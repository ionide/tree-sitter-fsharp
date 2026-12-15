# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Highlights: computation-expression builders (`query`, `async`, `seq`) are
  `@keyword` instead of `@constant.macro`.
- Highlights: `query` operations (`where`, `select`, `sortBy`, `count`, ...) are
  `@keyword` instead of `@function.call`, including `in`/`on`/`into` in `join`
  and `groupBy`.

### Fixed
- Interpolated strings: `\{` is a backslash followed by a hole (`$"{d}\{f}.txt"`,
  `$@"C:\{n}"`); the backslash swallowed the brace and the hole was lost.
- `$$"""…"""`: single braces are literal text, so JSON-style bodies parse, and extra
  opening braces before a hole (`{{{n}}}`) are literal. `ModuleInitialization.fs` and
  `SynExprInterpolatedStringWithTripleQuoteMultipleDollars.fs` parse cleanly.
- Highlights: a format in a hole (`{price:N2}`) is part of the string, not a type.
- Highlights: `while!` and `fixed` are keywords, and the names bound by `use`,
  `use!` and `and!` are `@variable` like `let` names.
- The verbose-syntax `end` that closes a member block is parsed: `type C with
  … end` (an augmentation, also after `and`), `interface I with … end`,
  `with … end` after a record, union or exception, and
  `{ new I with … end }` in an object expression. The `end` was parsed as a
  stray identifier, with no ERROR node, and the declaration after it was
  often attached to that identifier as an argument. An `end` left of an
  interface implementation inside a verbose `class … end` still closes the
  class. Six corpus files parse better; `members/basics/test.fs` and
  `members_basics.fs` lose more than half their error nodes.
  `CheckExpressions.fs` goes from 128 to 154 error nodes in
  `test/parse-baseline.txt`: a difference in error recovery on a valid file
  from the regenerated parse tables, not an improvement. An unrelated grammar
  change moves it by the same amount.
- An operator after whitespace on the same line and touching its operand in
  argument position is a prefix on that argument, as FSC's adjacent-prefix rule
  makes it (#243): `g &v 2` is `g (&v) 2` and `f -x` is `f (-x)`, no longer
  `(g & v) 2` and `f - x`. This covers `-`, `+`, `-.`, `+.`, `%`, `%%`, `&` and
  `&&`. The prefix binds tighter than application but looser than dot and
  index, so `g &a.[0]` and `g -(x) 2` keep the index and parens inside it;
  `x & y`, `x&y` and `g -1` are unchanged.

## [0.3.13] - 2026-11-18

### Added
- F# 9 nullable types: `string | null` in annotations, record fields, type
  arguments, member and `val` signatures and parenthesized union fields, as
  `nullable_type`.
- The `'T : not null` constraint.
- Exception abbreviations: `exception E = Other.Exn`.
- Attributes on enum cases: `| [<Obsolete>] A = 1`.
- Attributes after the `module` keyword, on nested and top-level modules, in
  both grammars: `module [<AutoOpen>] M =`.
- `for _ = a to b do` loops.
- A parenthesized pattern after `as`: `:? T as (a & b)`, `p as (x, y)`.
- Signature files (`fsharp_signature`): members of a type are signatures
  (`member P: int`, `static member M: x: int -> T`, `new: int -> T`,
  `override`, `default`, `val x: int`, with `when` constraints and
  `with get, set`), also after union cases and record fields; `interface I`
  and `inherit T` in a type; `val f: 'T -> 'T when 'T: equality`; `#if`
  branches that hold signature elements; `module M = begin ... end`; infix
  and type-application expressions in attribute arguments. Of the 326 corpus
  `.fsi` files FSC accepts, 187 had errors and 20 still do.
- An operator as the name of an abstract member:
  `static abstract (+) : 'T * 'T -> 'T`.

### Fixed
- A type body that starts with `interface IFoo` is no longer read as an
  `interface ... end` block, so `type T =` / `interface IDisposable with ...`
  parses without a primary constructor.
- `#T` binds tighter than `->`, `*` and a type suffix: `#seq<int> -> unit` is
  a function from a flexible type, and `l: #seq<int> -> unit` parses in a
  member signature.
- A curried member signature groups `a -> b * c -> d` as two argument groups;
  it was a tuple that ended in a function type.
- A bare type declaration (`type T`) inside an indented namespace, followed by
  another declaration, no longer swallows that declaration as its body.
- Signature files: a compiler directive right after the module or namespace
  header (`module M` / `#nowarn "1178"`).
- Queries: an enum case that carries attributes is still highlighted as a
  constructor, and a nested module that carries attributes is tagged and (in
  signature files) highlighted by its name instead of by its attribute list.
  The target of an exception abbreviation is highlighted as a type.
- A layout scope that opens at column 256 or more keeps its column. The
  scanner saved each scope's column in one byte, so a scope at column 300
  came back as column 44, and the lines after it were joined or split at the
  wrong level. A state holding such a column is now saved in a wide form; a
  state whose columns all fit in a byte is saved exactly as before.
- Block comments are lexed the way FSC's `comment` rule lexes them (#245). A
  string literal inside one is skipped whole (regular, verbatim, triple-quoted),
  so a quoted `*)` or `(*` no longer ends or nests the comment (`(* "*)" *)`);
  a character literal such as `'"'` does not open a string (one holding a code
  point above U+FFFF is two UTF-16 units to FSC, so it is no literal); `(*)`
  inside a comment is the operator, not a nested opener; and a nested comment
  followed by the outer closer (`(* (* a *) *)`) no longer ends the content
  early. Five corpus files parse better, four of them FSC's own conformance tests
  for these cases, and `E_embeddedString005.fs`, which FSC rejects (FS0517, end
  of file in a string embedded in a comment), now reports the error it
  previously accepted.
- A line holding only block comments (optionally followed by a `//` comment)
  no longer closes a layout scope. A `(*` at column 0 inside a class or a
  function body used to end it, so the members or expressions after it were
  parsed at the wrong level. Such a line is now treated like a `//` line: the
  next line decides layout. A comment-only line before the first line of an
  indented block still anchors it, as before. Three `.fs` corpus files parse
  cleanly and no `.fs` file parses worse.
- A line that starts left of the current scope with block comments and then
  holds code takes its layout from the code's column, not the comment's, when
  an open scope sits exactly at that column: `(* c *) member this.C() = 3` at
  the member column is the next member instead of closing the class. An infix
  operator after the comments continues the current item. The comment's column
  still decides, as before, for a closing bracket, a leading `;`, a layout
  keyword, a member keyword after comments that start at or right of an
  inner scope, code at no open scope's column, a line
  after one that ends with `;`, and comments holding a `"`, a `(*)`, a nested
  comment, or an empty one before anything but a member keyword.
  `ImpliedSignatureHashTests.fs` now parses without errors.
- `lazy` and `assert` at the end of a line take the indented block on the
  following lines as their body, as FSC does. The lines of that block were
  not separated, so `let a = 1` / `a + 1` read as `1 a + 1` and `f a` /
  `g b` as `f a g b`, with no ERROR node. Five corpus files that use the
  form now parse without errors.
- `^` as an infix operator (`"a" ^ "b"`, `x ^ y`, `f ^ fun x -> x`); a spaced
  `^ y` no longer starts an SRTP trait call.

### Changed
- `fsharp_signature` no longer produces the implementation-file member nodes
  (`method_or_prop_defn`, `property_or_ident`, `function_declaration_left`,
  `argument_patterns`, `fsi_directive_decl`); a member is a `member_defn`
  holding a `member_signature` or, for `new`, a `curried_spec`. Its parser.c
  is 19% smaller.
- `_interface_begin` is a zero-width marker before the `interface` keyword of
  an `interface ... end` block; the keyword node itself is unchanged.
- ESLint runs again: flat config in `eslint.config.js`, `npm run lint`.
- `test/fsc-detected.txt` loses one entry, `SyntaxTree/Member/Interface 02.fs`
  (`interface I with` whose members sit at the keyword's column). It was
  listed only because every `interface I` at the start of a type body failed;
  the same members-at-equal-column form after a primary constructor was
  already accepted.
- tree-sitter-cli 0.27.2 (regenerated parsers), eslint 10.15, node-addon-api
  8.9.2, Rust dev-dependency tree-sitter 0.27.2, Fantomas.FCS 8.1.1 for the
  corpus scripts. FCS 8 rejects eight more corpus files, now listed in
  `test/fsc-parse-failures.txt`.

## [0.3.12] - 2026-09-12

### Added
- `queries/folds.scm` (nvim-treesitter `@fold`) and `queries/textobjects.scm`
  (nvim-treesitter-textobjects: function, class, parameter, call, block,
  conditional, loop, return, assignment, attribute, comment and number objects).
- `fsharp_signature/queries/locals.scm`, and `test/highlight/signature.fsi`, the
  first highlight test for the signature grammar.
- Highlights for constructs the queries left uncoloured: qualified call heads
  (`List.map f`, `x.M y`) and the function side of `|>`, `<|`, `>>` and `<<`;
  capitalised heads as `@constructor` (`Some x`, `Circle 1.0`, `ResizeArray<int>()`,
  and union/enum cases in their definitions); type parameters (`'T`, `^a`);
  units of measure; `typeof`/`sizeof`/`nameof` as `@function.builtin`; `base`,
  `this` and `self` in expressions as `@variable.builtin`; auto-properties
  (`member val`), abstract members without argument names, named union-case
  fields, SRTP member names; the last segment of a value-rooted path as
  `@property` (`ex.Message`); and the `@>`/`@@>` quotation closers, which the
  grammar now exposes as anonymous nodes.
- The `[<Literal>]` constant rule now matches at module level too (a `let`
  followed by further declarations is a `declaration_expression`, not the
  `value_declaration` it required), and `[<AutoOpen>] module Inner =` keeps its
  `@module` (the rule anchored on the first child, which was the attribute).
- `locals.scm` scopes `for`, `match`, each rule and members, and defines
  parameters at any pattern depth, member tuple parameters, the self identifier
  and loop variables (structure ported from nvim-treesitter's copy; capture names
  stay the plain `@local.*` set that `tree-sitter tags` accepts).
- Every capture in `highlights.scm` now has a highlight assertion (43 of 43, from
  16 of 41), and CI fails when one is added without (`npm run check:highlights`).
- `test/parse-baseline.txt` and `npm run check:baseline`: the number of ERROR/MISSING
  nodes in every corpus file that has any, asserted in CI so a file cannot parse
  worse than recorded. `Parse examples` counts a file as parsed as long as a
  tree comes back, error nodes or not, so this is the gate it lacked. Modelled on
  MangelMaxime/tree-sitter-fsharp's bench baseline. The same check records the
  byte size of each generated `parser.c` in `test/parser-size.txt` and fails when one
  grows more than 15%, so a rule that quietly doubles the LR tables is caught too.
- CI compiles every `.scm` under `queries/` and `fsharp_signature/queries/` against
  its parser; `tree-sitter test` only exercised highlights and locals.
- `scripts/highlight-coverage.sh`: which `highlights.scm` captures no highlight
  test asserts.
- Parsing of several constructs the corpus showed as gaps (39 more of the 4,704
  FSC-valid example files parse clean, none regress): `let inline v = …`
  values, `new : string -> 'a` constructor constraints, a juxtaposed measure
  product on the right of `/` (`m / s s`), `extern` parameters written
  `bool & flag` or without a name, operators and type arguments on properties
  (`member _.(+) a b`, `member x.F<'a> = …`), delegates with named
  parameters, object expressions with no overrides (`{ new A<int>() }`), a
  `let … in` whose body ends in an if/match/lambda/try, and quotations whose
  body spans lines (`<@ … @>` now opens a paren-kind layout scope, which
  also shrinks `parser.c` by 4%).
- Negative test suite under `test/corpus/invalid/`: snippets that are not valid
  F# and must produce an `ERROR` node, using the corpus `:error` attribute.
- `test/fsc-detected.txt` and `npm run check:invalid`: 346 corpus files where
  tree-sitter reports an error at the same line F#'s own parser does, asserted in
  CI. `Parse examples` only warns when a file it expects to be invalid parses
  cleanly, so a grammar that started accepting invalid F# went green; this fails
  by name instead. Files where tree-sitter errors somewhere unrelated (FSharp.Core's
  inline IL, for one) are not listed, and the list is append-only, so a regression
  cannot be cleared by regenerating it.

- `static member val` is now parsed by the auto-property rule rather than
  falling through to the generic member rule with `val` as the method name,
  which mis-nested the declaration that followed it.
- `new (args) as this = ...` on an additional constructor, which previously
  parsed only by accident, as an application of the identifiers `as` and `this`.

### Fixed
- CI installs the tree-sitter CLI version `package-lock.json` locks instead of the
  latest release, and the lock moves to 0.27.0 with both parsers regenerated by it.
  0.27.0 generates `parser.c` differently from 0.26.11, so with CI on "latest" and
  the lock on 0.26.11 every PR failed the generated-parser check while
  `npm run generate` locally reproduced the committed files exactly.
- Constructs that F#'s own parser rejects are no longer accepted:
  an accessibility modifier *after* `abstract` (`abstract public M : int`; the
  modifier is still accepted before `abstract`, which FSC parses and rejects
  later as FS0561), an accessibility modifier on a record field
  (`type R = { private i : int }`), an unparenthesised function type in a
  union case or exception field (`type B = A of int -> int`, which F# requires
  to be written `A of (int -> int)`), and an `as` binding on an object
  expression (`{ new Base() as b with ... }`).
- `npm run generate` now works on Windows. It was a `for dir in ...; do` shell
  loop, which npm hands to `cmd.exe` there, failing with "dir was unexpected at
  this time"; it is now two `tree-sitter generate --output` calls joined by `&&`.
- `as`, `namespace`, `open` and `type` are now reserved words, so they no longer
  fall back to identifiers in positions where the keyword is not valid. This
  makes `let type = 2`, `open` inside a function body, a `namespace` declaration
  after code, and `inherit Base(x) as base` report an error, as FSC does.

## [0.3.11] - 2026-07-30

### Added
- SRTP support constraints and trait calls over several typars:
  `((^a or ^b) : (static member op_Implicit: ^a -> ^b) x)` and
  `when (^t or ^u) : (static member M : string)`.
- F# 7 interfaces with static abstract members (`static abstract member M: 'T`)
  and self-constrained typars (`when IStaticProperty<'T>`).
- Units of measure: juxtaposed products (`kg m / s^2`), negative exponents
  (`s^-1`), rational exponents (`kg^(1/2)`, `kg^(-1/2)`) and quotient chains
  (`m / s / s`).
- `inherit` inside an `interface ... end` body.
- Empty and inherit-only object initializers in additional constructors:
  `new (x) = {}`, `new () = { inherit Base() }`.
- Attributes and `inline` on property accessors
  (`with [<A>] get () = v and [<B>] inline set x = ...`), attributes on return
  types (`let f x : [<A>] int = ...`), `abstract inline`, accessibility
  modifiers before `abstract`, `use (pat: T) = ...`, and a trailing separator
  in an attribute set (`[<A; >]`).
- `#light "off"` / `#light "on"` (the directive with an explicit argument).
- `\UXXXXXXXX` escapes in character literals.

### Fixed
- A trailing `;` or `;;` now terminates a top-level element instead of acting as
  a sequential-expression separator, so `exit 0;;` at end of file — or followed
  by a further declaration — parses.
- `_unicodegraph_long` matched `\u` with eight digits, which the four-digit
  short form already claimed, leaving the long form unreachable.

### Changed
- `measure_quotient` reports a division chain as one node with the operands in
  order, matching FSC's own flat `SynType.Tuple [Type; Slash; Type]` shape. A
  single `/` is unaffected.

## [0.3.3] - 2026-07-27

### Added
- Python bindings for both grammars, published to PyPI: `language()` for
  implementation files and `language_signature()` for `.fsi`, with the query
  files bundled (including the signature set) ([#225]). Closes [#176].
- Go bindings (`go get github.com/ionide/tree-sitter-fsharp`): `Language()`
  and `LanguageSignature()` from one package; tested in CI across the
  three-OS matrix ([#225]).
- Swift bindings via SwiftPM (`Package.swift` building both grammars)
  ([#225]).
- Regression tests for de-indented function expressions ([#133]).

### Fixed
- `#if` directives nested inside another structured directive's branch are
  consumed as stray trivia, keeping the outer `#endif` paired — halves the
  error count on directive-heavy real-world files ([#221]).
- Record updates (`{ q with A = ...; ... }`) accept continuation fields
  indented less than the first field ([#220]).

### Changed
- Dependency bumps ([#214], [#226]).

## [0.3.2] - 2026-07-25

### Added
- Shebang (`#!`) line support ([#213]).
- Dedicated query files for the `fsharp_signature` grammar: `.fsi` files now
  get syntax highlighting and tags — the shared query files reference
  expression-layer nodes the signature grammar does not have, so every query
  file except injections previously failed to load ([#218]).
- Parser edge case tests ([#215]).

### Fixed
- `#if/#else/#endif` handling: directives at positions the grammar has no
  preproc rule for are consumed as trivia, root-level `#endif`, branches
  starting with continuation tokens, and static resolution of the
  module/expression ambiguity ([#204], [#205], [#207], [#208]).
- Offside/indentation: mixed separators and de-indentation rules ([#216]),
  INDENT no longer anchors to a block comment trailing the line ([#206]),
  trailing back-pipe (`<|`) continuations, and property accessors as the last
  member before `and` ([#217]).
- Tokenization: `(*)` is the multiplication operator, not a comment opener —
  including the GLR fork that could derail whole files; match arms glued to
  patterns (`|"A"`, `|(p, q)`); attributes between `type` and the name;
  trailing `;;`; `#indent "off"` consumed as trivia ([#217]).
- Literals and operators: uppercase `F` float32 suffix (`1.0F`); `,` is no
  longer accepted as an operator character (`(,)`); removed a bogus
  backslash line-continuation from `extras` ([#218]).
- More syntax fixes: `use mutable`, generic `new`, dotted operators,
  multi-line `else if`, trailing semicolons ([#200]), classes ([#199]),
  tuple and measure expressions ([#198]), whitespace in attributes ([#197]),
  and other fixes ([#212]).
- Queries: bare/static members are now tagged; the wildcard-parameter
  highlight no longer matches every parameter under vim regex ([#218]).
- Packaging: the `tree-sitter` peer dependency is correctly marked optional
  ([#218]).

### Changed
- Scanner performance improvement: state restores no longer free and
  reallocate per step (~30% faster parsing) ([#209]).
- Dependency bumps ([#210]).

## [0.3.1] - 2026-07-01

### Added
- Highlight unambiguous `query { ... }` custom operations as keywords ([#191]).
- Support for type definitions with multiline generics, trailing semicolons and more ([#181]).
- Tags for bare type declarations ([#179]).
- Doc comments between `(**` and `*)` are now treated as markdown for injection ([#186]).

### Fixed
- Additional F# syntax feature fixes ([#188], [#189]).
- Corrected the test suite for newer tree-sitter releases: removed stale `variable`
  highlight assertions on unit `()` that no query captures.

### Changed
- Updated tree-sitter to support ABI-15 ([#177]).
- Fixed the `Fuzz scanner` CI job: it now checks the real per-language scanner
  paths (`fsharp/src/scanner.c`, `fsharp_signature/src/scanner.c`) and uses the
  correct `fsharp_signature` grammar directory.
- Dependency bumps ([#174], [#178], [#185], [#190]).

## [0.3.0] - 2026-04-16

Initial `0.3.x` release.

[0.3.13]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.12...0.3.13
[0.3.12]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.11...0.3.12
[0.3.11]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.3...0.3.11
[0.3.3]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.2...0.3.3
[0.3.2]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.1...0.3.2
[0.3.1]: https://github.com/ionide/tree-sitter-fsharp/compare/0.3.0...0.3.1
[0.3.0]: https://github.com/ionide/tree-sitter-fsharp/releases/tag/0.3.0

[#133]: https://github.com/ionide/tree-sitter-fsharp/pull/133
[#176]: https://github.com/ionide/tree-sitter-fsharp/issues/176
[#214]: https://github.com/ionide/tree-sitter-fsharp/pull/214
[#220]: https://github.com/ionide/tree-sitter-fsharp/pull/220
[#221]: https://github.com/ionide/tree-sitter-fsharp/pull/221
[#225]: https://github.com/ionide/tree-sitter-fsharp/pull/225
[#226]: https://github.com/ionide/tree-sitter-fsharp/pull/226

[#197]: https://github.com/ionide/tree-sitter-fsharp/pull/197
[#198]: https://github.com/ionide/tree-sitter-fsharp/pull/198
[#199]: https://github.com/ionide/tree-sitter-fsharp/pull/199
[#200]: https://github.com/ionide/tree-sitter-fsharp/pull/200
[#204]: https://github.com/ionide/tree-sitter-fsharp/pull/204
[#205]: https://github.com/ionide/tree-sitter-fsharp/pull/205
[#206]: https://github.com/ionide/tree-sitter-fsharp/pull/206
[#207]: https://github.com/ionide/tree-sitter-fsharp/pull/207
[#208]: https://github.com/ionide/tree-sitter-fsharp/pull/208
[#209]: https://github.com/ionide/tree-sitter-fsharp/pull/209
[#210]: https://github.com/ionide/tree-sitter-fsharp/pull/210
[#212]: https://github.com/ionide/tree-sitter-fsharp/pull/212
[#213]: https://github.com/ionide/tree-sitter-fsharp/pull/213
[#215]: https://github.com/ionide/tree-sitter-fsharp/pull/215
[#216]: https://github.com/ionide/tree-sitter-fsharp/pull/216
[#217]: https://github.com/ionide/tree-sitter-fsharp/pull/217
[#218]: https://github.com/ionide/tree-sitter-fsharp/pull/218

[#174]: https://github.com/ionide/tree-sitter-fsharp/pull/174
[#177]: https://github.com/ionide/tree-sitter-fsharp/pull/177
[#178]: https://github.com/ionide/tree-sitter-fsharp/pull/178
[#179]: https://github.com/ionide/tree-sitter-fsharp/pull/179
[#181]: https://github.com/ionide/tree-sitter-fsharp/pull/181
[#185]: https://github.com/ionide/tree-sitter-fsharp/pull/185
[#186]: https://github.com/ionide/tree-sitter-fsharp/pull/186
[#188]: https://github.com/ionide/tree-sitter-fsharp/pull/188
[#189]: https://github.com/ionide/tree-sitter-fsharp/pull/189
[#190]: https://github.com/ionide/tree-sitter-fsharp/pull/190
[#191]: https://github.com/ionide/tree-sitter-fsharp/pull/191
