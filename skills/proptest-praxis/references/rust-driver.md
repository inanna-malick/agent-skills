# Ecosystem PBT discovery and external Rust `proptest` driver fallback

Apply these harness-discovery and cross-language driver patterns alongside [`SKILL.md`](../SKILL.md) whenever targeting languages beyond Rust/Python/Go, working in C/C++, testing CLI/daemon boundaries, or operating in an environment without an installed property-testing library.

## 1. Check native property-testing libraries first

Inspect the repository's manifests, lockfiles, and local test dependencies before building an external driver:
- **TypeScript / JavaScript (`package.json`):** `fast-check` (`fc.assert`, `fc.property`, `fc.commands` / `fc.modelRun` over `vitest`, `jest`, or `node --test`).
- **JVM (`pom.xml`, `build.gradle`):** `jqwik` (`@Property`, `ActionChain`), `QuickTheories`, or ScalaCheck (`Commands`).
- **BEAM / FP / Scripting:** `StreamData` (`mix.exs`), `PropEr` (`rebar.config`), `QuickCheck` / `Hedgehog` (`.cabal`), `FsCheck` (`.csproj`), `eris` (`composer.json`), `rantly` (`Gemfile`).

When a native shrinking library is already present (or cleanly installable inside the ephemeral workspace), write the state-machine and `alpha(c) == model` properties directly in that library—enforcing per-trial `TempDir` creation *inside* each trial body rather than outer test-suite hooks. When running inside a multi-agent campaign, file an environment request ticket (`<campaign-dir>/requests/env-<id>.md`) rather than installing toolchains inside the module tree; when running standalone, keep external build artifacts and a small `run-ci` log-redirect wrapper isolated under `/tmp/<repo>-driver/` outside the repository checkout.

## 2. Fast C/C++ shared-library and external Rust `proptest` drivers

Whenever the target language has no property-testing library available (C, C++, Lua, SQL, shell, offline Node/Ruby/PHP/JVM checkouts) or the unit under test is a compiled library, binary, or local service, drive the target from outside the repository using the fastest transport that fits the domain:

1. **Sub-second C / C++ shared library + Python `ctypes` / `Hypothesis` (`0.3s` compile, ideal for shortlex and stateless/tree APIs).**
   Compile target leaf `.c`/`.cc` files directly into a disposable shared object (`cc -std=c99 -O2 -fPIC -shared leaf.c -o /tmp/<repo>-driver/lib.so`) and bind functions via Python `ctypes` (setting explicit `argtypes` and `restype`). Exhaust tiny input/AST domains in shortlex order (`itertools.product` over `0..=3` steps in `< 0.1s`) and run `Hypothesis` or seeded state traces against Python reference models (using list-of-pairs rather than `dict` when duplicate keys are legal). Run extracted standalone C regression tests (`check.c`) against **both** standard C CI library profiles—`-O1 -g -fno-omit-frame-pointer -fsanitize=address,undefined` and `-O2 -DNDEBUG`—compiling the library under `-O2 -DNDEBUG` while keeping `check.c`'s assertions active (or using explicit `if (...) return 1;` checks so `-DNDEBUG` never elides the test itself).

2. **In-process Rust `proptest` ABI (`cc::Build` / `extern "C"`, `100,000+` stateful transitions/s).**
   Create an isolated `/tmp/<repo>-driver-<module>/Cargo.toml` (`name = "driver_<module>"`, `proptest = "1"`, `serde_json = "1"`) with a per-snapshot `CARGO_TARGET_DIR` (or unique crate names when seeding from a prebuilt dependency cache, never sharing one output binary path across baseline and mutated C builds). Verify against standard C/C++ debug and release CI profiles:
   - **Debug CI profile:** `-O1 -g -fno-omit-frame-pointer -fsanitize=address,undefined` (`ASAN_OPTIONS=abort_on_error=1`, `UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1`), redirecting verbose runner output to `/tmp/driver.log` and inspecting compact `(file:line, seed)` frames so FFI bindings, small-scope inputs, and candidate patches run cleanly without leaks or undefined behavior.
   - **Release CI profile:** compile the C/C++ library under `-O2 -DNDEBUG` while keeping Rust `prop_assert_eq!` / test checks active to confirm identical behavior under release optimizations and elided library `assert(...)` macros.

3. **Persistent line-delimited JSON `stdin`/`stdout` worker (`2,000–10,000` trials/s for interpreted/VM runtimes).**
   Avoid spawning a fresh interpreter per trial when testing Python, Node, Ruby, PHP, Lua, or JVM modules without native PBT libraries. Spawn *one* warm child process (`Command::new(...)` with `Stdio::piped()` and `env_clear()`) running a `25`-line loop that reads one JSON-encoded `Vec<Op>` trace per line from `stdin`, constructs a fresh concrete `sut` (and fresh per-trial temporary directory when stateful on disk), executes the operations, and writes one JSON line of `(steps_out, alpha_sut)` to `stdout`. Wrap the handle in a small Rust struct that respawns the worker cleanly if an unhandled exception or exit closes the pipe mid-shrink.

4. **Per-trial CLI or local client-handler driver (`CLI binaries, daemons, multi-binary pipelines`).**
   Materialize the initial `BTreeMap<RelPath, Entry>` in a fresh per-trial `TempDir` (`fixture_dir/d0/d1/work` with sibling `fixture_dir/a`, `fixture_dir/d0/a`), invoke the target binary with `env_clear()` and `.current_dir(&work)` (or exercise request-response pairs through the project's client or handler bound to `127.0.0.1:<ephemeral_port>`), and compare `(status, parsed_output, snapshot_tree(fixture_dir.path()))` directly against `model`.

## 3. Zero-footprint native regression test

Treat the external driver strictly as a discovery and shrinking engine. Once shrinking reaches a minimal `2–5` step counterexample, translate that deterministic case into a small, dependency-free unit test in the target repository's own native language and test runner (`15–30` line C `assert()` / Unity test wired into `ctest`/`Makefile`, `node:test`, `RSpec`/`Minitest`, `PHPUnit`, `JUnit`, `pytest`, `go test`) and verify pre-fix `Red` and post-fix `Green` directly inside the target repository with zero external driver files added to the tree.
