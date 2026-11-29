# Agent Skills

Portable, CLI-agnostic specifications for frontier coding agents (`Claude Code`, `Codex`, `DeepSeek`, `Gemini`, and peer CLI runners). Rather than shipping shell wrappers, custom harnesses, or human-oriented tutorials, each `SKILL.md` is an **agent-facing specification** engineered for high-density LLM conditioning—drawing structural syntheses from Hoare / Abadi–Lamport refinement, Moggi Kleisli effect stacks, Rely–Guarantee and multi-module overlap checks, Futamura partial evaluation, Cousot Galois connections, section–retraction prisms, `∀α` parametricity, and Holmström principal–agent separation so recognized cross-disciplinary referents recruit deep pretraining priors in minimal tokens while remaining exact under human inspection.

The seven skills form a **closed, self-hosting design synthesis**: [`write-agent-prompts`](skills/write-agent-prompts/SKILL.md) defines the Shannon/Gentner compression discipline used to author the repository itself; [`proptest-campaign`](skills/proptest-campaign/SKILL.md) applies partial evaluation by analogy at runtime—using [`write-agent-prompts`](skills/write-agent-prompts/SKILL.md) to specialize [`write-reports`](skills/write-reports/SKILL.md) to a target repository's contributor model while dispatching [`proptest-praxis`](skills/proptest-praxis/SKILL.md), [`mutation-challenger`](skills/mutation-challenger/SKILL.md), and [`root-and-branch`](skills/root-and-branch/SKILL.md) across isolated subagents; and [`write-plans`](skills/write-plans/SKILL.md) carries Curry–Howard-inspired evidence witnesses and `JTMS` dependencies across multi-session expand–contract refactors and multi-wave continuation handoffs. For a human-facing architectural overview, read the companion dispatches: [Property Testing with Agent Swarms](https://recursion.wtf/posts/agents-and-property-tests/), [Hardening Codebases Against Agent Swarms](https://recursion.wtf/posts/proptest-swarms/), and [Maintainer Sympathy](https://recursion.wtf/posts/maintainer-sympathy/).

### Property Testing, Bug Elimination, and Maintainer Reporting

| Skill | Mode | Purpose |
| --- | --- | --- |
| [proptest-praxis](skills/proptest-praxis/SKILL.md) | Standalone or worker | Build referentially transparent property-testing suites using Hoare / Abadi–Lamport refinement, Cousot abstract-domain soundness, Kleisli `Trace_IO` recovery, Abramsky/Girard `System (C : S) ⊥ Environment (E : S^⊥)` duality, `SmallCheck` + Groce swarm generators, and release/`Miri`/`-race` oracles. |
| [mutation-challenger](skills/mutation-challenger/SKILL.md) | Standalone or challenger | Challenge an all-green unit or property suite by seeding semantic coupling and `RIPR` propagation edits in an isolated copy, proving non-equivalence with concrete inputs, and driving coverage to a fixpoint. |
| [proptest-campaign](skills/proptest-campaign/SKILL.md) | Multi-agent coordinator | Specialize a repository's contract theory once via staged partial evaluation, separate `Pass-alpha` discovery, pairwise `U_i ∩ U_j` and multi-module cycle checks, mutation adequacy, root-cause equivalence-class consolidation, and skeptical execution review across isolated subagents. |
| [root-and-branch](skills/root-and-branch/SKILL.md) | Standalone or campaign | Trace defects upslope across `produce -> representation -> consume` boundaries, pan sibling paths via generative syntactic habits, hammer candidate fixes against property suites, and scale structural refactor depth (`ΔConcepts <= 0`, `∀α` Free Theorems, `\|Type\| == \|ValidStates\|`) to maintainer latitude. |
| [write-reports](skills/write-reports/SKILL.md) | Standalone or campaign | Draft outward reports from scratch in a fresh context with Pearl/Woodward `Δ = 1` control-above-failing counterfactuals and clean-room `compose.yaml` witnesses, verified via skeptical cross-model reproduction. |

### Prompt and Plan Authoring

| Skill | Mode | Purpose |
| --- | --- | --- |
| [write-agent-prompts](skills/write-agent-prompts/SKILL.md) | Standalone or campaign | Compress peer-agent specifications over shared pretraining priors via Gentner structure-mapping, Goodhart-resistant invariant framing, and Futamura partial evaluation. |
| [write-plans](skills/write-plans/SKILL.md) | Standalone or handoff | Author resumable execution plans using Curry–Howard-inspired witness handoffs, `UCPOP` / Lamport `happens-before` partial orders, receding-horizon MPC, Mayo severe testing, and `JTMS` premise retraction. |

This repository holds the canonical agent-facing specifications accompanying the three `recursion.wtf` posts above; the [original gist](https://gist.github.com/inanna-malick/4e042889df0d8737794a875dda7c8f3c) remains archived for existing links.

### Installation and Entry Points

Link `skills/*` into your agent's skill directory (`~/.claude/skills/` for Claude Code, `~/.codex/skills/` for Codex), or pass a single `SKILL.md` by file path for a focused task:

- **Single module, bugfix, report, or continuation plan (standalone):** Invoke `/proptest-praxis` (or `$proptest-praxis`), `/mutation-challenger`, `/root-and-branch`, `/write-reports`, or `/write-plans` directly in your checkout—no campaign workspace required.
- **Repository-wide hardening and verification (multi-agent):** Keep the `skills/` directory together and invoke `/proptest-campaign` (or `$proptest-campaign`). The coordinator maps repository contracts and contributor policies once, unfolds self-contained `state/skills/<bucket>/SKILL.md` writer skills via `skills/write-agent-prompts/SKILL.md` and `skills/write-reports/SKILL.md`, dispatches `skills/proptest-praxis/SKILL.md` (plus the matched language reference under `references/`), `skills/mutation-challenger/SKILL.md`, and `skills/root-and-branch/SKILL.md` to isolated workers, and verifies staged outputs through an executable skeptical triage pass.

Each skill lives under `skills/<name>/SKILL.md` with supporting domain or language guides in `references/` loaded only when relevant. Only load [`skills/proptest-campaign/references/security-surfaces.md`](skills/proptest-campaign/references/security-surfaces.md)—which adds memory-safety sanitizer/fuzzing instrumentation, trust-boundary auditing, post-patch variant analysis, and disclosure triage—when running on a cyber-enabled or open-weights model tier (`OpenAI Daybreak Blue`, `Claude Mythos`, or local `DeepSeek`), never on standard un-gated API tiers so session transcripts stay clear of false-positive classifier blocks.
