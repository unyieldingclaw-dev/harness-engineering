# Ryan Doser & Aaron Makelky — Subscription Utilization and Multi-Provider Coordination

**Review date:** 2026-12-11  
**Source:** What is the Best $100 AI Subscription? (Google vs Claude vs ChatGPT) — https://www.youtube.com/watch?v=pfC6zRmFkUQ  
**Evidence:** User-supplied transcript (0:00–41:45), vendor documentation, and subsequent owner-reported local verification of the Antigravity usage interface (see follow-up). No HE-controlled comparative evaluation performed.  
**Disposition:** REINFORCE / EXTEND / ASSESS within existing model-tiering, supervised orchestration and resource-efficiency research. No implementation authorization. The dated December 12 follow-ups supersede earlier implementation and coordination-tool candidate dispositions.

## Source observations

- 03:28–06:32: Doser considers T3 Code as a shared coding-agent workspace; Makelky discusses Herdr and agent coordination. Neither provides comparative engineering performance data.
- 07:23–10:33: Doser proposes diversified subscriptions, premium planning/coordination and cheaper workers.
- 11:21–12:51 and 17:17–21:14: Makelky proposes portable external knowledge and inexpensive coordination dispatching premium task specialists.
- 24:34–25:51: Codex is described as useful for computer/browser/file interaction. This is a practitioner report, not proof it should be restricted to that role.
- 34:53–36:34: Both suggest assigning models by task. Subscription recommendations depend on their marketing workloads and are not transferable as plan rankings. Affiliate incentives are disclosed; pricing, model comparisons, rate-limit anecdotes and claimed credit inflation are not independently established by the transcript.

## Reconciliation with existing HE research

- [Model-Tiered Workflows & Independent Factory Assurance](../Model-Tiered%20Workflows%20%26%20Independent%20Factory%20Assurance%20%E2%80%94%202026-09-24.md): REINFORCE workload fitness, capability step-down, calibrated independent acceptance, and least-general sufficient mechanism. The competing premium-versus-cheap coordinator proposals are hypotheses, not a reason to hardcode a planner/worker hierarchy.
- [Supervised Agent Orchestration & Effect Verification](../Supervised%20Agent%20Orchestration%20%26%20Effect%20Verification%20%E2%80%94%202026-09-21.md): REINFORCE explicit task ownership, authoritative attempts, verified outcomes, and distinction between handoff and supervision.
- [Bounded Execution Envelopes](../Bounded%20Execution%20Envelopes%20%E2%80%94%202026-09-22.md): REINFORCE external enforcement of permissions, limits and stop conditions.
- [Local Inference Capacity, Context Headroom & Runtime Fitness](../Local%20Inference%20Capacity%2C%20Context%20Headroom%20%26%20Runtime%20Fitness%20%E2%80%94%202026-09-24.md): REINFORCE exact execution configuration and local workload fit.
- [Traycer](Traycer.md): ASSESS T3 Code against existing coordination-workspace prior art, rather than create a separate control-plane initiative.

## Material new assessment candidates

1. **T3 Code (ASSESS):** [Project](https://github.com/pingdotgg/t3code), [documentation](https://t3.codes/docs), [delegation](https://t3.codes/docs/subagents), [usage](https://t3.codes/docs/usage), [FAQ](https://t3.codes/docs/faq). Documents multi-provider threads, worktrees, cross-provider delegation, Windows installation, usage aggregation and limits. The documented quota/usage surface is a potential substitute for a standalone dashboard for some users. It is not a complete local inference solution. Its usage history retention, exclusions, account matching, data access, credential handling and worktree lifecycle need inspection; optional pooled quota sources and reset actions are not part of a read-only supported-interface evaluation. Vendor claims are not runtime verification.
2. **Herdr (PARK / ASSESS if terminal management friction exists):** [Windows support](https://herdr.dev/tui/docs/windows-beta/), [agents](https://herdr.dev/tui/docs/agents/). Agent-aware terminal multiplexer, not inherently an independent acceptance mechanism. Windows compatibility and agent status semantics must be tested if needed.
3. **Native supported provider boundaries (EXTEND):** [Antigravity FAQ](https://antigravity.google/docs/faq/) explicitly permits supported invocation of the unmodified CLI/ACP harness as a tool or subagent, not raw-model proxying or credential pooling. [Claude legal/compliance](https://code.claude.com/docs/en/legal-and-compliance) distinguishes ordinary individual use from third-party products and credential intermediation. [Codex App Server](https://learn.chatgpt.com/docs/app-server) and [authentication](https://learn.chatgpt.com/docs/auth) describe supported integration/sign-in. Verify current provider terms, runtime and account entitlement for each specific integration; never infer authorization from a frontend vendor's claim.
4. **Subscription capacity-aware utilization (EXTEND):** Existing paid access has a fixed fee but scarce quota, reset windows and opportunity cost. Optimize verified task outcomes per constrained resource; do not equate API-equivalent token price with actual subscription expenditure. Do not create work to consume unused capacity. A quota exhaustion signal is not a quality signal; do not silently lower assurance requirements to fit quota.
5. **Computer use (ASSESS):** [Codex computer use](https://learn.chatgpt.com/docs/computer-use) documents Windows and macOS support with rollout and environment constraints. Use deterministic file/shell interfaces first; reserve GUI execution for tasks requiring it and verify observable effects. No unattended machine or agent required.
6. **Metered API access (PARK):** [OpenRouter pricing](https://openrouter.ai/pricing) documents credit purchase fees and routing/privacy options. API access is separate from subscription entitlement; assess only if a specific verified workload gap warrants incremental cost. No gateway, pooled credentials or automatic overage proposal.

## Smallest useful assessment

- Establish existing-workflow baseline with a small number of completed, repeatable engineering tasks. Reuse available calibration artifacts and known-clean/known-defect fixtures. No new telemetry platform.
- Compare one alternative execution configuration at a time under equivalent acceptance conditions. Test local structured extraction and bounded implementation separately from independent semantic assurance. Deterministic code owns parse/validation/hash/test facts.
- Record candidate commit/fixture, actual provider/model/effort/runtime, outcome, false positives/missed defects where applicable, elapsed time, retry/escalation, available quota observations and operator intervention. Missing provider data stays unavailable. Never compare cross-provider quota percentages as equivalent units.
- Accept only when required behavior and independent verification survive, with a measurable improvement in a relevant constraint. Stop on insufficient evidence, safety/authority regression, or lack of material benefit.
- Evaluate T3 Code with an isolated disposable personal repository before any adoption; validate native instructions/hooks/gates, worktree retention/recovery, account isolation and supported auth/usage provenance. Do not enable remote access, credential pooling, automatic delegation or extra billing by default. Compare dashboard coverage against existing read-only requirements before investing in duplicate capabilities.
- Prefer explicit human-owned routing and native harness handoffs first. A custom router, persistent supervisor or extra subscription remains parked until repeated observed friction establishes need.

## Follow-up — Antigravity native usage interface (2026-12-11)

**Disposition:** ASSESS — native capability locally verified by the application owner; replacement recommended pending bounded implementation assessment. REINFORCE native-capability discovery and provider-owned observation.

The earlier third-party documentation lead was investigated in the owning personal application lane. The owner reports Antigravity CLI 1.5.29 installed, successful inspection of `agy usage --help`, and successful execution of `agy usage --json` (exit 0). All four expected capacity buckets were returned; reported inference turns and tokens were zero for the observed execution. The application-side assessment reports that the existing parser accepted all four buckets using a reconstructed fixture with relevant native response fields. The fixture is not a raw end-to-end capture. HE has not independently rerun the CLI or parser. This observation does not establish universal zero quota consumption, provider-wide availability, or production integration correctness.

The previous approach used a print-mode slash command. A dedicated native command is a credible simpler acquisition candidate without a new provider architecture, external dependency, credential copying or fallback acquisition mechanism. No replacement has been implemented or authorized by this source record.

The application-side assessment also identified a semantic defect: omitted reset timestamps were classified as unrecognized rather than not reported. Missing optional source data must remain distinct from malformed or unrecognized values; neither implies a zero value or a known reset time.

**Transferable HE lessons:** third-party tools can reveal supported native capabilities without requiring adoption of the tool; verify discovery against the installed runtime before selecting a replacement; distinguish provider-reported consumption from independently established quota effects; reuse existing parsers only after contract and semantic validation. The owning application retains responsibility for the bounded implementation assessment, regression tests and any subsequent implementation. Broader T3 Code workspace/dashboard assessment remains open and independent.


### Implementation follow-up — 2026-12-12

**Disposition:** REINFORCE native-capability adoption; operational acceptance remains application-owned.

The application subsequently reports implementation of the dedicated native usage interface, correction of missing-data semantics, and passing regression tests. HE has not independently inspected the implementation or rerun those tests. Owner live operational acceptance remains outstanding.

This advances the application-reported status beyond implementation assessment without establishing production reliability, quantified resource savings, or zero subscription consumption.

Preserve the earlier interface-verification evidence and its limitations. The owning application retains responsibility for integration compatibility, regression evidence and operational acceptance.

## Follow-up — T3 Code screening and coordination alternatives (2026-12-11)

**Disposition:** ASSESS selectively; no adoption or installation recommendation yet.

- [Usage documentation](https://t3.codes/docs/usage) confirms broader authority than a standalone observation tool: permissioned local history/sign-in access, pooled allowances, banked reset actions, and differing account deduplication semantics (Antigravity identities are not matched across environments). History retention and exclusions mean the aggregate is not a complete billing ledger. [Consent-related issue #50406](https://github.com/pingdotgg/t3code/issues/50406) illustrates the risk of displaying zero when access is unavailable; issue reports are not proof of a current regression.
- [Codex provider source](https://github.com/pingdotgg/t3code/blob/main/apps/server/src/provider/CodexProvider.ts) uses the native `account/rateLimits/read` request with explicit timeout/error states. This corroborates the existing native acquisition direction; no new implementation required.
- [Worktree settings](https://t3.codes/docs/project-settings) expose per-project cleanup policies and custom locations. The historical Windows junction data-loss [issue #14990](https://github.com/pingdotgg/t3code/issues/14990) was confirmed by maintainers and closed by [merged PR #21099](https://github.com/pingdotgg/t3code/pull/21099) on October 21, 2026. The PR reports native Windows tests on Git 2.47.1 and 2.55. The correction checks registration, locks and applicable dirty-state restrictions, removes the directory without following junctions, and removes Git metadata separately; it notes residual race and partial-removal risks. REINFORCE execution-boundary enforcement and effect verification. Do not infer that a historical defect persists in a current release or that the merged correction proves all lifecycle paths safe.
- [Permission modes](https://t3.codes/docs/permission-modes) and [outside-agent MCP](https://t3.codes/docs/outside-agents) document additional action surfaces. Native hook behavior, instruction fidelity, account isolation and independent acceptance must be verified before production use. Keep remote access and delegation out of an initial trial.
- Meta Muse Free is an additional coordination candidate if already available. ASSESS only documented supported delegation, bounded access, and verified outcomes; distinguish Muse personal agent from Muse Code and their respective entitlements. No paid upgrade, credential transfer or remote execution proposed.

**Next gate:** inventory the actual local Git executable/version read-only; inspect provider-specific acquisition and installed-release identity before any isolated trial. Compare only against demonstrated requirements. No active repositories, worktrees or local inference capacity need to be disturbed. No broad replacement claim, install, migration or new research initiative authorized. Evidence: documentation, source excerpt and upstream issue/merged-PR report; not an independent pinned-source audit or local execution test.

## Follow-up — Coordination-tool investment disposition (2026-12-12)

**Disposition:** PARK coordination-workspace adoption, installation and comparative trials.

Subsequent bounded personal engineering evaluations reported sufficient artifact-based continuity, cross-harness access and contribution handoff for current requirements. These results do not establish autonomous routing, universal runtime compatibility or comprehensive operational reliability.

No specific unmet requirement currently justifies adopting another coordination workspace. Retain T3 Code and other coordination tools as research references rather than implementation candidates. Reopen evaluation only when a demonstrated operational gap cannot be addressed proportionately through existing supported capabilities.

The earlier proposed environment inventory and isolated-trial gate are deferred, not active next actions.

Preserve native provider interfaces, application ownership, independent assurance, bounded authority and subscription-capacity measurement semantics. No shared runtime, credential pooling, additional subscription or automatic routing is proposed.

See [Harness Portability, Exit Cost & Inspectability](../Harness%20Portability%2C%20Exit%20Cost%20%26%20Inspectability%20%E2%80%94%202026-09-24.md) for the related interoperability finding.

## Ownership and status

HE owns transferable research. Application owners retain implementation decisions. Preserve provider-independent project truth, independent assurance, read-only observation boundaries, and personal/organizational separation. No private operational details are included here. The December 12 portability follow-up reinforces the existing architectural principles. Tool-specific claims and subscription capacity economics are captured for a bounded follow-up assessment. No HE-side installs, migrations, architecture changes or purchases performed. The application-owner native command verification is recorded above.
