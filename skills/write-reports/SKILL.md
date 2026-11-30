---
name: write-reports
description: "Compress counterexamples, bug reports, pull requests, and engineering notes into small, verifiable artifacts calibrated to a maintainer's decision space and API contracts. Use when drafting bug reports, pull requests, design tradeoff notes, contributor handoffs, or test summaries."
---

# Write Reports

A great technical report has the clarity of a four-line mathematical counterexample: a maintainer who has never seen your exploration transcript, generator, or reference model can run or trace the minimal case in seconds, see the exact contract or invariant that disagreed, and make a concrete engineering decision. Asking a long debugging session to summarize itself invites ruled-out hunches and partial-credit narration; **draft the outward report from scratch in a fresh context**. Keep exploration logs, workspace wrappers, and intermediate runs on disk—and when invoked standalone after a multi-turn investigation, distill verified facts (`target_sha`, minimal repro, root cause, swept sibling paths, candidate diff) into a concise scratch note and spawn a fresh-context subagent (where supported) holding only this skill, that note, and the checkout so the reader spends attention strictly on decision-relevant evidence.

Select and combine the lenses below as the audience, venue, and topic require.

## 1. Fresh-context verification, inline literal counterexamples, and `Δ = 1` witnesses

- **Distrust handoff scratch prose; verify directly against `target_sha`, `git diff`, and raw `Red` output:**
  - Even when consolidated `diff -u` patches apply cleanly with zero context drift (`git apply --check`), handoff scratch notes routinely retain refuted early hypotheses (`>` vs. `>=`, static-analyzer warnings misremembered as runtime type errors, stale `file:line` numbers, or nonexistent sibling paths).
  - Read the unpatched lines at `target_sha`, inspect the exact diff hunks, and **run the greenfield regression test pre-fix (`Red`) and post-fix (`Green`) before writing a single prose claim**—dropping any sub-claim whose test passes pre-fix, and **executing the report's inline fenced code snippet independently** so wrapper vs. inner-method error handling matches `1:1`.
- **Decision space and inline literal counterexamples:**
  - Lead immediately with the concrete function, **exact literal input** (`{"a":1,"A":2}` rather than *"an object with two keys differing in case"*), observed vs. expected output, and an inline `10–25` line standalone witness (when a committed regression file covers a wide parameterized/table-driven sibling matrix of `100+` lines, inline one representative `10–20` line `Δ = 1` pair in the report body and cite the committed test file for the full matrix).
  - Use flat, plain-prose titles stating the component and broken invariant (`SelectionMap: equal values produce different hashes`), re-projecting internal model notation (`alpha`, `RepInv`, uninterpreted sort names, workspace wrapper paths) back into the repository's native domain vocabulary.
- **Pearl / Woodward single-intervention counterfactuals (`Δ = 1`):**
  - Strip away every incidental operation until a **`1`-minimal (`ddmin`)** deterministic case remains at the exact API boundary whose contract was established, using **literal boundary integers rather than newly introduced patch constants** (`SUT::NEW_MAX + 1`) so unpatched `Red` fails on the behavioral assertion rather than an undefined symbol.
  - Whenever a valid baseline exists, place a **passing control call (`do(X = x_0)`) directly above the failing call (`do(X = x_1)`)** on an independent fresh instance across identical published APIs, holding all exogenous setup invariant so valid API usage and causal attribution are legible at a glance.
- **Clean-room `compose.yaml` concept reduction (`multi-process boundaries`):**
  - When a defect crosses process, network, or database boundaries beyond an in-process unit test, replace custom mock servers, shell wrappers, and inline heredocs with unmodified upstream service images, declarative `extra_hosts:`, `:ro` bind-mounts, `network_mode: none` for local/CLI targets, and a single `docker compose up --build --abort-on-container-exit --exit-code-from repro` command driving a `50–80` line native driver (`repro.rs`, `repro.py`, `repro.go`) asserting both `[control]` commutation and the failing divergence.

## 2. Claim scoping, native contributor footing, and repo-native staging

- **Scope claims to executed evidence; caller contracts vs. caller habits:**
  - Match every claim to what the test actually executes across debug and production/release (`--release`, `-O2 -DNDEBUG`, `python -O`, `Miri`, `-race`) profiles.
  - Separate documented caller preconditions (`Rely` obligations) from incidental habits of current callers (`cited` when inspected, `unverified` otherwise), and group co-originating sibling fixes sharing one invariant while splitting unrelated subsystems into independent single-decision branches.
- **Inhabited contributor footing (`incluing`) and executable cross-family triage:**
  - Adopt the repository's native terminology, commit conventions, and technical register directly—never opening with self-conscious *"not a domain insider"* disclaimers or process commentary about untouched checkouts. Express domain humility *structurally*: inspect `git log` and pinned tests before calling asymmetric behavior a bug, cite existing in-tree tests directly when they already illustrate a corner, and frame genuine legacy-compatibility or design trade-offs as concise specification questions.
  - Approximate upstream maintainer triage before finalizing any deliverable using a **heavily skeptical fresh-context verifier**—run on an orthogonal model family (such as `DeepSeek`) when available to break self-preference bias, read-only on your checkout and executing inside a disposable clone: have the verifier **read the report cold alongside project docs, execute every command across debug and release builds, check upstream parser/caller preconditions and sibling sites, downgrade ordinary correctness bugs out of `out/maintainer/` queues whenever upstream boundaries block cross-domain reachability, and confirm `1:1` parity between prose and observed execution**.
- **Contributor etiquette, scoped baseline pruning, and local branch staging:**
  - Sample recent maintainer commits to match commit-message format, code style, backward-compatible deprecation patterns (optional config fields or variadic shims), and project templates (`CONTRIBUTING.md`, `SECURITY.md`, `AI_POLICY.md`, `.github/` templates).
  - When production code changes, run linters/static analyzers with adequate memory and **prune static-analysis baseline entries strictly in files modified by the patch** (followed by a read-only check—never running source-mutating auto-fixers across untouched files whose suppressions target another CI dependency matrix version).
  - Commit only source and test changes onto clean local branches (`fix/<slug>`, `repro/<slug>`, or `git format-patch` series, confirming `git branch --show-current` matches the cited branch and keeping standalone outward `.md` reports outside the git tree), and **never push to remotes** so the human developer controls every upstream submission.

Use [`references/methods.md`](references/methods.md) when grounding counterexample reduction, structural counterfactuals, fresh-context projection, and independent verification.
