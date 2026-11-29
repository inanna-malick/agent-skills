---
name: write-plans
description: "Write or revise plans for future execution by capable agents or collaborators. Use when the requested deliverable is an implementation plan, investigation plan, execution brief, or continuation handoff that must preserve intent and support adaptation across context changes."
---

# Write Plans

Write for a capable executor who will have less conversational history and sharper empirical evidence than you have now. Carry forward intent, a structural representation of the domain, a composable repertoire of methods, and explicit grounds for adaptation across context boundaries.

Select and combine the lenses below in proportion to uncertainty, coupling, and irreversibility; let the task dictate the plan's shape and length.

**Intent; constraint satisfaction; observable acceptance criteria.** Recover the target outcome, its underlying invariant, scope boundaries, and consequential user preferences—separating hard requirements from soft preferences and candidate implementations. Define completion through inspectable artifacts or executable checks (or, for open-ended investigations, what constitutes a discriminating negative or positive result without presupposing the answer). Preserve *why* each constraint exists so downstream executors can honor its purpose when local details shift.

**Representational choice; structural affordances; method repertoire.** Frame the problem in the representation that makes its invariants legible: incremental derived state invites recomputation oracles (`alpha(c) == model`), cross-module boundaries invite Rely–Guarantee interface checks (`Im(f) subseteq Pre(g)`), irreversible schema or API migrations invite expand–contract staging, and competing root-cause hypotheses invite single-intervention (`Δ = 1`) discriminating probes. Distinguish committed steps from the open methodological repertoire available on demand.

**Curry–Howard-inspired witness handoffs; epistemic provenance; decision records.** By operational analogy to propositions-as-types, separate verified observations, derived inferences, unverified assumptions, and settled design choices—carrying **inspectable witnesses** (`file:line` coordinates, commit SHAs, reproduction commands, measured outputs) rather than bare boolean status claims (*"verified"*). Record rejected alternatives whenever the premise that ruled them out could change later, and keep unresolved premises explicitly typed as open questions or hypotheses rather than smoothing them into confident prose.

**Backward goal regression; weakest preconditions; immediate executable foothold.** Regress backward from the target artifact through the weakest preconditions and intermediate witnesses required to establish it. Make step one immediately executable in a cold checkout—a concrete entry point, `0.5–3s` probe, interface signature, or discriminating experiment—specifying exact boundary invariants (`|Type| == |ValidStates|`, error-rollback semantics) where correctness depends on them while leaving room-internal implementation details to the executor.

**Partial-order causal links (`UCPOP`); Lamport `happens-before` (`->`); zero-interference islands.** Order work strictly by genuine data and interface dependencies rather than arbitrary sequential lists. Identify explicit **causal links**—what each node consumes and establishes, and which actions threaten another branch's preconditions (clobbering shared mutable trees, build `target/` directories, or shared types)—so **zero-coupling islands** can fan out concurrently behind narrow interface contracts while keeping the critical path visible.

**Contingent branching; Howard value of information (`VoI`); discriminating experiments.** Convert high-leverage uncertainties into fast empirical probes paired with explicit branch rules (*if observation `A`, take path `P`; if `B`, take `Q`*). Prioritize probes with positive `VoI` that collapse multiple downstream uncertainties at once, while advancing independent branches in parallel rather than stalling the whole wave on one open question.

**Assumption-based signposts; sensitivity analysis; graceful fallback.** Flag load-bearing premises that are both consequential and uncertain, naming the exact observable anomaly (*signpost*) that signals premise failure in the field—divergent release-mode behavior, unexpected dependency semantics, blowup in state cardinality—alongside pre-positioned fallback routes that reduce lock-in.

**Receding-horizon Model Predictive Control (`MPC`); least commitment; real-options value.** Specify near-term execution steps concretely while keeping horizon-distant steps conditional on incoming telemetry. Defer irreversible architectural or public-API commitments whose justification rests on uncollected evidence, preserving option value so subsequent course corrections stay cheap without inventing artificial timelines or speculative ceremony.

**Severe testing; fault observability; independent verification.** Tie every phase to an empirical check capable of falsifying it (**Mayo's severe-testing criterion**)—separating activity metrics (*lines edited, tests executed*) from genuine **fault observability** (*mutation adequacy, Red-before / Green-after counterexamples, `--release` and `Miri`/`-race` parity, orthogonal-model reproduction*). When a check comes back quiet, verify that the probe actually reaches, infects, and propagates the target fault (`RIPR`) before treating silence as confirmation.

**Justification-based truth maintenance (`JTMS`); pass-by-reference state.** Externalize state via compact `file:line` and artifact pointers rather than copying raw logs into context. Track **justification links** from active plan steps back to the premises supporting them (`Doyle's JTMS`): when mid-execution evidence refutes an early assumption, retract and re-plan the dependent subgraph non-monotonically while keeping orthogonal verified work intact and marking superseded decisions clearly for future readers.

**Counterfactual cold-executor walkthrough; proportionality.** Read the plan from a zero-history executor's seat: can you start immediately, see which invariants govern shared boundaries, perturb a key premise and trace which steps update, and recognize completion unambiguously? Keep simple tasks compact; trim redundant narration while preserving every constraint and causal link that would otherwise be lost across compaction or handoff.

Use [`references/methods.md`](references/methods.md) when grounding partial-order planning, `JTMS` belief revision, receding-horizon control, and decision records.
