# Learning log

## 2026-12-21 — Unattended access needs lifecycle evidence

- Distinguish remote consent, local secret-store policy, process identity and
  resource access; recurring prompts do not automatically imply expired OAuth.
- Existing aliases and future replacement records can need separate policy checks.
  Repair only the authorized scope and reobserve unknown mutation outcomes.
- Fresh-process reads, later scheduled execution and natural renewal support
  different claims. UI snapshots and metadata changes have explicit evidence limits.
- See [unattended acceptance](PATTERN_INDEX.md#unattended-access-is-a-lifecycle-acceptance-contract).
  Synthetic checks remain proposed; no account-specific repair evidence is published.

## 2026-12-19 — Verification can contaminate the measured system

- A controlled browser is not evidence that automation or privacy exclusions apply;
  inspect the actual signals and the application's guard contract.
- Use inert mocks for tracking logic and keep native rendering evidence separate
  from production-effect evidence. Live acceptance visits may affect measurements.
- Successful tracking responses and cached totals do not establish exact increments.
  Disclose test-origin traffic and uncertainty rather than silently adjusting totals.
- See [verification side effects](PATTERN_INDEX.md#verification-traffic-is-a-production-side-effect).

## 2026-12-18 — Separate mutation baselines from progress

- Keep immutable inventories and identity ledgers separate from compact progress
  transitions; receipt-writing cost can itself widen interruption risk.
- Reconcile the in-flight item before resuming only the unchanged authorized pending
  subset. A new inventory must not silently replace the original guard.
- See [baseline and journal contract](PATTERN_INDEX.md#immutable-baselines-and-compact-mutation-journals).
  Synthetic checks remain proposed; implementation and private receipts stay with
  the owning project.

## 2026-12-17 — Asset manifests do not prove semantic completeness

- Separate saved filenames, order and digests from visual content review; an
  unchanged secondary screen can still contradict a feature removal.
- Map changed claims across screens, locales and publication destinations, with
  explicit unknown cells and effect-specific authority for each correction.
- See [semantic asset coverage](PATTERN_INDEX.md#asset-identity-is-not-semantic-change-coverage).
  Synthetic cases remain proposed; project evidence stays in its owning repository.

## 2026-12-08 — Installation classifiers must prove repository ownership

- Git discovery can succeed through an unrelated ancestor; ancestry is not proof
  that a package-managed installation is a source checkout.
- Compare installed read-only decision paths on the same resolved root before
  retrying an update. Preserve metadata and supported safety boundaries.
- See [installation identity](UPDATE_LIFECYCLE_BOUNDARIES.md#installation-identity-ancestry-is-not-ownership).
  The regression matrix is proposed here, not executed runtime evidence; project
  implementation and acceptance receipts stay in their owning repository.

## 2026-12-05 — Replication acceptance needs directional receipts

- Separate diagnostic flags, peer journal agreement, destination application and
  origin-side acknowledgement; a counter for the reverse stream is not the receipt
  for the operation under test.
- Verify operation identity and undo targets without replacing existing history.
  A successful round trip resolves only its tested acceptance boundary, not restart
  persistence, disconnect recovery or every product workflow.
- See [directional replication receipts](PATTERN_INDEX.md#replication-receipts-need-direction-and-operation-scope).
  Synthetic review cases remain proposed; project evidence stays with its owner.

## 2026-12-01 — Inventory totals need access and consistency contracts

- **[suggested]** Enforce exclusions before traversal; filtering the final report
  cannot undo unauthorized reads. Narrow roots or report blocked coverage when
  the helper cannot enforce the required boundary.
- Separate coverage gaps from temporal consistency. A partial live-tree size sum
  is an observation, not automatically a lower bound on current storage.
- See [inventory evidence boundaries](PATTERN_INDEX.md#inventory-scope-and-observation-time-are-evidence-boundaries).
  Synthetic review cases remain proposed, not executed lab evidence.

## 2026-11-23 — Development history is not a registry release

- **[suggested] Learning note, 2026-11-23:** keep
  one explicit development source and a separate authorized registry-release step.
- Map the full source commit to a reviewed export manifest, explicit registry
  version and retrieved payload digests; a branch, upload receipt or version name
  alone does not prove content identity.
- Do not blindly sync whole workspaces or release every commit. Label unreleased
  changes and partial behavior validation without upgrading them into release claims.
- See [source-of-truth and release boundaries](SOURCE_OF_TRUTH_AND_RELEASES.md).
  The proposed exercise has not been executed in this hub.

## 2026-11-22 — A licence is not a deployment role

- Separate public code, FOSS systems, open-weights models, hosted services and professional use; a label or licence does not settle regulatory scope.
- Gate actor, activity, output, jurisdiction, applicable date and the specific exception before assigning a duty.
- Keep interaction notice, visible disclosure, machine-readable provenance and consequential-decision explanations distinct.
- Compare binding law with proposals/guidance, and preserve uncertainty instead of exporting one jurisdiction's personal-use exception to another.
- See [AI transparency and open source](AI_TRANSPARENCY_OPEN_SOURCE.md).

## 2026-11-20 — Source retries need a shared deadline and coverage state

- A timeout is an observation, not a provider-outage or credential diagnosis.
- Bound transient read retries by source and total elapsed budget; cancel expired
  requests and preserve accepted pages without claiming complete coverage.
- Keep independent healthy results and notification deduplication stable; separate
  synthetic policy checks from actual scheduled recovery evidence.
- See [Bounded read retries](BOUNDED_TASK_RECOVERY.md#bound-read-retries-by-source-and-total-deadline).

## 2026-11-18 — Approval follows risk and scoped authority

- Local versus remote is not a reliable proxy for consequence or permission.
- Reuse exact authorization, ask only for the missing material decision, and pause
  dependent effects rather than the entire task.
- Evaluate unnecessary interruptions separately from unauthorized actions; static
  instruction checks do not establish runtime behavior improvements.
- See [Human approval gate](PATTERN_INDEX.md#human-approval-gate).

## 2026-11-17 — Validator compatibility is not artifact integrity

- A checker missing application-specific semantics cannot certify or disprove
  integrity; preserve the source rather than inventing substitute semantics.
- Separate field readback, archive checksums, byte identity and native reopen.
  Report blocked native acceptance without discarding valid structural evidence.
- See [Validator compatibility](PATTERN_INDEX.md#validator-compatibility-and-native-archive-acceptance).

## 2026-11-15 — Host-origin admission precedes orchestration

- A shared SDK surface does not imply equal capabilities for bundled and external
  callers; inspect operation-specific guards instead of inferring from one flag.
- Success-only mocks hide host admission failures. Verify actual caller provenance
  before treating a workflow as integrated, then verify completion separately.
- Recover through supported capabilities without impersonating a privileged origin.
- See [Host-origin admission](PATTERN_INDEX.md#test-host-origin-admission-before-workflow-orchestration).

## 2026-11-14 — Text is not inert across native adapters

- A closed tool schema does not neutralize directives embedded in string fields.
- Trace downstream parsers; reject unsupported control-bearing text before storage
  and dispatch, including legacy rows, without silent rewriting.
- Post-result checks are evidence, not prevention; distinguish queue admission from
  final dispatch-time guarantees.
- See [Downstream interpreter boundaries](PATTERN_INDEX.md#validate-text-at-downstream-interpreter-boundaries).

## 2026-11-12 — Publication payload identity and pending states

- Reconcile the publisher's dry run with a reviewed file inventory; reserved names
  and packaging rules can silently change upload contents.
- Upload acceptance is not public availability or content verification. Inspect
  the accepted version before retrying an uncertain result.
- Keep licensing, static review, behavior tests and registry checks distinct.
- See [Skill publication contract](AGENT_SKILLS.md#publishing-is-a-content-identity-and-state-transition-contract).

## 2026-11-11 — Confinement-preserving fixture recovery

- Inspect copied modes, effective identity and policy denials before weakening controls.
- Repair only the disposable fixture; verify source hashes, forbidden-write rejection
  and previously accepted evidence independently.
- Offline helper success does not certify visual interaction or model provenance.
- See [fixture recovery](AGENT_SKILLS.md#recover-fixture-permissions-without-weakening-confinement).

## 2026-11-10 — Communication permission is not privilege delegation

- Keep message transport authorization separate from authority to disclose or act.
- Verify requester tool exposure, denial enforcement, internal exchange and external
  delivery independently; arm reply watches only after a verified send receipt.
- A rejected route does not establish its root cause or authorize a bypass.
- Generalized design and proposed checks only; no runtime certification is published.
- See [Send-only coordination](PATTERN_INDEX.md#send-only-coordination-is-not-delegated-authority).

## 2026-11-09 — Route provenance and scope-correct acceptance

- Distinguish configured intent, resolved state and actual turn execution.
- Restore override/source semantics, not just equal effective values.
- Keep future directions out of current acceptance gates; preserve dated receipts.
- These generalized protocols do not claim executed runtime regression tests.
- See [Route evidence](MODEL_PORTABILITY.md#route-evidence-and-exact-rollback).

## 2026-11-02 — Verify context loading before delegation

- File presence, discovery, loading and enforced authority are separate contracts;
  children need explicit, version-aware context checks.
- Use bounded task packets and one canonical integrator, not transcript sharing
  or competing durable-memory writers. Preserve provenance and supersession.
- Loading, denied-write and stale-revision cases are proposed checks, not claims
  of executed runtime validation or measured performance gains.
- See [Context loading contract](AGENT_SKILLS.md#context-loading-is-an-executable-contract).

## 2026-10-31 — Artifact defaults and effective rollback

- Inspect embedded runtime and compatibility defaults before concluding that a
  maintained client requires a source fork; test supported process-local options.
- Distinguish synthetic exchange coverage, live protected operations and actual
  refresh, fresh-session, restart and rotation evidence.
- Reversible deployment includes wrappers, aliases and command-resolution order,
  not only backup bytes. Verify the caller's effective route after rollback.
- See [Built-artifact inspection](PATTERN_INDEX.md#inspect-the-built-artifact-before-replacing-the-implementation).

## 2026-10-30 — Recovery must survive control and storage boundaries

- Scheduler self-control can terminate the reporting turn. Checkpoint first and
  verify business output, run state, future triggers and delivery separately.
- Recoverable moves can preserve content while changing file identity. Keep strict
  source guards, verify retained bytes and bind a separate destination inventory.
- These are generalized protocols, not claims that a synthetic lifecycle test or
  portable cleanup implementation was executed in this repository.
- See [Scheduler recovery](BOUNDED_TASK_RECOVERY.md#scheduler-control-can-cancel-its-own-recovery)
  and [Recoverable moves](PATTERN_INDEX.md#recoverable-moves-require-content-and-provenance-checks).

## 2026-10-29 — TLS trust belongs to the execution path

- Separate proxy routing, native trust evaluation, public CA availability and
  OAuth authorization; success in a different shell does not certify the runtime.
- Inspect effective state after an ambiguous mutation receipt, bind repairs to
  the approved certificate identity, and retest original clients.
- A host-level TLS response, business operation and restart-resilience test are
  distinct evidence levels.
- See [TLS trust dependency](PATTERN_INDEX.md#tls-trust-is-an-execution-path-dependency).

## 2026-10-27 — Runtime replacement needs dependency and consent evidence

- An executable can exist yet fail to launch after a shared-library transition;
  probe the exact handoff runtime rather than inferring readiness from its path.
- A runtime change can require fresh protected-storage consent. Correlate the exact
  process and access event; do not turn a timeout hypothesis into a proven cause.
- Separate restart drain, handoff acceptance, terminal update receipt and actual
  activation. Restore maintenance-paused work and verify one bounded business unit
  before declaring the maintenance workflow complete.
- See [Update lifecycle boundaries](UPDATE_LIFECYCLE_BOUNDARIES.md#runtime-transitions-present-is-not-runnable).

## 2026-10-27 — Failed operations are recovery branches

- Distinguish acquisition requirements from downstream analysis prerequisites;
  preserve valid observations with explicit source missingness and retain the
  stricter analysis gate.
- Capture a precise phase, reason and replay artifact. Diagnose with bounded
  distinct methods, record actual results, verify a correction and resume one
  bounded unit instead of ending a task at the first unfamiliar exception.
- Keep permission/quota waits and unresolved integrity as real boundaries. Put
  recovery and escalation in effective scheduled instructions, not only memory.
- See [Bounded task recovery](BOUNDED_TASK_RECOVERY.md).

## 2026-10-25 — Monitor the client ingress and its lifecycle owner

- Healthy messaging adapters do not establish availability of a native client's
  separate private HTTPS/WebSocket ingress. Verify each transport boundary.
- Compare normalized discovery summaries with raw advertisements before treating
  an omitted field as absent configuration.
- A background proxy route and an application-owned foreground claim have distinct
  shutdown, adoption and restart behavior. Resolve ownership before maintenance.
- Run deterministic condition checks outside inference; exercise missing/conflicting
  routes, probe failure, deduplication and recovery without disrupting live clients.
- Verify the actual scheduled evaluation and client acceptance separately; a saved
  checklist or successful local probe does not prove either. See
  [Ingress lifecycle monitoring](PATTERN_INDEX.md#monitor-ingress-at-its-lifecycle-boundary).

## 2026-10-25 — Preserve conditions and inspect saved chart objects

- Counts and joins need declared grains; measurements also need comparable fixed
  conditions. A group mean within a limit can still hide individual failures.
- A series stroke does not prove the saved chart uses a connected numeric-axis
  style. Check chart type, numeric references, point caches and a reimported render.
- Verify identifier text independently from numeric-looking previews, and decode
  local URL fragments before comparing them with generated heading IDs.
- Keep concrete fixtures, patches and native-execution blockers in the originating
  project; see [Typed boundary oracles](PATTERN_INDEX.md#typed-boundary-oracles-for-generated-artifacts)
  and [Count contracts](PATTERN_INDEX.md#count-contracts-before-entity-claims).

## 2026-10-23 — Preserve typed boundaries in generated artifacts

- Distinguish numeric zero from missing input with explicit predicates and literal
  contrast-case oracles applied to the saved artifact.
- Treat generation, preview, native execution and save/reopen as separate evidence;
  a blocked window probe establishes neither feature absence nor native success.
- Concrete fixtures and execution receipts stay with the originating project.
- See [Typed boundary oracles](PATTERN_INDEX.md#typed-boundary-oracles-for-generated-artifacts).

## 2026-10-21 — Define count units before deduplication

- Separate events, role occurrences, source IDs, queries and verified entities;
  query completion does not establish ownership or complete company coverage.
- Preserve unresolved missing-key occurrences and a reversible provenance bridge
  rather than merging identities by name or losing relationships during deduplication.
- Verify uniqueness at each declared grain and reconstruct all source occurrences
  with an independent oracle; keep concrete data and receipts in project repositories.
- See [Count contracts](PATTERN_INDEX.md#count-contracts-before-entity-claims).

## 2026-10-19 — Separate execution location from information flow

- Local tool processing can still expose returned content to remote inference;
  trace the tool response, model-bound payload, and retained artifacts separately.
- Sandbox enforcement applies only to routed operations. Host-side connectors and
  alternate execution paths need their own boundary evidence.
- Evaluate adoption with synthetic markers and non-destructive denial checks;
  distinguish static review and modeled policy proofs from live integration results.
- See [Local execution and data residency](PATTERN_INDEX.md#local-execution-is-not-a-data-residency-guarantee).

## 2026-10-16 — Migrate example consumers, not only landing links

- A primary-example change must update and execute the main commands and regenerate
  downstream guides, figures and reported results, not merely replace source links.
- Couple replay checks to the real public interface, expected negative controls and
  evidence limits; verify rendered and published artifacts independently.
- Project-specific implementation and verification receipts stay in their project
  repository; no operational records are copied here.
- See [Primary-example consumer migration](PATTERN_INDEX.md#primary-example-changes-are-consumer-migrations).

## 2026-10-15 — Match probes to admission and lifecycle boundaries

- Manual override denial before inference does not establish automatic fallback
  failure; retain the actual rejection phase and test recovery on its own path.
- A hot-reloaded configuration can retire the requesting turn's consumer. Readback
  plus a fresh-turn capability receipt separates configuration from live behavior.
- A device's changed capability declaration may require renewed pairing approval.
  Check the exact request rather than treating connectivity or old permissions as
  sufficient; foreground success does not establish background reliability.
- See [Probe the same admission path](PATTERN_INDEX.md#probe-the-same-admission-path).

## 2026-10-15 — Separate execution, findings and delivery

- An audit can execute successfully, discover incomplete validation, and deliver
  a report. Those are three different outcomes; a failure alert must name its axis.
- A scheduler may honor an explicit failure marker in the assistant's first line
  even when inference and delivery succeeded. Trace the marker and classifier before
  blaming the model or suppressing real alerts.
- Time-box optional research, checkpoint completed phases, and resume missing work
  across retries. Reconcile cumulative probes and unknown costs instead of reporting
  only the last attempt as the entire task.
- Mark blocked coverage explicitly without certifying health. Verify status parsing
  with independent positive/negative examples and read back the actual job contract;
  a future complete scheduled run remains separate acceptance evidence.
- Device pairing, online availability and operating-system permissions are separate
  gates too; a remembered grant or stale snapshot does not prove current GPS access.
- See [Model and workflow portability](MODEL_PORTABILITY.md).

## 2026-10-14 — Bound installation scope and integration claims

- A task-scoped package install can silently perform unrelated maintenance. Disable
  implicit update and cleanup for that invocation, then check both intended capability
  and unintended effects; deleted caches are not automatically recoverable.
- Connector authentication and resource access are path-specific. An interactive
  connector, native CLI, and scheduled fallback require separate evidence; aggregate
  application views do not confer cross-account OAuth access.
- See [Task-scoped installation](PATTERN_INDEX.md#task-scoped-installation-without-implicit-maintenance)
  and [Execution-context authorization](PATTERN_INDEX.md#authorization-is-local-to-the-execution-context).

## 2026-10-06 — Trace diagnostic labels to effective boundaries

- A generic resource error can hide a connection failure. Verify the resource first,
  then inspect the actual route and trust mechanism before changing credentials or TLS.
- Certificate pinning and TLS interception have different trust contracts; preserve
  verification and policy rather than weakening either to make a probe pass.
- A reporting guard must live in context the job actually loads. Saved text and
  effective configuration are not evidence of subsequently observed behavior.
- See [Diagnose the failed boundary](PATTERN_INDEX.md#diagnose-the-failed-boundary-not-the-error-label).

## 2026-10-05 — Release the requester before draining its runtime

- A maintenance request can retain the generation it waits to replace. Delegating
  execution does not remove that dependency while the parent lease remains active.
- Check lifecycle ownership before retrying; require a demonstrated release and
  completion path rather than assuming background execution solves the problem.
- Verify applied generation and live capability independently from installation,
  end-to-end delivery, and artifact cleanup.
- See [Lease-aware maintenance handoff](PATTERN_INDEX.md#lease-aware-maintenance-handoff).

## 2026-10-04 — Verify channel health at each boundary

- Outbound API success does not establish inbound webhook reachability. Check live
  ingress mapping, application-level signature rejection, and a fresh round trip
  as distinct evidence.
- Separate process recovery from reboot, login, and sleep availability claims.
- See [Path-specific health evidence](DEPLOYMENT_TOPOLOGIES.md#health-claims-need-path-specific-evidence).

## 2026-09-28 — Match evaluation claims to evidence completeness

- Reported totals and valid metadata cannot substitute for missing upstream evidence.
  Count unsupported checks as not assessable, not successful assurance.
- Separate a complete fictional worked example with known answers from a real-world
  ingestion evaluation; neither track establishes the other’s claims.
- Prove bounded implementation behavior from the distributed artifact with clean-run
  reproduction, deterministic outputs, and expected negative controls.
- See [Evidence completeness before evaluation realism](PATTERN_INDEX.md#evidence-completeness-before-evaluation-realism).

## 2026-09-21 — Bound lossy CLI-output compression

- Evaluated RTK 0.49.0 against real repository commands before adoption.
- It reduced `git status` output by 43% and successful `pytest -vv` output by 98%; a
  failing test kept the assertion and exit code while reducing output by 85%.
- The same release incorrectly summarized a successful `pytest -q` run as “No tests
  collected,” and produced no reduction for the tested `git log --stat` command.
- Adopted the Homebrew binary only for explicit, noisy, read-only intermediate
  commands. Native commands remain the final oracle; mutation, security, exact-read,
  failure-diagnosis, and final-verification paths bypass compression.
- Did not install the automatic OpenClaw plugin because its published 1.0.0 package
  has [CVE-2026-55249](https://github.com/rtk-ai/rtk/security/advisories/GHSA-fqgj-m2gp-mr3q)
  and the hook does not cover every active execution surface.
- Telemetry and recall storage are disabled. Because 0.49.0 persisted tracking data
  despite `tracking.enabled=false`, the local tracking database is routed to SQLite
  `:memory:` and verified absent after execution.
- See [Lossy output compression is not an oracle](PATTERN_INDEX.md#lossy-output-compression-is-not-an-oracle).

## 2026-09-20 — Admit providers with a live model receipt

- Catalog visibility, credential resolution, successful inference, effective routing,
  and post-policy tool access are distinct claims.
- Require a real request and receipt for the effective provider and model; prove
  fallback through a controlled primary failure and remove the probe afterward.
- Floating aliases improve retirement resilience for automatic routes but trade away
  fixed behavior, capability, and pricing, so revalidate them periodically.
- See [Provider admission by live receipt](PATTERN_INDEX.md#provider-admission-by-live-receipt).

## 2026-09-20 — Establish the data contract before the protocol

- A simulator, policy engine, or agent should produce one validated domain record;
  table, JSONL, CSV, MQTT, and database writers are replaceable edges.
- Record requested and applied values separately when constraints can change an
  action, otherwise the intervention disappears from the audit trail.
- Offset-aware timestamps, explicit units, provenance, quality, and schema version
  prevent ambiguity before data crosses a process boundary.
- Executable invariants catch incoherent telemetry earlier than transport-level
  success can.
- Applied in [Mini Energy AI Lab Phase 1](https://github.com/simon5530/mini-energy-ai-lab).
- See [Versioned data boundary before transport](PATTERN_INDEX.md#versioned-data-boundary-before-transport).

## 2026-09-19 — Verify the resolved execution surface

- Prompt terminology, policy allowlists, resolved runtime tools, and external effects
  are separate layers; matching one does not prove the others.
- A scheduled run can report success even when it only delivered a failure message.
  Check tool availability, workflow status, command exit status, and authoritative
  external state independently.
- Durable sessions can retain runtime or model overrides after defaults change. When
  failure occurs before inference, inspect resolved session configuration before
  troubleshooting credentials or downstream systems.
- See [Resolved execution surface](PATTERN_INDEX.md#resolved-execution-surface).

## 2026-09-18 — Verify contracts and recover unknown outcomes

- A model can draft an implementation, but consequential execution should depend on
  an independent executable oracle derived from an inspectable contract.
- Formal proof establishes conformance to the encoded specification, not that the
  specification captures the intended behavior. Boundary tests and review must detect
  weak constraints and trivial solutions.
- Stable checks should become versioned schemas, tests, policies, or proofs so later
  runs reuse evidence instead of repeating model self-review.
- A restart or interrupted mutation makes the result unknown. Read authoritative state
  before retrying or claiming completion.
- Diagnose through the real product path when possible. Installation, process health,
  visible integration, and functional behavior are separate completion criteria.
- See [Verification over trust and unknown-outcome recovery](PATTERN_INDEX.md#verification-over-trust).

## 2026-09-18 — Govern agent effects, not private reasoning

- When an external requester is also an agent, its internal prompt, model, tools, and
  reasoning are neither observable nor a trustworthy enforcement surface.
- Put deterministic controls at ingress, data access, tool invocation, network egress,
  and commit points. Treat every call as a new authorization decision.
- Workflow orchestration specifies the expected path; a policy-enforced action zone
  preserves safety invariants even when an agent takes an unexpected path.
- Sandboxes, gateways, identity systems, policy engines, approvals, and audit logs are
  complementary layers. No single layer proves that a business effect is safe.
- Existing projects already cover much of the generic infrastructure. Differentiate
  through a narrow domain state machine, explicit authority labels, reversible
  effects, and measurable reduction in human interruption.

## 2026-09-17 — Failover must be proven, not merely configured

- A heartbeat failure after quota exhaustion can mean the entire model chain was
  attempted and exhausted; it does not prove that failover was skipped.
- In this incident, the primary route exhausted its subscription, one weak Ollama
  model timed out, Google returned quota exhaustion, and a local Ollama route was
  unreachable. The configured chain increased latency without providing recovery.
- The safe interim state is an empty fallback list for every agent: fail fast and
  visibly until an independent, high-quality provider passes a live runtime probe.
- Security audit heuristics use both known model-family quality tiers and a separate
  parameter-count warning. They are admission screens, not substitutes for workload
  evaluation.
- Remove an unused provider rather than preserving a synthetic or plaintext API-key
  marker. Pin external official plugins to exact versions and verify registry metadata,
  package locks, plugin loading, and compatibility.
- Heartbeat inference and heartbeat delivery are separate failure domains. A healthy
  model cannot deliver an alert when no owner route resolves; diagnose both layers.

## 2026-09-17 — Bounded private-context enrichment

- A public-facing agent does not need direct access to owner memory to benefit from
  it; a fixed owner workflow can retrieve context and return only derived candidates.
- Schema-level provenance labels make the boundary testable: `main_memory` requires
  an explicit scheduling-preference or time-boundary basis, while `policy_only`
  cannot claim one.
- Empty or irrelevant memory search results are a normal condition. The safe behavior
  is to use typed request constraints, not to manufacture a personal preference.
- Private context can influence a reversible candidate, but it cannot grant authority
  to confirm a consequential commitment.

## 2026-09-16 — Prove authority flow before adding data sources

- Calendar access does not make an unreliable agent handoff safe.
- First prove correlation, expiry, owner approval, and bounded return delivery inside
  one runtime; then carry the same typed capability across A2A.
- Without an authoritative schedule source, proposed times are candidates rather
  than tentative availability.
- Tool permissions should reflect real runtime state: the current Guest can use its
  own memory but does not have Node, Calendar, owner-memory, or transcript access.
- External adapters should enrich a proven state machine, not redefine who has
  authority to confirm a commitment.
- A live same-runtime test proved that tool factories can enforce both agent identity
  and exact session allowlists: Main and an unrelated Guest could not see the
  requester tools, while the intended Guest completed candidate → owner approval →
  confirmed-status retrieval.
- Generic cross-agent messaging and Gateway-wide transcript visibility were then
  disabled. The typed broker continued to work because its capability boundary does
  not depend on arbitrary session access.

## 2026-09-16 — A2A transport versus capability safety

- A2A standardizes discovery, Agent Cards and Skills, Messages and structured Parts,
  Task lifecycle, protocol bindings, and authentication advertisement.
- Authentication identifies a caller; the A2A server still implements per-Skill,
  data-level, and action-level authorization.
- A2A Messages can carry untrusted text or files, so protocol compliance alone does
  not prevent prompt injection or instruction smuggling.
- A typed capability broker can later become an A2A Skill; its validation, derived-
  data boundary, approval policy, idempotency, and audit remain application logic.

## 2026-09-16 — Brokered internal agent handoff

- Two agents on one Gateway can coordinate without adopting a cross-system A2A
  protocol.
- A generic cross-agent message tool enlarges prompt-injection and transcript-access
  risk; a typed capability broker is the narrower control surface.
- Guest access can stay minimal while the owner agent returns derived availability,
  requests human approval, commits a selected slot, and signals final status.
- Add a standard A2A protocol only when independently administered agents need
  discovery, authentication, portable task exchange, and status interoperability.

## 2026-09-15 — Conversation-first coordination

- A workflow can use messaging as its command surface and a calendar as its visual
  system of record without creating a new destination application.
- Natural-language extraction produces a candidate, not permission to act.
- Agent-to-agent coordination should exchange minimal proposals, authority labels,
  and expiry rather than raw calendars or chat history.
- Priority scoring should recommend conflict resolution; it must not silently grant
  authority to displace a confirmed commitment.
- A separate tentative calendar makes reversible agent holds visible without
  confusing them with confirmed events.

## 2026-09-15 — Ingress, gateway, nodes, and migration

- A webhook is an event contract; ngrok and Tailscale are transport/exposure choices;
  the gateway is the runtime authority.
- Public SaaS webhooks and private wearable access require different ingress trust
  models even when they reach the same gateway.
- Moving a tunnel does not move the gateway, and adding a GPU does not improve the
  gateway control plane by itself.
- Add devices, sessions, agents, nodes, and gateways for different reasons; one active
  gateway is the simplest safe default.
- A verified backup becomes recovery evidence only after a restore rehearsal.
- See [Deployment topology and migration](DEPLOYMENT_TOPOLOGIES.md).

## 2026-09-15 — Milestone-based learning capture

- Automatic context compaction is a runtime safeguard, not a controllable workflow
  hook.
- Durable learning should be captured when a decision, diagnosis, protocol, security
  boundary, or verification becomes reusable.
- Public notes are curated engineering artifacts rather than exported chat logs.
- See [Learning capture workflow](LEARNING_CAPTURE.md).

## 2026-09-14 — Selective adoption of external agent skills

- Agent skills are executable operating procedures and supply-chain dependencies,
  not just prompt snippets.
- Precise context pointers, progressive disclosure, shared domain language, and
  checkable completion criteria improve reliability without bloating global context.
- Adopted `diagnosing-bugs`, `domain-modeling`, and `writing-for-agents` from a
  pinned, reviewed upstream revision; deferred workflows that require unnecessary
  questioning, issue-tracker ceremony, or sub-agents.
- See [Agent skill design and adoption](AGENT_SKILLS.md).

## 2026-09-14 — Memory source/index identity

- Durable memory files and their semantic index are separate layers.
- An index-source mismatch can pause semantic recall without deleting source files.
- Validation requires both healthy index state and a real retrieval query.
- Reindexing the main workspace produced 15 files and 107 chunks with a valid identity.

## 2026-09-14 — Public repository security baseline

- Secret scanning must cover both the current tree and complete reachable history.
- Commit author email is public metadata and should use a GitHub noreply address when
  personal email disclosure is not intended.
- GitHub Secret Scanning, Push Protection, Dependabot, and private vulnerability
  reporting complement local scanners; none replaces manual semantic review.

## 2026-09-13 — Agent/session/channel separation

- One agent can own many sessions.
- Per-peer sessions isolate short-term context.
- Separate agents add workspace, memory, session-store, and tool-policy boundaries.
- Provider-issued IDs are authorization inputs; display names are not.

## 2026-09-13 — Private BYOA transport

- Loopback protects the local service boundary.
- Tailscale Serve makes it reachable to authenticated tailnet devices.
- Bearer authentication remains necessary behind the private network.
