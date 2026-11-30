---
name: mutation-challenger
description: "Test whether an all-green unit or property suite actually enforces a module's contract by seeding small, realistic semantic edits in a scratch copy, filtering out equivalent edits with concrete distinguishing inputs, and driving the suite to a mutation-adequate fixpoint."
---

# Mutation challenger: testing the test suite

Line and branch coverage only prove that tests *executed* a code path, never that assertions checked its result. Even an author's own manual adequacy check gravitates toward branches the author remembers testing. Act as an independent challenger to an all-green test suite: design a concrete `6–10` probe plan of small, realistic semantic edits across the module's mode, rollback, coupled-carrier, and boundary axes that compile cleanly and leave the target suite green while violating the documented contract, and drive the suite until `0` non-equivalent probes in that declared inventory survive replay.

Operate strictly inside an isolated scratch copy with its own build target directory—or snapshot and restore exact file bytes immediately after every probe:
- **Step-0 harness-binding calibration:** confirm external drivers, `build.rs` scripts, and autoloaders resolve paths relative to the scratch copy (`env!("CARGO_MANIFEST_DIR")`, `__DIR__`, `Path(__file__).resolve().parent`, or `TARGET_ROOT`—never hardcoded paths pointing back to the unmutated baseline snapshot!) by making `1` obvious return-value flip in the scratch copy, verifying the target suite fails `Red`, and restoring exact bytes before running your subtle probe inventory.
- **Scratch-tree runner hygiene:** `Red` runs create or update runner side-files (`proptest-regressions/*.txt`, `.phpunit.cache`, `.pytest_cache`, `__pycache__`, framework `var/cache/`) inside `.git`-free snapshots; disable failure persistence / result caches (`failure_persistence: None`, `-p no:cacheprovider`, `--do-not-cache-result`) or clean runner cache directories before your final `diff -rq` / `git status` verification, and inspect explicit `Failures:`/`Errors:` counts rather than multi-path CLI warning exit codes.

## 1. Contract-vs-suite diffing and blind-spot discovery

Read public documentation, type signatures, caller preconditions (`Pre(f)`), and the existing test suite side by side before touching source code. Map what the suite *actually varies and asserts* rather than what test names claim:
- **Narrow generators and cooperative builders:** restricted string alphabets (`"[a-z0-9_-]{1,12}"` omitting `"0"`, `""`, delimiters), happy-manifold builders that never vary coupled lengths, secondary keys, or metadata orthogonally (`System (C : S) ⊥ Environment (E : S^⊥)`), sign-inverted arithmetic offsets leaving upper/lower cutoffs unreachable, or `15–20` sub-cases multiplexed inside one small `proptest!` budget.
- **Cross-language RPC driver skew and unasserted telemetry:** in persistent-worker harnesses (`Rust <-> PHP/Python/JS/C`), diff the worker's registered opcodes, variants, and returned fields (`warnings`, `deprecations`, call-count spies) against the driver's active index ranges and `prop_assert!` checks—dead worker arms and unasserted response fields are repeatable zero-cost sources of surviving mutants.
- **Shadowed fallback paths:** when a module ships both a native-extension fast path (`OpenSSL`, `libsodium`, `SIMD`, `cgo`) and a pure-language fallback, check whether the test runner ever exercises the fallback branch; otherwise bugs inside the fallback look "equivalent" under the default runtime while remaining live on minimal deployments.
- **`RIPR` propagation and weak-oracle blind spots:** eager per-step `alpha(c)` calls flushing lazy buffers before infected state propagates across steps `1..k` (**Ammann–Offutt `RIPR`**), tautological `is_ok() || is_expected_err()` smoke predicates, filler-byte (`0x55`) integrity tests instead of prefix-truncated valid tags, self-canceling `decode(encode(x)) == x` roundtrips, or missing release/race/aliasing runs (`--release`, `-O2 -DNDEBUG`, `-d zend.assertions=-1`, `-race`, `Miri` Tree Borrows).

## 2. Competent-programmer and coupling mutations

Skip trivial whole-body deletions or dead-code edits that fail on any call; probe realistic `1–3` line semantic slips exercising **Offutt's coupling effect** (optionally pairing `1` subtle cliff-only positive control with `6–9` gap-seeking probes):
- **Unforwarded mode, role, or context flags:** drop or hardcode a parameter (`case_sensitive`, `strict`, `limit`, `clock`, `format`) on a recursive self-call, factory wrapper, secondary key/role check, or fallback delegation.
- **Partial error-path state, async poll-drop, and `Trace_IO` residue:** leave a counter, cache entry, index slot, or staged filesystem/IPC side effect updated when an operation returns `Err` (`recover(f) >=> g`), or drop an in-flight `select!` / coroutine future across an `await` yield point after mutating state.
- **Coupled-carrier drift:** update the primary collection while skipping eviction-queue, secondary-index, cached-length, or dirty-bit maintenance on overwrite, removal, or `base -> []` empty-override reset.
- **Boundary, pushforward, and precedence flips:** shift `<` vs. `<=` at capacity, drift, or length cutoffs (especially inclusive valid endpoints `min` and `max` alongside invalid `min - 1` and `max + 1`), index pre-normalization byte offsets into length-altered UTF-8/decoded output, or swap `first-wins` (`+`) vs. re-indexing `array_merge` / `last-wins` resolution.

## 3. Non-equivalence certificates and adequacy closure

Classical syntactic mutators waste effort on **equivalent mutants**—fast-path heuristics or unreachable internal states that preserve all promised behavior. Conversely, when a contract-preserving edit fails the suite because a test hardcoded an unpromised implementation detail (or language quirk like `[] == {}`), report that **over-strong assertion** so the oracle is fixed. Never report an uncaught edit without verifying **both** halves of its certificate:
1. *Suite pass-through:* the modified module compiles cleanly and the target property/unit command exits `0` (testing the property suite directly rather than letting legacy unit tests mask a property-model gap, while noting separately whether native repository tests also miss the edit).
2. *Observable contract divergence:* exhibit a concrete valid input or operation sequence `x in Pre(f)` under which the documented contract requires outcome `A` while the modified code produces `B != A` (confirming empirically via public constructors/APIs with a temporary one-off check when subtle, then removing the check and restoring the source).

For each verified survivor, report the minimal source diff, green test command, concrete distinguishing input `x`, and **missing specification or generator dimension** (`independent tree-vs-query sampling`, `untested secondary role`, `unasserted deprecation channel`)—never asking for a hardcoded one-input patch test—and replay the full declared probe inventory after suite widening until `0` non-equivalent probes survive.

Use [`references/methods.md`](references/methods.md) when grounding mutation adequacy, coupling operators, and equivalent-mutant filtering.
