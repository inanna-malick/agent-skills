# Agent Skills

Portable, CLI-agnostic specifications for frontier coding agents (`Claude Code`, `Codex`, `DeepSeek`, `Gemini`, and peer CLI runners). Rather than shipping shell wrappers, custom harnesses, or human-oriented tutorials, each `SKILL.md` is an **agent-facing formal specification** engineered for high-density LLM conditioning—synthesizing Hoare/Lamport refinement, Rely–Guarantee composition, Futamura partial evaluation, algebraic type invariants, and principal–agent incentive separation so recognized cross-disciplinary referents recruit deep pretraining priors in minimal tokens while remaining exact under human inspection. For a human-facing architectural overview, read the companion dispatches: [Property Testing with Agent Swarms](https://recursion.wtf/posts/agents-and-property-tests/), [Hardening Codebases Against Agent Swarms](https://recursion.wtf/posts/proptest-swarms/), and [Maintainer Sympathy](https://recursion.wtf/posts/maintainer-sympathy/).

### Property Testing, Bug Elimination, and Maintainer Reporting

| Skill | Mode | Purpose |
| --- | --- | --- |
| [proptest-praxis](skills/proptest-praxis/SKILL.md) | Standalone or worker | Build referentially transparent property-testing suites using Hoare/Lamport refinement mappings, Galois abstractions, two-tier `SmallCheck` + Groce swarm generators, and minimal Red–Green regressions. |
| [mutation-challenger](skills/mutation-challenger/SKILL.md) | Standalone or challenger | Challenge an all-green unit or property suite by seeding realistic semantic coupling edits in an isolated copy, proving non-equivalence with concrete inputs, and driving coverage to a fixpoint. |
| [proptest-campaign](skills/proptest-campaign/SKILL.md) | Multi-agent coordinator | Specialize a repository's contract theory once via staged partial evaluation, separate discovery, challenging, drafting, and skeptical execution review across isolated subagents, and deliver hardened suites or class-closing patches. |
| [root-and-branch](skills/root-and-branch/SKILL.md) | Standalone or campaign | Trace defects upslope across `produce -> representation -> consume` boundaries, pan sibling paths via generative syntactic habits, hammer candidate fixes against property suites, and scale structural refactor depth (`ΔConcepts <= 0`, `\|Type\| == \|ValidStates\|`) to maintainer latitude. |
| [write-reports](skills/write-reports/SKILL.md) | Standalone or campaign | Draft outward reports from scratch in a fresh context with `Δ = 1` control-above-failing counterexamples, calibrated to maintainer decision space and verified via skeptical cross-model reproduction. |

### Prompt and Plan Authoring

| Skill | Mode | Purpose |
| --- | --- | --- |
| [write-agent-prompts](skills/write-agent-prompts/SKILL.md) | Standalone or campaign | Write dense peer-agent specifications and unfold repository-specific skills via high-salience technical referents, partial evaluation, and pragmatic compression. |
| [write-plans](skills/write-plans/SKILL.md) | Standalone | Write engineering plans that preserve intent, verified facts, an adaptive method repertoire, and explicit decision criteria across context boundaries. |

This repository holds the canonical agent-facing specifications accompanying the three `recursion.wtf` posts above; the [original gist](https://gist.github.com/inanna-malick/4e042889df0d8737794a875dda7c8f3c) remains archived for existing links.

### Installation and Entry Points

Link `skills/*` into your agent's skill directory (`~/.claude/skills/` for Claude Code, `~/.codex/skills/` for Codex), or pass a single `SKILL.md` by file path for a focused task:

- **Single module, bugfix, or report (standalone):** Invoke `/proptest-praxis` (or `$proptest-praxis`), `/mutation-challenger`, `/root-and-branch`, or `/write-reports` directly in your checkout—no campaign workspace required.
- **Repository-wide hardening and verification (multi-agent):** Keep the `skills/` directory together and invoke `/proptest-campaign` (or `$proptest-campaign`). The coordinator maps repository contracts and contributor policies once, unfolds self-contained `state/skills/<bucket>/SKILL.md` writer skills via `skills/write-agent-prompts/SKILL.md`, `skills/write-reports/SKILL.md`, and `skills/root-and-branch/SKILL.md`, dispatches `skills/proptest-praxis/SKILL.md` (plus the matched language reference under `references/`) and `skills/mutation-challenger/SKILL.md` to isolated module snapshots, and verifies staged outputs through an executable skeptical triage pass.

Each skill lives under `skills/<name>/SKILL.md` with supporting domain or language guides in `references/` loaded only when relevant.
