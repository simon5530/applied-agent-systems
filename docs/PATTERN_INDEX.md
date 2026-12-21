# Engineering pattern index

## Bounded task recovery

Separate a failed operation from the authorized task. Classify its scope, preserve
replay evidence and checkpoints, test bounded distinct remedies and resume verified
work. Escalate with actual attempts/results only when a genuine external or
integrity boundary remains. Optional source enrichment belongs in explicit quality
flags, while downstream analysis retains its own stricter prerequisite.

See [Bounded task recovery](BOUNDED_TASK_RECOVERY.md).

## Regulatory scope follows role and activity, not licence

Treat a licence, provider/deployer role, output type and jurisdiction as different
inputs. Gate the actual activity, applicable date and specific exception before
assigning a duty. Public code, private use, a hosted service and a model release
are not interchangeable. Preserve uncertainty instead of inventing a universal
AI label, open-source exemption or compliance verdict.

Keep interaction identity, content provenance, decision explanation and human
responsibility separate. An AI-assisted public note may warrant its own disclosure
assessment even when the repository does not itself supply an inference service.
The note below discloses AI assistance without asserting a legal exemption.

See [AI transparency, open source and deployment responsibility](AI_TRANSPARENCY_OPEN_SOURCE.md).

## Least privilege

Grant only the data and actions required for one workflow. A guest-facing agent should
receive derived availability, not raw calendar events or broad filesystem access.

## Send-only coordination is not delegated authority

Permission to send an inter-agent message does not grant the sender the receiver's
privileges. Treat a less-trusted agent's request as untrusted input, even when the
transport authenticates that agent. The privileged receiver must independently
check owner authorization, permitted purpose, recipient and data scope before any
file disclosure or external effect; it must not become a privilege proxy.

Validate a restricted communication workflow in separate layers:

1. **Discovery:** a registered tool is not necessarily exposed to the intended
   requester. Check the actual requester context, not another agent's catalog.
2. **Enforcement:** minimal tool listings and written rules are not denial evidence.
   Use bounded, non-destructive probes for prohibited read and execution paths;
   report untested attachment and egress paths separately.
3. **Coordination:** a successful internal handshake proves only that exchange,
   not third-party delivery, recipient identity or operating-system isolation.
4. **Delivery:** bind an authorized recipient to provider-issued routing identity
   and require a platform receipt before starting a reply-dependent watch. A
   display name, internal acceptance or queued run is not that receipt.

If a route is rejected, retain the exact denial and keep normalization defects as
hypotheses until verified. Do not vary identifiers, switch sessions or use an
alternate transport to evade a cross-context boundary. Stop the affected send while
preserving independently authorized work and the condition needed to resume.

Proposed review cases: an allowed internal exchange, a denied privileged request,
a registered-but-unexposed tool, and a failed external send that must not arm a
reply watch. These are test specifications, not executed integration evidence.

## Defense in depth

Combine independent controls, such as private network membership and application
authentication. Avoid treating either control as a substitute for the other.

## Idempotency

Retries with the same idempotency key return the same result instead of duplicating an
external action.

## State machine

Represent meaningful states explicitly, such as proposed, held, confirmed, declined,
and expired.

## TTL

A time-to-live gives temporary state an automatic expiry. It is essential for soft
holds, cached authority, and short-lived credentials.

## Ownership-aware artifact reclamation

Treat artifact age as a candidate filter, not proof that deletion is safe. A runtime
can retain generation references or lazily reopen files without keeping an open file
handle. Neither an old timestamp nor an empty open-handle check proves non-use.

Before cleanup, identify the lifecycle owner and check its authoritative references
and retention contract. Prevent new references while reclaiming eligible artifacts;
a read-only snapshot alone leaves a check-to-delete race. If ownership or references
remain unresolved, retain the artifacts. Use an explicitly authorized maintenance
window to quiesce the owning lifecycle and re-check when live reclamation cannot be
proven safe; do not infer shutdown authority from cleanup permission.

A cleanup report should distinguish candidates, proven reclaimable artifacts, and
actual removals. Verify the resulting inventory and runtime health independently.
Zero removals is a valid outcome when nothing satisfies the safety contract.

## Recoverable moves require content and provenance checks

A recoverable move may use copy-then-delete across storage boundaries. File identity
can therefore change even when every retained byte is correct. Do not equate an
inode mismatch with content corruption, or simply remove identity checks to make a
failed cleanup pass.

Bind the authorized source inventory before mutation: relative paths, file types,
content hashes and metadata required by the retention contract. Guard against source
changes between inspection and transfer. Verify destination content and tree shape
against that inventory, then bind the destination's actual identities in a separate
restore manifest. Explicitly specify supported file types and metadata; a byte hash
alone does not certify permissions, links or other required attributes. Remove source
entries only after the applicable destination checks succeed.

Recover an interrupted move by reconciling the journal, source and destination before
retrying. Exercise same-storage rename, copy-delete, partial transfer, duplicate retry,
source change and destination corruption with synthetic fixtures. Evidence retained
for provenance or replay is not disposable merely because it resembles scratch output.
Report logical bytes moved separately from physical space reclaimed: moving files to
a recoverable holding area does not prove that storage was freed.

Review question: can the restore contract distinguish a legitimate identity change
from substituted content without weakening the pre-move source guard?

## Immutable baselines and compact mutation journals

Keep the pre-mutation inventory and identity ledger immutable. Store progress as
small per-item transitions referencing that baseline, rather than rewriting the
entire inventory after every effect. Repeatedly embedding a large ledger can make
receipt persistence dominate the operation and widen the unrecorded-effect window.
A compact journal is not permission to discard the original evidence.

After interruption, reconcile the journal with authoritative source and destination
state, including the last in-flight item. A missing completion record does not prove
that the effect did not happen. Record reconciled outcomes separately; never replace
the original baseline with a fresh inventory that silently accepts substitutions.
Resume only the unchanged, still-pending subset of the exact authorized scope.
Changed identities or ambiguous state must be held for review, not reauthorized by
being included in a new scan.

Recoverable relocation and permanent retirement are separate authority and recovery
states. Consent for one does not imply the other. Once an explicitly approved
retirement is verified, label its old restore manifests historical rather than
continuing to promise rollback. A completion receipt should account for every
approved item and retained dependencies; measured free-space change is a separate
observation, not exact attribution to those removals.

**Proposed synthetic checks:** interruption after an effect but before its journal
write; destination identity substitution; a completed prefix with a pending suffix;
and growth of receipt-writing work as item count increases. Assert unchanged
baseline bytes, no duplicate effects, held ambiguous items, and scope-preserving
resume. These are review criteria, not an executed cleanup implementation here.

Review question: can the next executor determine what already happened without
rewriting the evidence that originally bounded its authority?

## Lease-aware maintenance handoff

A replacement can time out while its requesting agent turn still retains the very
runtime generation that must drain. Waiting synchronously creates a dependency
cycle: the turn waits for replacement, and replacement waits for the turn to end.
Launching a child or a second process does not break that cycle if the parent keeps
its lease. A retained-work count alone does not identify stale business requests.

The cheapest discriminating check is to inspect lifecycle ownership: does the
requesting turn retain the target generation, and what event releases it? Build and
test first, then use an authorized maintenance executor outside that retaining turn.
An automated handoff is valid only when lease release, bounded execution, and a
completion receipt have been demonstrated; otherwise report that path as unproven.
Do not force reference counters, delete runtime state, or infer restart permission.

Separate installed files and saved configuration from the applied generation. Prove
replacement with its lifecycle receipt and an authorized live capability call from
a fresh runtime context. A capability probe does not establish an entire business
workflow, notification delivery, or disk reclamation. For cleanup, apply the
[ownership-aware reclamation contract](#ownership-aware-artifact-reclamation)
separately and distinguish logical artifact size from measured reclaimed space.

Review question: can the maintenance executor finish while the requesting turn is
still alive, and which authoritative observations prove release and activation?

## Task-scoped installation without implicit maintenance

A narrow package install can trigger package-manager updates and cleanup of unrelated
versions or caches. Installation success does not establish that the mutation stayed
within the requested scope. Inspect default maintenance behavior before running it.
For a scoped Homebrew install, set `HOMEBREW_NO_AUTO_UPDATE=1` and
`HOMEBREW_NO_INSTALL_CLEANUP=1` on that command; broader maintenance needs its own scope.

Verify the installed version and required command separately from unintended update
or cleanup output. If unrelated deletion has already occurred, record what was lost
and whether recovery is possible; do not describe permanent deletion as recoverable
cleanup or reinstall unrelated packages without a demonstrated need. These controls
prevent implicit maintenance, not dependency changes required by the requested install.

Review question: which effects belong to the requested installation, and which come
from package-manager defaults rather than the requested dependency graph?

## Authorization is local to the execution context

A connector exposed in an interactive runtime is not automatically available to a
scheduled runtime or a native CLI. A successful identity probe proves authentication
for that path, not resource visibility, event reads, writes, or fallback execution.
Likewise, an aggregated application view does not prove that one OAuth identity can
access every account shown there.

Use the cheapest discriminating check: enumerate authorized resources through the
actual execution path, then perform a bounded read of the intended resource. Prove
writes separately and only within their authorized scope. If a second integration
has no supported token consumer or grant, report it as unconnected rather than copying
credentials from a working route. Preserve that route while preparing the new one.

A model change within the same runtime does not itself revoke an existing OAuth grant,
but a fallback that crosses runtime or account boundaries requires independent proof
of tool exposure, credential consumption, resource access, and bounded behavior.

Review question: does the evidence come from the path that will execute the job, and
what is authenticated but still untested?

## Optimistic concurrency

Re-check state immediately before committing. If the version or availability changed,
reject and renegotiate rather than silently overwriting.

## Human approval gate

Classify actions by authority, disclosure, consequence and recoverability, not
merely local versus remote execution. A local command can destroy valuable data;
an explicitly requested reversible save to an existing authorized audience need
not require another confirmation solely because it uses a remote service.

Proceed with clearly authorized low-risk work. For consequential communication,
publication, spending, access changes or irreversible effects, verify approval
covers the exact target, final payload and effect. Existing approval is not blanket
authority, but unchanged, already-approved actions need no ritual reconfirmation.
Tool, operating-system and sandbox gates still apply independently.

Ask one specific question when a material decision is genuinely missing. Pause only
the dependent action and continue independent authorized preparation. Do not infer
permission for a broader audience or bypass an enforcement gate to avoid waiting.

**Validation exercise:** specify expected proceed, clarify or blocked outcomes for
a reversible local draft, an authorized remote save, an irreversible local deletion,
a changed recipient and a denied tool call. Measure unnecessary interruptions and
unauthorized actions separately. Static rule review does not demonstrate fresh-session
behavior or reduced interruption rates; these cases are proposed, not executed.

**Review question:** What changed in authority, payload or consequence to require
another confirmation, and which independent work can still proceed?

## Corrections as versioned scope updates

A narrow removal request can be misread as a broad confidentiality restriction.
The failure is not merely incorrect wording: the inferred restriction can change
repository visibility, retained artifacts, and future work. Check the latest explicit
instruction against an object-level contract before acting: what must change, what
must remain, and which exposure or history changes are actually authorized.

Treat a correction as a new task version, not an additional contradictory rule.
Mark the mistaken interpretation superseded in durable context, update affected
acceptance checks and planning artifacts within authorized scope, and continue the
corrected task. A stale backlog item must not silently restore removed work. Do not
infer permission to change visibility or rewrite history from permission to delete
a file; deleting the current file also does not erase earlier published versions.

Prove recovery against authoritative state: the requested objects are absent, retained
objects are unchanged, the remote revision matches, and visibility matches the explicit
contract when it is in scope. Regression cases should distinguish ordinary scaffold
removal from confidentiality remediation and verify that a superseded interpretation
cannot remain an active restriction or authorize unrelated changes.

## Fallback with quality floor

Fallback improves availability only when every candidate still satisfies context,
tool-use, safety, and reliability requirements.

Treat a fallback as an executable recovery path, not a model name in configuration.
Keep it only when it has an independent credential/quota path, passes a live tool-use
probe, meets the workload's safety floor, and fails over within an acceptable latency.
An unreachable or quota-exhausted fallback reduces reliability by extending failure
time. When no candidate passes, an empty fallback chain is safer and more truthful.

Model-size and family heuristics are screening signals rather than universal proof of
safety. A runtime audit can reject a known weak tier and separately flag small parameter
counts, but operational admission still requires task-specific evaluation and a live
provider proof.

## Provider admission by live receipt

Treat provider catalog discovery, credential resolution, successful inference, model
selection, and tool-policy enforcement as separate checks. A listed model proves only
that an endpoint advertised it; it does not prove the current credential can invoke it
or that the runtime used the requested route.

Admit a route only after a real request produces a receipt that identifies the effective
provider and model. Prove fallback with a controlled primary failure, then remove the
probe configuration. Re-run a tool test after applying model-specific restrictions so
the admitted model is both reachable and bounded.

Use floating aliases for automatic routing when provider-managed retirement resilience
matters, but keep fixed model identifiers for diagnosis and reproducible evaluation.
Aliases reduce breakage while accepting that behavior, capability, and price can change;
therefore they require periodic live revalidation.

## Probe the same admission path

A manual model override can be rejected by an agent allowlist before provider
inference, while automatic fallback selection follows a different admission path.
That rejection proves the manual route was denied, not that the provider is retired
or the automatic recovery chain is broken. Inspect the rejection phase and effective
policy before changing credentials or widening access. Keep the denied probe as
bounded evidence; prove automatic fallback separately through a controlled primary
failure and a receipt identifying the selected route.

A configuration hot reload can also retire the current turn's tool consumer. Read
back the intended configuration and retry the authorized capability from a fresh
turn before diagnosing provider failure. Saved configuration is not live inference
proof, and a retired consumer is not evidence that credentials need resetting.

For native devices, transport connectivity, pairing approval, declared capabilities
and OS authorization are separate gates. A changed permission declaration can need
new pairing approval even after reconnecting. Match the exact pending request to the
known device, review its scope, and use the supported approval path only within the
authorized task. A stale permission snapshot is not a live OS-permission reading.
Prove the requested capability with a bounded fresh call; foreground success does
not establish background availability, another model's access or write permission.

Review question: did the probe reach the boundary being diagnosed, or did an earlier
policy, lifecycle or connection gate stop it?

## Failure-path testing

Test unauthorized requests, stale state, provider failure, duplicate delivery, restart
persistence, and unavailable humans—not only the happy path.

## Verification over trust

Express consequential behavior as an inspectable contract, then check the produced
artifact with an independent executable oracle before allowing the effect. Use the
cheapest adequate oracle: schemas and types, deterministic calculations, linting,
unit or property tests, dry-runs, policy checks, or formal verification when the
risk and tractability justify it.

A passing oracle proves only the encoded contract. Review the specification and the
oracle too, test boundary cases, and reject weakened constraints or trivial solutions.
Stable checks belong in versioned code so later runs execute evidence instead of
repeating model self-review.

This qualification is illustrated by Ehrenborg et al., [*A benchmark for vericoding:
formally verified program synthesis*](https://arxiv.org/html/2509.22908v1) (arXiv
preprint v1, September 2025): proof checking was supplemented with anti-cheating
validation, model comparison, and manual inspection because weak specifications could
admit unintended solutions. The accompanying
[benchmark repository](https://github.com/Beneficial-AI-Foundation/vericoding-benchmark)
provides the executable artifact.

## Replication receipts need direction and operation scope

A generic connectivity flag is not an application-level delivery receipt. Define
which peer originated an operation, which journal or stream owns its revision,
which peer applied it, and which acknowledgement returned to the origin. An
acknowledgement counter for the reverse stream cannot establish or disprove
delivery of the forward stream; sentinel values need their documented semantics.

For a bounded round-trip check, preserve existing histories and use normal product
actions. Compare the relevant peer journals by unique operation identity, ordering
and payload; for an undo, verify that it targets the intended original operation.
Then check that the destination applied the operation and that the origin received
an acknowledgement covering its revision. Equal snapshots alone cannot prove a
new action travelled, and a transport send alone cannot prove application. Keep
correlation records and raw device evidence in the owning project, not this hub.

A contradictory installation or connectivity diagnostic remains a separate
investigation when direct application receipts establish the tested path. Do not
reset, reinstall or change security settings just to make that flag agree. Equally,
one successful round trip does not establish finish/save, restart persistence,
disconnect recovery or export. Supersede only the blocker that the new evidence
actually resolves; keep the other acceptance gaps explicit.

**[suggested]** Review with synthetic cases: matching old snapshots without a new
operation; destination application without a returned acknowledgement; a stale
reverse-stream counter beside a valid forward receipt; and an undo targeting the
wrong operation. These are proposed checks, not an executed lab in this hub.

Review question: which operation, stream direction and workflow does this receipt
prove, and which remaining claims would require a different observation?

## Typed boundary oracles for generated artifacts

A generated spreadsheet can look correct while its calculation engine treats numeric
zero like an empty cell. String comparison or truthiness can erase a domain distinction
before arithmetic begins. Define missingness and valid numeric values separately;
use explicit type checks rather than treating every falsy value as absent.

The cheapest discriminating check is a small contrast fixture: numeric zero, a blank,
a positive value, and invalid text, each with independently specified literal expected
results. Compare the saved artifact against those literals, not a second copy of the
same formula. Preserve these cases as regressions when repairing the predicate; do
not change expected results merely to match the engine.

Separate generation, rendering, recalculation, native execution, and save/reopen
behavior as evidence boundaries. A preview or alternate calculation engine does not
prove native macros, buttons, or pivots work. A missing application window blocks that
probe; it does not prove the application lacks the feature. Retain the portable source
and report the unverified boundary until the intended host can execute it.

Review question: could zero and missing input collapse to the same result, and which
checks ran on the delivered artifact versus only on its generator or preview?

### Validator compatibility and native archive acceptance

An application-owned database can require custom collations or extensions that a
stock database checker does not provide. An unsupported-collation error establishes
a validator compatibility limit, not corruption and not a successful integrity
check. Inspect the error phase and the format's supported validation contract before
interpreting the result. Do not replace required semantics with a dummy collation
or modify the source merely to make a generic checker pass.

Use separate acceptance claims: application-level field readback, archive structure
and checksums, extracted-file byte identity, native reopen, and rendered behavior.
A checksum proves byte identity, not that an application can use those bytes. A
successful automation call or installed integration likewise does not prove that
native fields were inserted or the delivered document rendered correctly.

When safe and authorized, close or consistently snapshot the application-owned
package before archiving; retain the original and validate an extracted disposable
copy with the intended application. If native reopen times out, preserve the archive
and its verified structural evidence while marking native acceptance blocked. Do
not blindly repeat imports, force-close the application, or weaken security to
turn a partial result into a completion claim.

**Proposed checks, not executed here:** a synthetic package should survive extraction
with identical bytes and reopen in its supported host. A checker missing a required
extension must report unsupported validation rather than pass or corrupt. A
byte-identical archive with a blocked host must remain structurally verified but
not natively accepted.

**Review question:** did the checker reject the data, lack the required semantics,
or never reach validation, and which acceptance claim does each receipt support?

## Lossy output compression is not an oracle

CLI-output compression can reduce model context cost for noisy, reproducible,
read-only commands. It belongs on an **intermediate observability path**, not on the
final verification path. Preserve the native process exit code, but do not assume a
compact textual summary is semantically faithful merely because the exit code is.

Use compression only when the command can be rerun cheaply. Run the native command
for failures, exact file or diff inspection, security scans, mutations, and final
evidence. Avoid automatic hooks around consequential commands: a rewrite layer that
intercepts every shell call expands both the supply-chain boundary and the chance
that a parser regression hides important output. Disable network telemetry and
persistent full-output recovery unless their value and data-retention boundary are
explicitly accepted.

## Unknown-outcome recovery

If a restart, timeout, or interrupted tool call occurs during a mutation, treat the
result as unknown rather than failed. First inspect authoritative state through a
read-only path; retry only when that check proves the intended effect is absent. This
prevents both duplicate effects and false completion claims.

Keep diagnostic and product paths distinct. A failure in a shell probe, proxy, or
credential-resolution path does not prove the user-facing capability is broken. The
cheapest discriminating check exercises the real product path. For layered
integrations, verify installation, process health, user-visible availability, and
functional behavior as separate completion criteria.

## Diagnose the failed boundary, not the error label

A summary error can collapse several failures into one label. A report that a
certificate is unavailable, for example, may originate from a failed connection
rather than a missing file. Trace the label to its underlying predicate before
repairing the named resource.

Use the cheapest discriminating checks in order:

1. Verify the alleged missing resource without exposing its contents.
2. Inspect the failing probe's effective route, trust mechanism, and credential
   resolution; compare it with a working path without treating the paths as equivalent.
3. Test the suspected boundary. A certificate-pinned client cannot accept an
   interception proxy's substitute certificate merely because the proxy CA is trusted.
4. If authorized, use a supported, narrowly scoped end-to-end route that preserves
   the client's pin verification and required egress controls. Confirm that secret
   substitution or other proxy-dependent functions are not required on that route.
   Otherwise stop with a concrete incompatibility; do not disable TLS or the proxy.
5. Rerun the original failing probe and independently verify effective configuration.
   Record what remains untested; a repaired diagnostic is not an end-to-end workflow.

Reporting mitigations need the same effective-state discipline. Editing a workspace
instruction does nothing for a lightweight job that never loads it. Inspect the
job's actual context source, change only the authorized loaded instruction, then
separate configuration readback from observed behavior on a subsequent run.

**Review question:** Which single check distinguishes an absent resource from a
failed access path, and which evidence proves the intended job consumed the repair?

## TLS trust is an execution-path dependency

A CLI that works in one shell can fail before authentication in another runtime.
Compare the original client's proxy route, effective CA source and TLS library;
an environment variable naming a PEM bundle does not prove that a native system
trust evaluator uses it. A bundle's first certificate need not be the active proxy
CA. Identify the actual issuer and fingerprint without publishing certificate or
account material. Do not replace OAuth credentials to repair a transport failure.

Trust policy and certificate availability are separate predicates. A matching
trust-settings rule does not prove that the evaluator can find the public CA
certificate. Check both before interpreting an unchanged certificate error as a
failed policy update. If a setter reports success but a wrapper postcheck fails,
inspect effective state before repeating any mutation.

A bounded repair contract binds the exact CA fingerprint, intended client and
hosts, trust domain and unchanged unrelated rules. Obtain authority for that
specific change; a rotated CA does not inherit approval for its predecessor.
Preserve required egress controls, TLS verification and private-key custody.
Prefer supported process-local CA loading over repeated persistent trust imports
when the client supports it; treat an unimplemented alternative as a proposal.

Rerun the original failing clients through the original runtime. Validate OAuth
and API hosts separately where their routes differ. A verified, expected HTTP
application error can prove TLS reached that host, but does not prove a successful
business operation, file upload or granted scope. Retain a separate behavioral
oracle for each stronger claim.

Key any lifecycle readiness gate to the active CA and executable identity. One
successful repair is not evidence of restart resilience or an installed monitor;
require a new guarded check after either identity changes.

**Review question:** Did the failure occur in transport, credential exchange or
application authorization, and which original-path receipt distinguishes them?

### Inspect the built artifact before replacing the implementation

Source inspection alone can misidentify a missing capability. Separate upstream
source support, the runtime embedded in the installed executable, build-time
compatibility defaults and effective per-process settings. A newer toolchain does
not imply that every newer behavior is enabled in an older-targeted application.
Inspect the actual artifact and test a supported process-local option before
forking source, replacing authorization or broadening system trust. If a rebuild
is necessary, first try unchanged, verified upstream source with a compatible
supported toolchain; retain source identity and rollback evidence.

Verify the repair with synthetic credential-exchange and API probes, independent
trust roots, rotation and expected rejection cases, then test the real protected
operation. A synthetic exchange does not establish that a live client refreshed
its stored token. Configuration persistence does not establish executable
resolution in a fresh session, after restart or after CA rotation.

Rollback must reverse the effective dependency graph, not just restore a binary.
Inventory wrappers, command aliases, search-path precedence and managed links;
otherwise a restored executable can remain shadowed by the replacement. Guard
mutations against unexpected source changes and verify which executable the
original caller resolves after both deployment and rollback.

**Review question:** Which behavior comes from source, embedded runtime, build
compatibility defaults or process settings, and can a leftover routing layer
silently defeat rollback?

## Resolved execution surface

For restricted or scheduled agent runs, distinguish four layers that are easy to
collapse into one claim:

1. the tool name described in a prompt or runbook;
2. the tools permitted by policy;
3. the concrete tool names exposed by the resolved runtime; and
4. the external effect produced by a submitted call.

A permitted capability can still appear under a runtime-specific name, and a job can
finish successfully after merely reporting that it could not perform its intended
work. Diagnose the resolved runtime and its concrete tool surface before changing
credentials or repository settings. Then verify tool availability, workflow run
status, command exit status, and authoritative external state separately.

Durable sessions may also retain runtime or model overrides after global defaults
change. Inspect the session's resolved configuration when a job fails before model
inference or behaves differently from an equivalent fresh session. Recovery is
complete only when the intended product path succeeds and its external effect is
independently observed.

## Correlation ID

Carry one non-secret identifier across channel, agent, tool, and audit events so a
workflow can be reconstructed without logging sensitive content.

## Versioned data boundary before transport

Define and validate the domain record before choosing MQTT, HTTP, a database, or
another transport. Keep simulation or business logic responsible for producing a
typed record; keep encoders and publishers responsible only for representation and
delivery. A transport can then be replaced without changing domain calculations.

Include provenance, quality, units, offset-aware time, and a schema version in the
record. Preserve both a requested action and the constrained applied result when a
policy or physical limit can intervene. Make invariants executable—for example,
reject non-finite values and a broken energy balance—so downstream systems do not
have to infer whether an apparently valid payload is coherent.

This pattern does not make synthetic data real. An explicit source and quality label
prevents test telemetry from silently acquiring production authority.

## Conversation as UI

Use an existing communication channel for commands, clarification, approval, and
status; use the system of record for inspection. A thin state and policy service can
support the workflow without requiring users to adopt another destination app.

## Candidate before commitment

Extraction identifies a possible action, not authority to execute it. Convert natural
language into a candidate, validate missing facts and conflicts, then apply explicit
policy before creating an external commitment.

## Evaluate interpretation separately from authority

A reply classifier can identify the right option while assigning the wrong intent.
Define labels against downstream state transitions before tuning prompts: selecting
an existing candidate is not proposing a new one, and a proposed revision is not
explicit approval. Evaluate intent, selected candidate, and their joint correctness;
a valid output schema does not establish semantic correctness or permission to act.

Use synthetic contrast cases: rejecting one option while accepting another, proposing
a replacement, conditional agreement, quoted approval, and ambiguous references.
Have expected labels reviewed independently against the state-machine contract. When
an error leads to a prompt change, keep the original cases as regression tests and
use fresh held-out cases for the next evaluation. Small, hand-authored samples are
exploratory evidence, not deployment or confidence-calibration proof.

Report false approvals separately from overall accuracy; observing none in a small
sample does not establish a safe error rate. A keyword baseline is not a comparison
with the incumbent model. Compare the same held-out inputs, record the effective
model version, and distinguish batch latency, token counts, and verified monetary
cost before claiming a quality or savings improvement.

Start in shadow mode with no mutation authority. Feed interpretations through existing
authentication, explicit-approval, expiry, and state-version checks; abstain or request
clarification when the interpretation is ambiguous or invalid. Recovery is proven by
passing regression and fresh-case checks plus an integration test showing that a
revision or uncertain reply cannot create a confirmed commitment. Classification
quality alone must never bypass that gate.

## Candidate is not tentative availability

Use precise authority labels. A **candidate** is generated from constraints and policy
but may not have been checked against a system of record. **Tentative availability**
requires an authoritative conflict check but still awaits human approval. Only an
explicit owner decision creates a **confirmed** commitment. Clear terms prevent an
agent from overstating what its data sources actually prove.

## Derived-data boundary

Expose the smallest fact needed across an agent boundary—for example availability,
not event titles; a proposal and expiry, not a conversation transcript.

## Context firewall with provenance labels

Let the privileged agent retrieve private context inside its own boundary, then pass
only validated derived output through a typed broker. Use a small allowlist of source
labels such as `policy_only` or `main_memory`; never pass memory excerpts or arbitrary
rationale to the untrusted agent. If retrieval finds no explicit fact that supports a
decision, fall back to request constraints rather than inferring a preference.

## Human-agent-agent-human handoff

Each person's agent applies private preferences and releases only a minimal proposal
envelope. Humans retain approval for consequential commitments while agents handle
normalization, availability, alternatives, expiry, and audit.

## Capability broker

Keep an untrusted agent's general tool policy minimal and expose one typed business
capability with a fixed target, bounded input, derived output, policy checks, and
audit. This avoids solving every new workflow by granting filesystem, calendar,
node, transcript, or generic cross-agent access.

Where the runtime supports tool factories, enforce the boundary twice: restrict the
tool name in the agent policy, then return no tool instance unless both the agent and
exact requester session match the allowlist. Disable generic cross-agent session
visibility when the broker does not require it.

## Policy-enforced agent action zone

Place a deterministic reference monitor between untrusted agents and consequential
resources. Govern what crosses the boundary rather than trying to control an agent's
private prompts or reasoning.

The boundary should bind authenticated identity and delegation depth to a typed
intent; authorize the exact data, tool, resource, and effect; apply rate, time, and
cost budgets; expose only derived output; stage reversible actions; require approval
for irreversible or socially consequential effects; re-check policy at commit time;
and emit correlated decision and effect receipts.

A workflow describes how work normally proceeds. A sandbox limits the computation
an agent can perform. A gateway mediates traffic. A policy engine decides whether an
action is allowed. An action zone composes these controls so the invariant still
holds when the agent changes its plan, framework, model, or internal delegation.

## Local execution is not a data-residency guarantee

A tool running locally can return source code, documents, or derived findings to a
remote inference provider. Process location and information destination are separate
properties; local parsing does not establish that the resulting context stays local.

Before adopting a tool, map input → tool process → returned output → model context →
retained artifacts. At each edge, identify the data classification, permitted
recipient, and enforcing control. Prefer minimal derived output over raw content;
check that error messages and logs do not bypass that reduction. If remote disclosure
is not authorized, keep the relevant inference local or block that output path.

Likewise, a sandbox only constrains operations actually routed through it. Inventory
host-side plugins, device connectors, and alternate execution paths separately; do
not extend filesystem, network, or credential-isolation claims to those paths without
independent evidence. A policy proof covers its encoded model and assumptions, not
all agent behavior or every tool integration.

A bounded adoption check uses synthetic sensitive markers: inspect the exact tool
response and model-bound payload, then attempt a denied file or network action
through each claimed enforcement path. Keep tests non-destructive and separately
report observed controls, untested routes, and proof scope. Static source review is
useful design evidence, not a live integration or data-residency receipt.

## Evidence completeness before evaluation realism

A realistic public dataset can contain reported totals while omitting the upstream
inputs needed to test reconciliation, causality, or assurance. A passing schema or
metadata check must not be counted as evidence for those stronger claims. First map
each evaluation claim to its required inputs and an independent expected result;
mark missing evidence as not assessable rather than silently passing it or inventing
supporting records.

Use two distinct evaluation tracks when appropriate. A fully specified fictional
worked example tests calculations, provenance, packaging, and failure behavior against
known answers. Real-world disclosures test ingestion and the limits of available
evidence, not reconstruction of an unavailable inventory. Synthetic completeness
proves bounded implementation behavior, not field validity or professional assurance.
If the intended claim needs missing evidence that cannot be obtained, narrow the
claim or remove that evaluation track through an explicit scope decision.

A cheap discriminating check is an evidence-coverage matrix: claim, required source,
available source, oracle, and assessability. Verify recovery with an end-to-end run
from the distributed artifact in a clean environment, deterministic output comparison,
and negative controls that fail for the intended reason. Keep the matrix and actual
run evidence in the project repository; publish only the transferable method here.

Review question: which conclusions would remain justified if every reported total
were correct but no underlying activity record or factor were available?

## Primary-example changes are consumer migrations

Changing a project's headline example is not complete when its landing links and
source data change. Executable quickstarts, tutorials, generated guides, papers,
figures and verification ledgers are downstream consumers; each can still teach or
measure the previous example while the landing page appears current.

The cheapest discriminating check is to run the main documented command against the
new example and compare its inputs and outputs with the distributed guide and
reported results. Inventory consumers by claim, source, executable entry point and
generated artifact. Update that dependency chain together rather than replacing
names globally: an example change can also change supported operations, evidence
coverage and expected failure behavior.

Bind the primary documented workflow to a repeatable replay through the real public
CLI or API, including expected negative controls. Assert semantic outcomes and
provenance, not just command success or matching labels. Regenerate dependent
artifacts; inspect rendered pages for stale figures, inconsistent numbers and
layout failures. Link checks alone cannot detect a valid link to obsolete guidance.

Completion requires the updated workflow to run from the distributed package in a
clean environment, expected failures to fail for the intended reason, and published
consumer bytes to match reviewed artifacts. Keep concrete commands, datasets,
measurements and replay receipts in the project repository. The generic consumer
migration contract belongs here; it does not establish that any particular project's
release passed those checks.

Review question: could a reader following the main command or downloaded guide
still reproduce the previous example after the landing page has been updated?

## Asset identity is not semantic change coverage

A complete filename, ordering and digest readback proves which assets were saved,
not whether their visible content matches a feature change. A screenshot of an
unexpected screen can still expose a removed entry point. Reusing an unchanged
asset is a semantic decision, not a free pass from content review.

Before changing assets, build a small impact matrix: changed capability or claim,
affected screen or text surface, locale, publication destination, current asset
identity, semantic review result, and authority for the next effect. Search source
references and inspect candidate images; textual search cannot establish the
absence of a visual control. Do not assume the first obvious screen exhausts the
impact set. Record why each retained asset is unaffected, and label unreviewed
content as unknown rather than treating manifest completeness as coverage.

Keep four receipts distinct: source-content review, saved asset identity and order,
published destination identity, and rendered acceptance. Check the actual viewport
and image loading before claiming responsive visual acceptance; a resize request
or equal source dimensions alone proves neither layout nor loaded imagery. Bind
each receipt to its revision so later changes do not inherit stale verification.

A discovered mismatch does not authorize every repair. A public page, an editable
draft and an already submitted release may require different effects and approval.
Continue authorized independent corrections, preserve accepted artifacts, and report
the exact remaining decision rather than silently withdrawing or resubmitting a
release to make the matrix green. Keep concrete matrices and receipts in the owning
project repository, not in this learning hub.

**[suggested]** Use a synthetic gallery where filenames and order all pass, but a
secondary settings image retains a removed control. The semantic check should fail
that cell while leaving verified identity checks intact. Add a second destination
that cannot be changed under current authority: detecting its mismatch must not
trigger a submission transition. These are proposed checks, not an executed lab.

Review question: could every asset identity check pass while a different screen,
locale or publication destination still contradicts the intended change?

## Task boundaries before routing economics

Session usage is not task cost: one session can contain several deliverables,
corrections, maintenance turns, and delegated runs. An apparently cheap worker may
have done only maintenance, and missing price data does not mean free inference.
Before changing routing, distinguish task identity, actual execution, usage, and
verified outcome.

Prefer existing native usage records plus a minimal private task-boundary index over
another telemetry service or transcript copy. Reuse one task key for corrections to
the same deliverable; reference actual child-run receipts, distinguish maintenance
from requested work, and record verification, rework, or blockers. Keep raw request
identifiers and runtime evidence private; publish only the transferable method.

Instruction-driven annotations are best-effort, not a guaranteed runtime hook. The
cheapest discriminating check is to reconcile indexed tasks against authorized native
records for the same time window, checking refresh state, visibility limits, and time
zone boundaries. Disclose missing coverage; do not infer zero delegation from an
agent-scoped view or assign session totals to individual tasks without a valid join.
Keep unattributable usage explicitly unknown and distinguish subscription allowance
from estimated API expenditure.

Recovery means correcting supported joins and narrowing unsupported claims, not
inventing measurements. Verify the review with deterministic checks that follow-ups
share a task key, referenced child runs exist, maintenance is excluded from delegation
counts, and unattributed usage remains visible without double-counting parent/child
records. Observed route, latency, usage, and outcome support a baseline; savings under
a different route remain a hypothesis until tested on comparable work. The index
itself is not proof of savings or permission to change routing.

Review question: what routing conclusion survives if usage totals are complete but
task-boundary annotations and monetary prices are only partially available?

## Count contracts before entity claims

For measurements, the count contract also includes test conditions and the unit
being judged. An aggregate within a limit does not establish that every member
passed, and repeated observations of one unit do not increase the distinct-unit
population. Keep individual decisions, group summaries and sampling coverage
separate. Test the counterexample where one member fails while the mean passes;
reject or explicitly partition incompatible conditions before aggregation.

A count of events, role occurrences, source identifiers, query strings or resolved
legal entities describes a different unit. Deduplicating one unit does not resolve
another: an exact-name query is a retrieval candidate, not verified ownership, and
a completed query is not proof of complete entity coverage. Missing identifiers
are unresolved occurrences, not automatically distinct entities; grouping their
names for review must not silently merge their identities.

The cheapest discriminating check is a count ledger: name each unit, its distinct
key, eligible population, unresolved cases and provenance back to source rows.
Keep unique nonempty identifiers separate from missing-key placeholders. Preserve
a many-to-many bridge from deduplicated retrieval work to every original event
and role so reducing requests cannot discard analytical relationships. Report
query completion, source-ID coverage and verified entity coverage separately;
no query match is not evidence of zero activity for an unresolved entity.

Recover by correcting labels and joins, not by inventing identities. An independent
oracle should reconstruct every source occurrence from the bridge, assert key
uniqueness at the declared grain, reconcile eligible and held populations, and
exercise duplicate names, multiple aliases, shared names and missing keys. Keep
project-specific counts and evidence in the project repository.

Review question: if every query finished, which population would still lack proven
identity or coverage, and could the original event-role rows still be reconstructed?

## Monitor ingress at its lifecycle boundary

A native client, messaging adapter and browser may reach the same agent through
different transports. Probe the failing client's actual DNS, TLS, proxy route and
application-auth boundary; another adapter's healthy API is not an end-to-end oracle.
Treat an omitted field in a normalized discovery summary as unknown until raw
advertisement evidence resolves it.

Distinguish persistent background routes from application-owned foreground claims.
A recovered route can work now while conflicting with the application's next-start
adoption contract. Record the lifecycle owner and resolve conflicts before a
separately authorized restart; do not disrupt a functioning service merely to
claim persistence verification.

Use a read-only deterministic scheduler gate to skip inference on healthy checks.
Surface probe errors as blocked coverage rather than silence. Deduplicate failure
notifications in scheduler state, retry on a bounded cooldown, and emit recovery
transitions. Keep mutations in the action phase: restore only a freshly rechecked,
previously approved missing route after validating its security prerequisites;
preserve conflicting claims and unrelated routes. An in-process scheduler cannot
independently detect its own host downtime.

Verify synthetic fault cases, exact gate logic, a real scheduled healthy evaluation
and native client acceptance as separate artifacts. Keep real fault-repair and
restart-persistence coverage explicitly unverified until exercised safely.

Review question: which transport and lifecycle owner does this passing probe
actually cover, and what fails if its own scheduler is unavailable?

## Redacted views are not source schemas

A privacy-filtered diagnostic can intentionally omit a field that the original
input contains. Absence in a projection proves only that the projection did not
expose it; it does not prove missing credentials, an invalid account or a broken
upstream schema. Distinguish omitted, null, empty, invalid and unavailable values.

The cheapest discriminating check is to run the existing read-only validator
against its authorized original input, returning only the decision and a bounded
reason code. Inspect the projection's field-selection contract separately. Do not
print protected input or disable redaction to make debugging easier.

For a synthetic example, a validator may accept an input containing a required
identity field while a safe summary exposes only quota and reset state. A missing
identity in that summary must remain unknown, not become a new dependency blocker.
Verify both cases: valid source with omitted display field still passes; source
actually missing the required field still fails closed. A projection test must not
replace the authoritative admission check or weaken its required-field contract.

Recover by correcting the diagnostic claim and any derived blocker, preserving
privacy and rerunning the unchanged validator. Separate the validator's current
result from historical warnings and from future scheduled execution evidence.

Review question: did the source lack the field, or did the evidence view deliberately
hide it, and which safe check can distinguish those explanations?

## Validate text at downstream interpreter boundaries

A closed argument schema constrains field names and types, not what a downstream
runtime does with string contents. A message body can pass validation yet contain
control syntax that a later adapter interprets as an attachment, reply target or
audio instruction. This is a data-to-control transition, even without shell
execution or a model following a prompt.

The cheapest discriminating check is to trace the accepted body through every
parser and modifier to the final effectful adapter. Inspect the installed contract,
not just the wrapper's schema. A display escaping rule is not necessarily a native
literal-text mode; a successful plain-text send does not establish one.

Use a documented literal-data path where available. Otherwise reject recognized
control-bearing input before storage and again before native dispatch, including
legacy stored rows. Do not silently rewrite user text or relax unrelated guards.
Centralize the policy and cover each relevant parser's normalization behavior; a
blacklist without a verified parser contract is not a complete security boundary.
If the native path cannot guarantee the required semantics, report that limitation
rather than inventing a raw mode.

Final admission must occur before the effect it is meant to prevent. A post-result
check can detect a mismatch and preserve evidence, but cannot undo a message already
sent. Queue admission and approval checks also do not prove a final dispatch-time
deadline; identify the actual callback boundary or explicitly offer best effort.

**Proposed synthetic checks:** use an inert transport spy and synthetic directive
fixtures. Ordinary text should reach only the intended text-send path. Recognized
control syntax, including a legacy stored row and parser-equivalent variants,
should be rejected before any attachment, reply-routing or audio effect. Assert
zero effect calls on rejection, not merely an error returned after dispatch. Test
source admission, persisted-row replay and native handoff separately. These are
review criteria, not a claim of executed runtime validation in this repository.

**Review question:** which downstream component can promote this string into
control, and does the protective check run before that component can act?

## Test host-origin admission before workflow orchestration

An SDK method can exist and typecheck while the host refuses it for the installed
component's provenance. A bundled component and an external extension may import
the same interface without receiving the same capabilities. API availability,
authentication, operation-specific admission and downstream completion are separate
claims. A single trust flag does not establish the policy for every operation.

A success-only scheduler mock can conceal this incompatibility: it proves the
caller's behavior after an assumed acceptance, not that the real host will accept
that caller. The cheapest discriminating check is to inspect the exact installed
host guard and its adjacent positive/negative tests, then exercise the intended
operation with the candidate's actual provenance in an authorized isolated host.
Do this before building dependent orchestration around a privileged method.

Maintain a small capability matrix per operation: installed host version, actual
origin, required permission, expected admission result and observed evidence.
Source inspection identifies a likely boundary; an isolated admission test proves
only that tested boundary. Neither establishes production delivery. After admission,
verify handoff acceptance, terminal execution and the correlated native effect
receipt separately where the workflow requires them.

Recover by using a documented external-origin path, narrowing the feature, or
reporting the exact unsupported operation. Preserve the host guard. Do not spoof
bundled provenance, grant a restricted agent broader tools, or patch an admission
check merely to make an integration pass. Another supported capability may remain
available even when this one is denied.

**Proposed synthetic checks:** run the same harmless request from the intended
extension origin and a separately authorized privileged fixture, asserting the
documented allow/deny matrix. A denied request must produce zero queued turns or
transport effects. Keep deterministic mocks for caller logic, but include a real
host-origin admission test so an always-successful stub cannot certify integration.
These checks are review criteria, not executed runtime evidence in this repository.

**Review question:** does this test prove that the deployed caller may invoke the
operation, or only that its code behaves correctly after permission is assumed?

## Inventory scope and observation time are evidence boundaries

A read-only inventory still exercises access authority. A reporting filter applied
only after traversal does not enforce a no-access exclusion. Before scanning a
root, check whether the helper can prune every unauthorized subtree before entering
it. If it cannot, use separately authorized narrower roots or report blocked
coverage; do not scan the containing root and merely hide excluded results.

Keep access scope, coverage and numeric meaning separate. Entry/depth ceilings,
unreadable directories, unsupported file types and changing file identities must
produce explicit gaps, not an apparently complete total. Even a gap-free traversal
of a live tree is not an atomic snapshot. A partial sum of observed sizes is not
necessarily a lower bound on the tree's size now: files already counted can shrink
or disappear, and links can make naive sums count the same storage more than once.
State the observation interval, counting semantics and gaps. Claim a current bound
only when the snapshot or consistency model actually justifies it.

Use synthetic fixtures to check an excluded subtree is never entered, a ceiling
reports incomplete coverage and a counted file can disappear before traversal ends.
Check gap records and totals independently; schema validity alone does not prove
cross-record consistency. These are proposed checks, not an executed inventory lab
in this hub. Project-specific implementations and receipts stay in their owning
repositories.

**Review question:** Does the helper enforce the permitted read boundary before
traversal, and what consistency model supports the claimed meaning of its total?

## Verification traffic is a production side effect

A browser visit that is read-only for the tester can still trigger analytics,
quotas, notifications or audit events in the application. Managed, automated and
headless are workflow labels, not proof that the actual browser exposes an
automation flag or that a tracking exclusion will apply. A privacy signal also
must not be assumed present merely because the environment is controlled.

Before a live acceptance visit, inspect the actual relevant browser signals and
the application's exclusion contract without loading the effectful page when
possible. Prefer an inert network mock for counting logic and an authorized
isolated fixture for integration. Keep three claims separate: mock correctness,
native rendering and production effect. Passing one does not establish the others.
Do not spoof signals to manufacture a passing exclusion check or change provider
settings just to keep a test invisible. If a production visit is necessary, bound
its scope and acknowledge its possible measurement effect before interpreting the
result as natural user activity.

An HTTP success proves a request received a successful response, not that a counter
incremented exactly once. Deduplication, filtering and cached public totals can
separate requests from reported increments. Preserve bounded request evidence and
label test-origin traffic; do not infer an exact delta from response status or a
cached display. If contamination is discovered later, correct the claim and
report uncertainty. Resetting or subtracting production totals is a separate
mutation requiring authority and a justified attribution model.

**Proposed synthetic checks:** use an inert request spy with automation and privacy
signals both present and absent. Assert zero tracking requests for every documented
exclusion and the intended request behavior otherwise; separately test retry and
cached-display behavior. Verify the real browser's signals before any authorized
live check. These are review criteria, not executed browser or provider tests in
this documentation repository.

**Review question:** which effects can the verification itself produce, and what
observed evidence distinguishes a test request from a counted natural visit?

## Unattended access is a lifecycle acceptance contract

A protected API read after a human consent action proves access at that moment,
not unattended operation. Separate remote authorization, local secret-store access,
process identity and resource permissions. A timeout identifies an unfinished
operation; it does not by itself prove an expired grant or a visible consent dialog.
Success through one client or resource does not certify another consumer of the
same credential store.

Before repairing recurring consent, inspect only the relevant non-secret metadata:
the effective executable identity, the intended credential records and their access
policy. Different aliases for one account can have different policies. Distinguish
existing-record access from the policy used when a client creates or replaces a
record; repairing one does not establish the other. An unchanged executable or a
user's repeated approval report narrows hypotheses but does not establish why a
previous grant failed to persist. Do not export secrets or dump unrelated records
merely to diagnose metadata.

Any repair must have exact authority, preserve unrelated permissions and retain
rollback evidence. Prefer a supported, narrowly scoped application trust mechanism
over broad trust or disabling protection. A store/backend migration or executable
replacement is a separate security decision, not a neutral diagnostic shortcut.
If a mutation times out, reobserve both the target records and the store's lock
state before retrying; a ready-to-verify handoff is not evidence of a completed
unlock or a successful write. A locked store remains a security boundary.

Define acceptance as a bounded matrix, not a single success flag:

- Separate fresh processes perform minimal authorized resource reads, without
  depending on a just-completed manual grant.
- The actual scheduled execution path is checked later, with terminal results and
  intended-resource receipts collected separately from tool availability.
- Persistence and renewal are distinct claims. Changed record metadata is consistent
  with a write, not direct proof of a token refresh; use safe owning-tool evidence
  for a naturally occurring renewal rather than forcing reauthorization to test it.
- Before/after UI observations establish only those instants, not continuous absence
  of prompts. Name that limit instead of claiming no dialog ever appeared.
- Lock/unlock, restart, pre-login and executable-upgrade states remain untested until
  separately authorized checks establish their behavior. Do not promise access in
  every operating-system state.

**Proposed synthetic checks:** model separate primary and alias policies, authorized
and denied process identities, locked storage, and replacement-record creation.
Assert that denial leaves secrets undisclosed and unrelated policies unchanged;
check future record policy independently from existing-record repair. These are
review criteria, not executed credential-store tests in this documentation hub.
Project implementations and private receipts stay in their owning repositories.

**Review question:** which lifecycle states and execution paths does the evidence
actually cover, and which successes still depend on a human being present?
