# HE-001 — Baseline Harness Assessment

## Objective

Determine how PMB and ACR currently construct, select, inject,
retrieve, persist, compact, and enforce AI context and harness
behavior before proposing Harness Engineering changes.

---

## Systems

### Personal Memory Bank

Repository: personal-memory-bank  
Branch: main

### AI Code Review Agent

Repository: ai-code-review-agent  
Branch: main

**Scope clarification (2026-10-19):** HE-001 covers the checked-in public `unyieldingclaw-dev/ai-code-review-agent` repository on `main`, where `src/core/config.ts` selects `provider: 'ollama'` and `src/core/llm/ollamaProvider.ts` implements that default. This is a source-code observation, not a claim about active machines or other deployments. Distinct environments require their own authorized evidence.

---

## Questions

1. What context is always loaded?
2. What context is conditionally loaded?
3. What context is retrieved on demand?
4. What behavior is deterministically enforced?
5. Where is functionality duplicated?
6. Which capabilities are candidates for independent skills, and which existing workflows should remain orchestration rather than become skills?
7. Is ACR meaningfully independent from the authoring harness?
8. What context is necessary for effective independent review?
9. Which complexity is justified?
10. Which complexity has no demonstrated value?
11. Which execution and runtime configurations materially affect each AI workflow?
12. Who owns context selection, context compaction, persistence, and retrieval?
13. What minimum execution metadata would allow us to explain or reproduce materially different AI behavior?
14. Which harness behaviors depend on provider-specific capabilities versus provider-independent abstractions?
15. How does PMB handle multiple concurrent sessions working on different features within the same project? Include whether code/worktree isolation and context/session isolation
    are separate concerns, and whether solving one actually addresses the
    other.
16. Can session-specific handoff state be isolated without losing access to authoritative project-level context, and can a session reliably determine which state belongs to it?
17. Which persistent instructions constrain model judgment unnecessarily, and which constraints protect intentional project behavior or deterministic requirements?
18. How does information flow from repository inputs to final model context, and how are stable instructions, current project state, resource maps, and historical records selected and distinguished along that path?  Evaluate whether execution can distinguish project context, task
    brief, session state, evidence produced during execution, and
    evaluation results without unnecessarily merging them into a single
    context layer.
19. Which current workflows are procedural because the workflow itself
    provides value, and which are procedural primarily because multiple
    capabilities have been coupled together?
20. Which current instructions describe behavior the model already
    understands, versus constraints that protect intentional behavior
    or demonstrated failure modes?
21. Where can established engineering vocabulary replace procedural
    instruction without reducing reliability?
22. Which existing artifacts can serve as the durable handoff between
    capabilities without introducing new artifact types? 
23. Can the same underlying capability enter the harness through
    multiple supply paths, and if so, how are those paths identified,
    owned, selected, and prevented from creating unnecessary or
    conflicting capability exposure?     Include skills, connectors, hooks, commands, plugins, MCP/tool
    surfaces, and other capability interfaces where applicable.

    Determine whether each surface represents:
    - an implementation;
    - an interface;
    - a discovery mechanism;
    - an execution mechanism;
    - an enforcement mechanism;
    - or a distribution mechanism.
24. How are PMB capabilities distributed and discovered when multiple
    PMB installations, versions, or capability surfaces are available,
    including global and project-local installations and plugin,
    command, skill, and other harness surfaces?

    Determine:
    - Which installation or surface takes precedence.
    - Whether precedence is deterministic and documented.
    - How version mismatches are detected.
    - Whether an older global installation can shadow a newer
      project-local implementation.
    - How command, skill, and other capability collisions are resolved.
    - Whether users can reliably determine which PMB implementation
      executed.
    - Whether distribution, discovery, and execution ownership are
      clearly separated.

    Also record the actual client/runtime version and instruction-discovery
    mode used during observation. Test whether behavior changes when a
    project-local instruction file, a global instruction file, and a
    compatible fallback file are present or absent. Treat client upgrades as
    possible changes to discovery and precedence even when repository content
    is unchanged.

    For skill or capability routing, test at least:

    - an obvious request that should activate the capability;
    - a paraphrase that should also activate it;
    - a neighboring request that should activate a different capability;
    - an unrelated request that should not activate it.

    Record both the capability selected and the implementation that actually
    executed. A correct file with incorrect discovery is still a harness
    failure.

    Treat observed precedence behavior as a correctness concern, not
    merely a usability issue.

---

## Additional Assessment Dimensions

The assessment is not limited to prompts, instructions, tools, and memory.

For each workflow, identify:

- Model
- Inference provider/runtime
- Model variant or quantization (when applicable)
- Context allocation and management
- Prompt and policy layers
- Tool availability
- Memory/retrieval behavior
- Harness orchestration

Determine which layers materially affect behavior and which are implementation details that should remain outside Harness Engineering.

Identify where each layer is configured, modified, or selected during execution.

Evaluate whether persistent guidance exists because it remains necessary for current model behavior or because it reflects historical limitations of earlier models.

Do not remove guidance solely because newer models are more capable.

Preserve constraints that encode:

- Intentional project behavior
- Safety requirements
- Deterministic behavior
- Demonstrated failure prevention

For each layer, identify the single owning component whenever practical.

Examples include:

- AI client
- Inference provider
- Runtime
- PMB
- ACR
- Development harness
- Underlying model

Determine whether context management materially changes effective model capability, including context selection, retention, compaction, recovery, and long-running task continuity.
### Execution Boundary Coverage (research refinement, 2026-11-23)

When HE-001 encounters a claim that an agent's code or tools execute inside a sandbox, record the **actual routing coverage by tool and client**. Simon Willison and Prime Radiant's November 17 external-sandbox prototypes provide a concrete counterexample: intercepting Claude Code Bash does not confine native Read/Edit, which remain host operations in that integration. Codex and Pi use different interception mechanisms.

For an observed workflow, distinguish:
- model/agent process location from command/tool execution location;
- shell interception from native file Read/Edit/patch and other host tools;
- read-only versus read-write mount authority and host-side path access;
- default network denial, allow-list proxy methods/paths, credential substitution, and potential response disclosure;
- behavior when the sandbox or adapter is missing, fails, or is bypassed;
- prototype conformance testing from an independently audited security guarantee.

This refines existing effective-authority and deterministic-enforcement questions. **Do not** install a sandbox, grant credentials, or infer a current HE/PMB/ACR vulnerability from external prototypes. Source: `01 Research/Sources/Simon Willison — Harness Engineering Findings — 2026-11-16 through 2026-11-22.md`.

### Context and Capability Cost

Evaluate the operational cost of harness surfaces in addition to their
functional behavior.

For each context source or capability, determine where practical:

- whether it contributes to initial context;
- whether it is loaded on every session or only when triggered;
- whether it can be retrieved on demand;
- whether it materially affects context allocation;
- whether it introduces redundant or overlapping guidance;
- whether it creates capability-selection ambiguity;
- whether its contribution justifies its persistent availability.

Distinguish between:

- installed capability;
- available capability;
- discovered capability;
- loaded context;
- invoked capability;
- demonstrated useful capability.

Do not treat token reduction as an objective by itself.

Evaluate context reduction only when it preserves required behavior,
reliability, intentional constraints, and demonstrated failure prevention.

Where provider pricing or caching behavior materially affects execution
cost, record the relevant conditions as part of execution provenance rather
than embedding provider-specific cost assumptions into PMB or ACR
architecture.

### Cost Attribution

Where measurable execution cost is identified, determine whether the cost
can be attributed to a specific context source, capability, execution
configuration, workflow, or runtime behavior.

Prefer measured execution evidence over estimated or assumed cost.

Where cost cannot be measured reliably, classify it as UNKNOWN rather than
inferring a value from configuration size or theoretical behavior.

Assessment should distinguish:

- context volume;
- repeated context transmission;
- tool-definition overhead;
- tool output;
- model inference;
- delegated execution;
- cache creation;
- cache reads;
- cache misses;
- orchestration overhead;
- rework caused by insufficient or incorrect context.

Do not optimize for token count alone. Determine whether reducing a measured
cost changes total execution cost, latency, reliability, or output quality.


Where local adapters or service emulators are used, compare the specific behavior under evaluation with the hosted or live reference where relevant. Record fidelity limits and do not treat reduced live authority as proof that the local environment is behaviorally equivalent.

### Modular Capability Assessment

HE-001 must distinguish between:

- capabilities that are independently useful;
- capabilities that legitimately depend on prior artifacts;
- orchestration that provides useful sequencing;
- orchestration that exists primarily because the workflow was designed
  around a fixed sequence.

Do not assume that modularity is inherently superior.

Evaluate whether modular capability composition would:

- reduce unnecessary workflow coupling;
- reduce always-loaded context;
- simplify maintenance;
- allow small tasks to avoid unnecessary process;
- preserve useful dependencies and sequencing;
- preserve deterministic enforcement;
- avoid capability duplication;
- avoid creating routing complexity that exceeds the value provided.

Also evaluate whether a prescribed workflow currently provides benefits that
would be lost by moving toward modular capability composition.

When a repeated task produces a candidate utility, script, validator, or
reference, assess whether it has enough repeated, stable, verified value to
justify durable ownership. Do not promote every successful one-off. Before
editing a durable capability after a failure, identify whether the owner is
the capability, its metadata, project configuration, discovery/installation,
deterministic implementation, runtime, or the one-time execution itself.

Where a correction is made, rerun the original task in a fresh session and
check direct, paraphrased, neighboring, and unrelated routing so that a local
improvement does not create false positives or capability collisions.

### Dependency and Topology Assessment

For each multi-step workflow, identify the information and artifact
dependencies between stages.

Determine:

- which stages require outputs from prior stages;
- which stages only appear sequential because of workflow design;
- which stages can execute independently;
- which outputs must converge before subsequent work can proceed;
- whether parallel execution would duplicate work or lose required context;
- whether conditional routing reduces unnecessary capability exposure;
- whether the workflow contains unnecessary serialization;
- whether additional orchestration complexity provides measurable value.

Use dependency relationships rather than assumed workflow order to determine
whether sequential, parallel, conditional, or iterative execution is
appropriate.

Do not optimize topology solely for speed. Consider correctness, context
availability, failure isolation, observability, cost, and maintainability.
### Capability Contribution / Ablation Assessment

Where a capability, skill, instruction set, or context source appears
unnecessarily large or procedurally prescriptive, evaluate whether its
individual components materially contribute to successful execution.

Where practical, use an evidence-based ablation approach:

- Establish a representative baseline.
- Define what successful execution means.
- Classify deterministic versus model-mediated behavior.
- Remove or isolate candidate guidance, context, or capability components.
- Execute representative tasks under comparable conditions.
- Record failures or degradation attributable to the removed component.
- Restore only components supported by observed evidence.
- Preserve intentional constraints and demonstrated failure prevention.

Distinguish between:

- content required for deterministic execution;
- guidance required for model judgment;
- guidance that protects known failure modes;
- guidance that improves output quality or project-specific behavior;
- guidance that provides no demonstrated benefit.

Do not optimize for minimum size alone.

The objective is to minimize unnecessary context and procedural
instruction while preserving required behavior, reliability, and
project-specific intent.

For subjective or "taste" criteria, identify where human judgment
remains necessary rather than treating an automated grader as the sole
authority.


### Context Authority and Freshness

For each persistent or retrieved context source, determine where practical:

- who or what owns the source;
- whether the source is authoritative or advisory;
- how freshness is established;
- how stale information is detected;
- how conflicting sources are resolved;
- whether provenance is preserved;
- whether derived context can be distinguished from authoritative source
  material;
- whether automated ingestion can introduce duplicate, stale, conflicting,
  or untrusted information.

Distinguish between:

- authoritative project state;
- session state;
- derived summaries;
- historical records;
- external reference material;
- model-generated knowledge.

Treat model-generated compaction, handoff, and memory summaries as derived
context unless an explicit reconciliation step promotes them. Test whether
they can omit, distort, or introduce instructions and whether any path can
silently replace authoritative project state, acceptance criteria, policy, or
source artifacts.

Do not assume that newer, more recently ingested, or more frequently
retrieved information is more authoritative.

Evaluate automated context ingestion only where the source, ownership,
freshness, provenance, and failure behavior justify the added complexity.


---

## Harness Surface Classification

Every harness surface will be classified as:

- ALWAYS
- TRIGGERED
- RETRIEVED
- ENFORCED
- UNNECESSARY

---

## Known Operational Issues

### Concurrent Session Handoff Collision

PMB has been observed in real project usage with multiple concurrent AI
sessions working on different features within the same project.

Current handoff behavior can cause session state to become jumbled,
overwritten, or incorrectly consumed by another session, resulting in
context confusion.

HE-001 must determine:

- Which handoff information is project-level versus session-specific.
- How concurrent session state is currently identified and stored.
- Where overwrites or ambiguous ownership can occur.
- How a new session determines which prior session state is relevant.
- What minimum isolation is required without duplicating shared project context.

No implementation approach is assumed.

---

## Assessment Phases

The assessment proceeds in the following order:

1. Repository Orientation
2. Context Sources Inventory
3. Harness Surface Classification
4. Context Lifecycle
5. Ownership Matrix
6. Deterministic vs Model-mediated Classification
7. Runtime Analysis
8. Context Supply Chain
9. Findings
10. Recommendations

Recommendations are intentionally deferred until the baseline
assessment is complete.

---

## Evidence Standard

Do not recommend a change merely because an implementation appears
complex.

Recommendations require an observed problem, measurable cost,
duplication, misplaced responsibility, or demonstrated opportunity to
simplify without losing capability.

Significant architectural observations should identify the supporting
implementation whenever practical, such as:

- Source file
- Configuration
- Workflow
- Documented behavior

Assessment reports should clearly distinguish:

- Observed behavior
- Inference
- Recommendation

Assessment reports should include repository evidence supporting significant findings whenever practical.

### Research Finding — Agent-Optimized Instructions and Capability Discovery

Recent evolution of external agent skill systems indicates a distinction
between persistent agent instructions, on-demand capabilities, and
agent-optimized documentation.

Evaluate whether PMB and ACR currently place information in the correct
surface:

- persistent instructions;
- triggered capabilities;
- retrieved resources;
- workflow orchestration;
- human-facing documentation.

In particular, evaluate whether persistent instructions can be reduced by
moving task-specific procedural guidance into discoverable capabilities
without reducing reliability.

Also evaluate whether capability metadata and invocation behavior are
portable across development harnesses or depend on provider-specific
mechanisms.

Do not adopt external skill structures solely because they are popular.
Use them as evidence when assessing PMB and ACR's existing capability
boundaries.
### Reproducibility / Conditions Disclosure

For materially different AI outcomes, determine whether the available
execution record contains enough information to distinguish model behavior
from harness, context, tool, runtime, configuration, and evaluation effects.

Where practical, identify the minimum reproducibility recipe for a
workflow, including:

- Model and model version
- Inference provider/runtime
- Backend/serving provider when it may differ from the advertised model endpoint
- Relevant model configuration
- Harness/workflow version
- Context sources and significant context selection
- Tool availability
- Relevant execution constraints
- Evaluation method and evaluator
- Benchmark/test version
- Repository/project state when relevant

Do not treat complete observability as the goal.

The objective is to determine the minimum provenance required to explain
or reproduce materially different behavior.

Classify undocumented conditions as:

- Known and reproducible
- Known but not reproducible
- Unknown but potentially material
- Unlikely to materially affect the result

Treat materially undisclosed execution conditions as a limitation on the
strength of the finding, not automatically as evidence that the underlying
result is invalid.

When an endpoint can route the same advertised model through multiple
backends, do not assume those executions are equivalent.

For provider-compatible adapters, also record the selected endpoint, adapter execution path, and credential source. Test the absence, mismatch, and fallback cases explicitly. A successful request is not evidence that the credential boundary was correct; classify wrong-credential delivery as a runtime/configuration failure rather than model non-adherence.
 Determine whether
backend identity, serving behavior, reasoning-setting interpretation, or
available capabilities could materially affect the result before requiring
provider pinning or additional provenance.

### Effective Authority and Security Composition

For workflows with meaningful execution authority, assess both declared
permissions and effective authority created by capability composition.

Where relevant, evaluate combinations of:

- filesystem and workspace access;
- network access, proxy behavior, DNS, and host configuration;
- credentials and environment variables;
- package managers and dependency resolution;
- process execution and supervision;
- writable configuration or startup paths;
- tools that can transform read access into external write capability.

Also assess whether credentials can be used by the required bounded process
without exposing their values to model context, generated artifacts, logs,
shell history, or unrelated tools. Record where authentication, service
selection, and audit logging are owned.

Do not treat a deterministic control as effective merely because it is
mechanically enforced.

Treat authorization identity as compositional. Test that requesting actor, resource owner, and requested resource remain distinct, including unauthenticated, conflicting, empty, and parameter-manipulation cases. A filter or metadata field must not redefine the identity used for authorization.
 Determine whether adjacent capabilities can bypass,
reinterpret, or expand the intended boundary.

Distinguish prompt injection, malicious tool output, confused-deputy
behavior, confused-environment attacks, excessive authority, and unsafe
runtime configuration. Related mitigations should not be assumed to cover
all of these failure modes.


---
### Loop-Based Execution

Evaluate whether any PMB or ACR workflow contains an implicit
iteration loop of:

goal → action → evidence → evaluation → next action.

   Evaluate whether the workflow provides an explicit evidence-acquisition
   step between generation and evaluation.

   Evidence may include:
   - tests;
   - static analysis;
   - application execution;
   - browser or UI inspection;
   - logs;
   - network behavior;
   - diffs;
   - external system state;
   - human inspection.

   Do not treat additional inspection mechanisms as inherently valuable.
   Determine whether the evidence is relevant to the acceptance criteria
   and whether it materially reduces the risk of undetected failure.

Before attributing poor output to model capability, reasoning effort, or the need for another agent, assess whether the workflow is missing an acceptance-relevant **guide**, **capability**, or **sensor**.

Where practical, distinguish:

- missing or ambiguous intent / project guidance;
- inaccessible relevant state;
- missing authorized tool/runtime capability;
- missing post-action observability;
- missing deterministic feedback;
- residual semantic judgment that actually requires stronger inference.

A specialist agent or higher model tier should not be the default compensation for a missing tool, missing sensor, or enforceable policy boundary.

This is a diagnostic heuristic rather than a required stage gate.

For each identified loop, determine:

- what establishes the goal;
- what actions may be taken;
- what evidence is produced;
- who or what evaluates the evidence;
- what state persists between iterations;
- what constitutes success;
- what constitutes failure;
- what causes retry, rollback, escalation, or termination;
- whether the loop is bounded;
- whether iteration state is isolated from unrelated sessions;
- whether tool output is treated as evidence rather than trusted instruction.

Do not introduce autonomous looping merely because a workflow can be
expressed as a loop. Require demonstrated value, measurable verification,
and explicit termination conditions.

Evaluate whether the workflow's goals, guardrails, evidence requirements, and exit criteria are sufficient to allow model discretion in execution, or whether procedural instructions are necessary because of demonstrated failure modes or deterministic requirements.

Evaluate whether any identified loop separates generation from
evaluation sufficiently to avoid self-grading.

For loops involving iterative improvement, determine:

- whether the component producing an artifact also evaluates that artifact;
- whether evaluation is performed by an independent model, process, test,
  or other mechanism;
- whether the evaluator has access to information that could bias it toward
  accepting the producer's assumptions;
- whether the evaluation criterion is externally grounded, testable, or
  otherwise resistant to subjective self-approval;
- whether the loop can continue indefinitely because the success criterion
  is subjective or model-defined;
- whether the cost of additional iterations is bounded relative to the
  demonstrated value of further improvement.

For any producer-driven improvement loop, establish the acceptance criteria
from the user request, authoritative specification, or an independently
owned quality bar before the first iteration. Do not allow the producing
component to silently weaken the criteria after seeing its own output.

Distinguish evidence-producing checks from additional model inspection. A
separate persona or subagent may provide a useful signal, but its agreement is
not external proof unless it is grounded in an independently verifiable
criterion or observation.

Where a loop uses multiple agents, determine whether decomposition into
specialist workers and evaluators provides measurable value over a simpler
single-agent verification loop.

Do not assume independent critics, sub-agents, or recursive iteration
improve quality. Require evidence that the additional execution materially
improves the result relative to its cost and complexity.



When comparing models or runtimes, evaluate complete verified task cost rather than nominal token price, benchmark score, commit volume, or advertised model name. Include retries, latency, verification, correction, and failure consequences in the comparison.

### Independent Evaluation and Quality Bars

For iterative workflows, determine whether generation and evaluation are
appropriately separated.

Evaluate:

- whether the component producing an artifact also determines whether it
  is acceptable;
- whether evaluation is performed by an independent model, agent,
  deterministic test, human, or other mechanism;
- whether the evaluator has access to objective or externally grounded
  acceptance criteria;
- whether the acceptance bar is established before iteration begins or
  can be changed by the producing agent during execution;
- whether failure produces actionable evidence that can drive the next
  iteration;
- whether the workflow distinguishes "not yet acceptable" from
  "acceptable but improvable";
- whether repeated iteration produces measurable improvement;
- whether the additional workers, critics, and iterations justify their
  context, token, latency, and orchestration cost.

Require the producer to return a concise record of what was checked and what
remains unverified. Verify the same task in a fresh session when a durable
correction, routing change, or promoted utility is involved.

Do not assume that a separate critic, sub-agent, or higher quality bar
improves the result. Determine whether the evaluation mechanism is
actually capable of detecting the failure it is intended to prevent.

Where a workflow uses a subjective quality bar, determine who establishes
the bar and whether it is sufficiently concrete to produce a bounded
termination condition.

Do not allow an iterative workflow to optimize indefinitely toward an
undefined or model-generated quality standard.


## Deliverables

- Baseline PMB Harness Surface Map
- Baseline ACR Harness Surface Map
- Context Sources Inventory
- Deterministic vs Model-mediated Classification
- Context Supply Chain
- Initial Skill Candidate Inventory
- Duplication Inventory
- Execution & Context Provenance Baseline
- Modular Capability vs Prescribed Workflow Assessment
- Capability Ownership / Orchestration Boundary
- Capability Distribution & Precedence Map

Define the minimum execution and context metadata necessary to explain
or reproduce materially different AI behavior without turning the
Harness into an observability platform.



---

## Status

CLOSED — baseline assessment accepted with limitations (2026-12-17).

Scope: PMB as a private reference implementation (transferable findings only), public ACR at [`8bd2df179d85de441de33cc57b144a650e49e2c9`](https://github.com/unyieldingclaw-dev/ai-code-review-agent/tree/8bd2df179d85de441de33cc57b144a650e49e2c9), and prior reviewed Harness Engineering research. Private PMB source details and revision identities remain private; external readers cannot independently reproduce that portion of the assessment from public sources. This is a decision-directed source baseline, not exhaustive installed-runtime or behavioral validation.

### Baseline coverage

| Deliverable | Assessment finding and limitation |
|---|---|
| PMB surface map | Private reference experience supports existing distributed context and governance capabilities; effective installed/trusted surface not exhaustively established. |
| ACR surface map | Independent npm distribution, CLI/MCP/command entry points, profiles, runner and result aggregation; source does not establish live runtime identity. |
| Context inventory | Root instructions, Memory Bank, skills, task evidence and optional ACR context; actual host loading and full global instructions not measured. |
| Deterministic/model-mediated classification | Mechanical evidence capture, validation, tool checks and aggregation differ from semantic judgment and human acceptance; retain useful separation and assess demonstrated coupling. |
| Context supply chain | Always available, triggered, retrieved and enforced guidance may overlap; unnecessary work requires evidence. Presence is not retrieval or compliance. |
| Skill candidates | Existing skills, provider adapters and native diagnostics first. No new central router or skill platform justified. |
| Duplication inventory | Template-derived paths may share current or historical distribution provenance while adopter instructions, configuration, workflows and guides diverge. Shared provenance is not runtime or behavioral equivalence; private comparison details are omitted. |
| Execution/context provenance | Existing source and evidence identities support bounded comparisons; effective model/client/configuration and historical execution details remain incompletely observable. A minimum workflow-specific metadata specification remains deferred to owner-scoped work, using the [Reproducibility / Conditions Disclosure](#reproducibility--conditions-disclosure) checklist above as reference criteria. |
| Modular vs prescribed workflow | Independently invokable capabilities already coexist with ordered feature workflows. Preserve real dependencies; actual small-task invocation frequency and marginal cost remain unmeasured. |
| Ownership/orchestration | PMB owns context and governance distribution; ACR owns independent assurance; application owners own implementation and acceptance; provider-native discovery/execution remains native. |
| Distribution/precedence | Existing install/upgrade and local configuration mechanisms; precedence and adopter compatibility require owner-scoped behavioral validation where material. |

The baseline supports retaining existing capabilities and correcting demonstrated deficiencies at their owning source. The application-owner-reported negative discovery results, reviewed in [Defect Discovery Effectiveness — Targeted Context, Contracts & Executable Evidence](../01%20Research/Sources/Defect%20Discovery%20Effectiveness%20%E2%80%94%20Targeted%20Context%2C%20Contracts%20%26%20Executable%20Evidence%20%E2%80%94%202026-12-11.md) (PR #45), constrain claims about semantic review improvement; they were not independently reproduced by HE and do not establish general model ineffectiveness; deterministic-first is a means toward independent, risk-appropriate assurance, not a replacement for its purpose. Persistent source size does not measure effective context. No evidence establishes that a new orchestration architecture would improve small-task handling, reduce effective context or cost, or preserve quality sufficiently to warrant implementation. Runtime routing, concurrency and precedence behavior, context effectiveness, marginal cost and independent acceptance remain incompletely evaluated. Those gaps remain explicit, not implied successes. See HE-002 for the disposition. Do not manufacture further experiments solely to mark every historical question complete; revisit when a real owner decision requires the evidence.
