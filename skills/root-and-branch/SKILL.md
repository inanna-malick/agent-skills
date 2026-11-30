---
name: root-and-branch
description: "Trace defects upslope to their shared architectural cause across internal and upstream repositories, pan sibling paths via generative syntactic habits, hammer candidate fixes against property suites, and eliminate whole bug classes—scaling structural refactor depth (ΔConcepts <= 0, |Type| == |ValidStates|) to maintainer latitude."
---

# Root and branch: closing whole bug classes across sibling surfaces

Proving a defect exists takes a single counterexample; shipping a fix—especially across a state-bearing or boundary-enforcing surface—serves as an implicit promise that *every* sibling path sharing that broken invariant has been hardened. Unsteered minimal-diff reflexes confuse silencing one failing test via a small diff with fixing the broken invariant, leaving parallel call sites exposed and risking regressions where coupled invariants interact. Treat every confirmed defect—whether in an upstream open-source repository or a codebase your own team maintains, across C/C++, Go, Python, Rust, TypeScript, or JVM/VM runtimes—as **placer gold washing down from an upslope vein**: trace the vein to its shared architectural cause, pan the workspace for the generative syntactic habit that produced it, close every sibling path across the surface, and calibrate *only* cross-module or public-API refactor invasiveness to maintainer latitude.

Select and combine the lenses below whenever repairing defects, consolidating multi-case campaign findings, reviewing patches, or refactoring a subsystem.

## 1. Upslope dataflow and generative syntactic-habit panning

- **Trace `produce -> representation -> consume` upslope:** step above the failing helper across module boundaries (checking whether callers *already* pass a length or context argument that a leaf implementation silently ignores!), watching for **internal `stringify -> reparse` roundtrips**, **non-injective delimiter concatenation** (`format!("{ns}:{key}")` colliding `("a:b", "c") == ("a", "b:c")` without length prefixing), and split state where two maps or caches track one fact independently.
- **Grep the verb rather than the noun:** searching for a type or function name finds only direct callers; fragile idioms repeat across sibling packages under unrelated names:
  - *Silent fallback and partial-I/O masking:* `unwrap_or_default()`, `.ok()`, `let _ =`, `BufWriter` `Drop` flush loss (Rust); ignored `err`, short `Read`, `LimitReader` `EOF` ambiguity (Go); unchecked return codes or `off += snprintf(buf, cap, ...)` advancing past `cap` on truncation (C/C++); bare `except:` / `catch` or raw FFI/extension exceptions escaping wrapper hierarchies (Python/TS/PHP).
  - *Stringly-typed and container-coercion habits:* `.contains(`, `strip_prefix(`, `strncmp` prefix-length drift, regex `/...$/` matching before trailing `\n` instead of exact end-of-string `\z`, dynamic map merges that re-index integer-string keys `"0"`/`"5"` or collapse empty `{}` with `[]`, and leading-byte trimming executed prior to length checks.
  - *Exhaustiveness wildcards, runtime assertions, and sentinels:* `_ =>` (`E0004`), `..` (`E0063`), `default:` (`-Wswitch-enum`), production-elided `assert(...)` / `debug_assert!(...)` used as input guards (`-DNDEBUG`, `python -O`), stored shadow flags (`is_valid`), and **in-band sentinel flattening** (`0`, `""`, `false`, `NaN`, `-1` cast to `SIZE_MAX`).

## 2. Universal sibling closure and calibrated refactor radius

Separate **surface coverage** (always `100%` of live sibling paths) from **architectural invasiveness** (scaled to ownership), recording negative sweep exclusions in local notes rather than forcing artificial abstractions:
- **Upstream / external repositories:** close *all* swept sibling paths behind existing public signatures, wire formats, and package-layer DAGs (`Cargo`/`Go` workspaces, `import-linter`, `deptrac`, Bazel visibility)—centralizing validation or projection once on the internal leaf carrier so downstream wrappers simplify (`ΔConcepts <= 0`)—and note wider public-type alternatives concisely when full elimination crosses semver boundaries.
- **Team-owned / high-latitude codebases:** eliminate the representation split at the root via concept deletion, carrier tightening, and **inverting tangled dependency arrows** into a shared leaf package. Check **10,000-foot product reality** first (Brooks's essential vs. accidental complexity): if—and only if—a mechanism demands its **third compensating adapter or special-case flag** and product authority is reachable, pause to ask one concise two-line question so obsolete scaffolding gets deleted rather than memorialized in types.

## 3. Cognitive simplicity (`ΔConcepts <= 0`), boundary prisms, and `∀α` parametricity

- **Working-memory simplicity (`ΔConcepts <= 0`):** judge simplicity by **what a maintainer must remember manually**, never by raw declaration count—overloading a slice, integer sentinel, or map keyspace (mixing positional `int` indices with string IDs `"0"`) increases conceptual entropy even with zero new types.
- **Capability narrowing and `∀α` relational parametricity:** pass minimal read-only projections rather than `&mut Context` god-objects, and parameterize structural passes, routers, caches, and containers over unconstrained type parameters `<Item>` or ghost brands `<'id>` (Wadler's Free Theorems) so structural code cannot inspect or forge inner values.
- **Section–retraction prisms (`parse` / `encode`) and typed unparsing:**
  - Construct validated carriers once at the door (`#[serde(try_from)]` newtypes in Rust, opaque structs in C, unexported-field structs with `ParseX` in Go, constructor-guarded `@dataclass(frozen=True)` in Python, discriminated unions in TS) satisfying `parse(encode(v)) == Ok(v)` (distinguishing strict canonical `encode(parse(r)?) == r` from normalizing `encode(parse(r)?) == norm(r)`), and swap 85%-complete hand-rolled scanners for standard AST/parser crates (`tree-sitter`, `sqlparser`, `urllib.parse`, `serde`).
  - Dualize parsing with **typed unparsing into parameterized sinks** (parameterized SQL, URL builders, explicit `--` end-of-options `argv` vectors).

## 4. Generative patch hammering, integration canaries, and isolated diff hygiene

- **Hammer fixes against property suites and full cross-package integration suites:**
  - Replay the module's property suite across thousands of generated scenarios against `target_sha` + the candidate fix (via `TARGET_ROOT` for external drivers, or by running the property test target on a clean copy of `target_sha` with the candidate diff applied) so multi-branch fixes introduce zero regressions.
  - Before sweeping *"convert error-throwing plugin/validator into soft diagnostic return"* across a registry, **run the full workspace integration suite** (purging cached DI/build state between runs): integration tests often configure one concrete plugin as an error-propagation canary, and white-box unit tests may pass local fixtures directly to internal helpers below public entry guards.
- **Isolated equivalence-class patches (`git apply --check`) and scoped baseline pruning:**
  - When consolidating multiple campaign findings into `K` single-decision PRs or maintainer notes, decouple cross-track hunks on shared files so every patch applies cleanly in isolation onto `target_sha` (`git apply --check` with zero context drift).
  - Partition static-analysis baseline removals per isolated patch (stripping baseline hunks when assembling a combined test tree and regenerating once), and **always follow any baseline-pruning step with a full read-only static-analysis check** covering modified and newly added test files—never running source-mutating auto-fixers across untouched files.

Use [`references/methods.md`](references/methods.md) when grounding these type-design, boundary-prism, and decomposition principles.
