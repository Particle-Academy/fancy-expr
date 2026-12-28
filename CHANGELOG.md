# Changelog

All notable changes to this package are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

This package is pre-1.0: **breaking changes land in MINOR releases**, so the
version number is not a compatibility promise until 1.0. Every breaking entry
says what a consumer has to DO, not merely what moved.

## [Unreleased]

### Security

- Patch the Vite development dependency tree for GHSA-p4f5-76q4-ffq7; dev-server only; the published package is unchanged.

### Changed

- Tests: the fancy-conformance pin moved from 0.71.0 to 0.72.0 (dev-only). No runtime change; nothing to do.
- Tests: the fancy-conformance pin moved from 0.70.0 to 0.71.0 (dev-only). No runtime change; nothing to do.
- Tests: the fancy-conformance pin moved from 0.64.0 to 0.70.0 (dev-only). No runtime change; nothing to do.
- The fancy-conformance pin moved from 0.62.0 to 0.64.0 (dev-only, no runtime change).
- **CI: the lab-certificate gate verifies against the lab's rotated key list.**
  The lab's first signing key is retired: certificates it already issued still
  verify, and nothing new it signs ever can. Consumers do nothing.

- **Releases need a lab-run certificate.** `publish.yml` gains a read-only
  `lab-certificate` job that every publishing job needs: a tag is published only
  when the fancy-labs lab has certified that exact version and commit. Consumers
  do nothing; this changes how releases are cut, not what the package does.
- Rebranded the display name to Fancy Dev Kit (README and package description). Package names, the npm scope, URLs and the `fancy-ui` MCP id are unchanged.
- **Docs:** `AGENTS.md` is now the guide to using this package (install, its entries on the Fancy MCP catalog server, API essentials, traps), and it ships in the package. The contributor notes it held moved to `CONTRIBUTING.md`, and `CLAUDE.md` is now a symlink to it. The README points to the MCP server and to `AGENTS.md`. No code changed; nothing to do.
- CI: re-pin org third-party allowlist to 2614224
- Conformance fixtures 0.62.0: the `expr/evaluate`, `expr/references` and `expr/limits` rows are now pinned at fancy-conformance 0.62.0 (was 0.35.0) in all three legs: the npm and Composer dev pins, `PINNED_SUITE_VERSION` in each suite, and the Python CI checkout ref. Test-only; no runtime change, nothing to do.

## [0.2.0] - 2026-10-27

### Added

- **Every parse failure carries a stable code**: `EXPR_SYNTAX`, `EXPR_TOO_LONG`
  or `EXPR_TOO_DEEP` -- `ExprSyntaxError.code` in TypeScript and Python,
  `ExprSyntaxError::$errorCode` in PHP (Exception already owns an integer
  `$code`). Branch on the code; the message may change. The limits are exported
  as `MAX_EXPRESSION_BYTES` (8192) and `MAX_EXPRESSION_DEPTH` (64), and
  `ExprErrorCode` as a type in TypeScript and Python.

### Changed

- **Tests only:** the pinned fancy-conformance fixture set moved 0.22.1 ->
  0.35.0 in all three legs, and each leg's conformance test now runs the
  `expr/limits` table (27 rows) from the pinned package -- 27/27 in TypeScript,
  PHP and Python. `expr/evaluate` and `expr/references` are unchanged at
  0.35.0. Nothing a consumer installs changes; do nothing.

### Fixed

- **`CHANGELOG.md` is now in the published tarball.** `files` did not whitelist it, so npm never shipped it — and this package puts breaking changes in MINOR releases and tells you in the README to read the entry before taking one. The instruction existed for the author, who has the file, and not for the consumer, who is the only one being instructed. Nothing for you to do; the file simply arrives from this release on.

### Security

- **Input length and nesting depth are now bounded** (GRAMMAR.md "Limits",
  conformance suite `expr/limits`). The parser is recursive descent and had no
  bound, so `((((...` from an end user or an agent overflowed the stack:
  4000 nested parentheses -- 8001 bytes -- threw `RangeError` in Node and
  `RecursionError` in Python, and a 4000-term sum parsed fine and then
  overflowed while being EVALUATED. Neither is `ExprSyntaxError`, so a host
  validating expressions at save time crashed instead of refusing. PHP's stack
  happened to hold at that size. Now an expression over 8192 UTF-8 bytes is
  `EXPR_TOO_LONG` (checked before tokenizing) and one deeper than 64 levels is
  `EXPR_TOO_DEEP` (checked during parsing, before the recursion that would
  overflow). Messages no longer quote more than 120 characters of the
  expression.

  **Possibly breaking, and what to do:** an expression over 8 KiB or nested past
  64 levels that used to evaluate now throws `ExprSyntaxError`, which every
  caller already handles as "invalid". Nothing realistic is that deep -- 64
  levels is 63 nested parentheses or a 64-term `+` chain -- so unless you
  generate expressions mechanically, do nothing. If you do, keep a generated
  `+` chain under 64 terms. `ExprSyntaxError`'s constructor gained an optional
  trailing parameter; existing calls are unaffected.

- Update Vitest to 4.1.12 for security fixes; dev toolchain only, nothing to do.

- **The `allowlist` job in `publish.yml` now caps its token to
  `contents: read`.** It was the only job in that file without a
  `permissions:` block, so it inherited the repository default (CodeQL
  `actions/missing-workflow-permissions`, alert #2). Capped PER JOB rather than
  workflow-wide on purpose: the npm and PyPI jobs need `id-token: write` for
  Trusted Publishing, and a workflow-level `contents: read` would have read as
  the safe choice while breaking every release. **Nothing for a consumer to do.**

- `source-map-js` is pinned forward to `^1.2.2` via `overrides`. Versions up to
  1.2.1 allow an event-loop denial of service through indexed source-map section
  offsets, and it arrives here transitively through the build toolchain.
  **Nothing for a consumer to do, and no runtime change**: an npm package does
  not ship a lockfile, so this governs builds OF this repo, not anything
  installed FROM it. Recorded rather than left silent because the override it
  sits beside — `shell-quote` `^1.9.0`, added for an earlier advisory — was
  carried with no note of why, and had drifted back inside the vulnerable range
  before anyone looked.
- **Dev toolchain only — no runtime change, nothing for consumers to do.** The
  lockfile now resolves `vite` 8.3.5 (was 8.2.2), whose bundled
  `launch-editor` fixes GHSA-587h-7wmj-h5pm (HIGH, `fs.existsSync()` check
  bypassable on Windows), GHSA-698v-4r3x-3vcv (`escapeCmdArgs()` omits `%`
  escaping on Windows) and GHSA-r825-w8mm-5pxw (editor CLI flag
  misinterpretation). `vite` is only reached through the test/dev toolchain
  and the published package does not ship our lockfile, so the exposure was
  this repo's own dev server.

## [0.1.1] - 2026-08-26

### Changed

- **Re-released through CI so `latest` carries provenance.** No code changed
  between `0.1.0` and this; the tarballs are the same package.

  `0.1.0` was published from a laptop to claim the npm name, because OIDC
  publishes to an *existing* name and cannot create one. A laptop publish
  carries **no attestations** — provenance is signed from OIDC inside CI, which
  could not run until the name and its Trusted Publisher existed. `0.1.0` is
  therefore the only version of this package that will ever lack provenance,
  and it stays on the registry: published versions are never unpublished.

  *Consumer action: none.* Take `0.1.1` if you want the signed artifact;
  `0.1.0` is byte-identical in behaviour.

  **A note on reading npm's errors, because one of them misled this release.**
  The first CI attempt failed with *"cannot publish over the previously
  published versions: 0.1.0"*, which was taken as proof that OIDC had
  authenticated — npm appearing to reject the version rather than the
  credentials. It is not proof: that check is answered from the read side. The
  next attempt, at a version that did not yet exist, got `E404` on the `PUT`
  instead — the actual signature of a missing Trusted Publisher. Two errors,
  one cause, and the more reassuring one came first.

## [0.1.0] - 2026-08-26

The first release. Nothing was published before it, so everything below is new
and there is no upgrade to plan.

### Added

- **The Python implementation** (`fancy_expr`), the third and last, written
  against the published rows and `GRAMMAR.md` rather than against either
  sibling. It passes **48 of 48** with nothing skipped — including `0904`,
  the row PHP cannot express.

- **`references(expression)` — what an expression READS**, in all three
  runtimes. The root identifiers it needs, unique and sorted, answered with no
  data and no evaluation. A malformed expression throws exactly as `parse` does.

  This is the second half of *"a node that cannot fire correctly can never be
  saved"*. `parse` catches an expression that is not **syntax**; `references`
  catches one that is valid syntax **reading a name that will never exist**.

  It came from a field report: `{{ $now }}` rendered as nothing, because a `$`
  root reads to an author as *engine-provided* and agents reach for `$now` /
  `$today` / `$index` the way they reach for the ones that exist. A real
  document shipped titled `"Deal List Export -"` with the date silently
  missing. The reporter's own framing is the one that made this possible — an
  unknown `$` root is detectable at PARSE time in a way `in.genuinely_absent`
  is not.

  **The allowlist is the host's, never this package's.** `$json`, `$input` and
  `$props` are real in one host and meaningless in another, so a list here would
  be wrong for every consumer but one:

  ```ts
  const unknown = references(expr).filter((r) => !provided.has(r));
  if (unknown.length) throw new Error(`No such value: ${unknown.join(", ")}`);
  ```

  The same list also refuses a node id that is not a direct predecessor, which
  was the second reported shape. It deliberately cannot catch `in.output` — a
  real root with a field that node never emits — and the suite manifest says so.

- **CI, with all three suites as required jobs** plus `ruff` and `mypy --strict`
  on the Python side. A language whose suite does not run is a language whose
  agreement with the other two is a claim rather than a test result.

- **The PHP implementation** (`FancyExpr\Expr`), written against the published
  `expr/evaluate` conformance rows rather than against the TypeScript source.
  Same grammar, same table, same verdicts.

- **`.length`**, the one pseudo-property, on arrays and strings. It is
  load-bearing rather than convenient: `[]` is truthy in this grammar, so
  without `.length` there would be no way to ask whether a collection is
  *empty*. Objects deliberately have none.

### Fixed

- **`py.typed` was missing**, while `pyproject.toml` declared
  `Typing :: Typed`. Metadata claiming something the wheel did not back: a
  consumer running mypy against the installed package got
  `cannot be type checked due to missing py.typed marker` and **no type
  information at all**, from a package advertising it.

  Six of the kit's eight Python packages ship the marker. The two that did not
  are `fancy-conformance` and `fancy-expr` — the only two where Python lives in
  `python/` rather than at the repository root. The same polyglot blind spot
  that hid the PyPI gap, one layer down.

  It passed locally because `mypy_path = src` type-checks the SOURCE. Only CI,
  running against the installed package, asked the question a consumer asks.

- **`GRAMMAR.md`'s EBNF was missing the `multiplicative` production entirely**,
  while both shipped implementations parsed `*` and `/` and conformance row
  `0704` (`(1 + 2) * 1 === 3`) requires them.

  This is the more dangerous of the two spec-versus-code contradictions this
  package has had, and it points the wrong way: a port written faithfully from
  the specification alone would have rejected a valid expression and failed the
  table, with the **table right and the specification wrong**. Found while
  starting the Python port, which is exactly when it would have bitten.

  The arithmetic section now also states `/` by zero yielding `null` (infinity
  cannot survive the JSON round trip these expressions live in) and a comparison
  with an absent operand yielding `false` rather than an error.

### Changed

- **`composer.json` moved from `php/` to the repository root**, with `psr-4`
  pointing into `php/src/`. Packagist reads only the root manifest, so the
  subdirectory version would have been invisible to it — the package would have
  been unfindable while looking correct in the tree. This matches the
  `fancy-conformance` polyglot layout.

  *Consumer action: none.* Nothing was published from the old layout.

### Security

- **`esbuild` forced to `^0.28.1` via an npm `override`** (GHSA-g7r4-m6w7-qqqr,
  low). `tsup@8.5.1` still declares `esbuild: ^0.27.0`, so the real fix — the
  dependency that pulls it shipping a patched range — does not exist upstream
  yet. Eight sibling repos in the kit carry the identical override for the same
  reason; all of them drop it the moment tsup ships `esbuild >=0.28.1`.

  Build-time only, and `npm ls esbuild` reports `0.28.2 overridden`.

  *Consumer action: none.* `esbuild` is not in this package's dependency tree —
  it only builds the tarball.

### Notes

The PHP port failed **exactly one row** on its first run — `0904`, that an
object has no `.length` — and the row, not the port, turned out to describe the
limit: `json_decode('{}', true)` and `json_decode('[]', true)` produce the
identical value in PHP and `array_is_list()` calls both a list, so an *empty*
object is not distinguishable from an empty array. Skipped for PHP with the
reason attached, and `0906` now pins the same rule with a non-empty object that
all three languages can express. That is the spec-first order doing the job it
was adopted for.

### Also in this release

- `GRAMMAR.md` — the specification, published **before** any implementation.
- The TypeScript implementation: tokenizer, parser and evaluator, plus
  `parse()` separable from `evaluate()` so a host can ask *"is this expression
  valid?"* with no data — which is what makes a node carrying a broken
  expression rejectable at **save** time rather than discovered mid-run.
- Discrimination tests covering the semantics a plausible-but-wrong port would
  get wrong, per language: native truthiness, coercing equality, `&&`/`||`
  returning booleans, and (in Python) `True == 1`.

[0.1.1]: https://github.com/Particle-Academy/fancy-expr/releases/tag/v0.1.1
[0.1.0]: https://github.com/Particle-Academy/fancy-expr/releases/tag/v0.1.0
