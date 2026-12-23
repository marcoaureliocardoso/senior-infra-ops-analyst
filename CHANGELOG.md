# Changelog

Unpublished package states were declared in package metadata but have no Git
tag. Tagged versions correspond to repository tags.

## Unreleased package states

### 0.15.0 (unreleased) - declared 2026-09-01

- Added operator-approved CI-only policy-condition capture in report schema5:
  four strict booleans plus all unsatisfied closed reason codes at the initial
  attribution gate. Unknown/unobserved state remains null, not invented false.
  The snapshot survives report serialization, cleanup and stdout without labels,
  PIDs, timestamps, audit content or hashes. Admission criteria, matching/window
  semantics and Nori versions are unchanged; hosted attribution remains pending.

- Fixed the CI audit command's unsupported journalctl --kernel option by using
  the documented --dmesg kernel filter. Added a closed audit-worker failure
  envelope and schema4 diagnostics preserving internal phase, finite error,
  worker return code and journal-command return code through cleanup/stdout.
  Raw command/audit streams and exception text remain excluded; unknown frames
  still block. Synthetic controls reproduce the CLI defect and protocol loss;
  actual hosted resolution remains unproven. Nori versions are unchanged.

- Corrected CI namespace evidence collection: retain the directly launched
  verified executable's PID even when it exits before process sampling. Reject
  missing/invalid process identities and malformed audit responses with existing
  finite codes; preserve the first diagnostic failure through cleanup and stdout.
  PID/window/binary correlation and policy refusal remain mandatory. This does
  not establish the previous hosted failure's exact cause or hosted acceptance.
  Report schema3 and Nori component versions are unchanged.

- Corrected four additional PR 58 findings locally: evaluate execution
  prerequisite predicates before later browser effects; classify package
  service paths without filename decoding loss; invalidate workflow evidence
  on lifecycle/terminal faults and reject wrongly owned native tool blocks.
  Browser component advances to 1.0.5. Per-hop redirect transport has a separate
  approved design and a test-only F0 candidate. Its structural result is always
  SYNTHETIC_ONLY/NOT_RUN and explicitly marks deprecated public session routing;
  production redirect admission is not implemented or qualified by these controls.
  Hosted package validation and native acceptance remain open.

- Modeled official APT action annotations in the CI-only simulation parser:
  ordered relational blocks on Inst and one optional trailing ShortBreaks list
  on Inst/Conf/Remv. Exact syntax and bounded package identities are validated;
  annotations never become actions or authority. Unknown suffixes and all
  proposal/policy/postcondition failures still block. Nori versions are unchanged.

- Added operator-approved, content-free APT rejection diagnostics to the CI-only
  bootstrap. Internal report schema3 projects a finite first-rejected-line kind,
  one-based line number and bounded character length, preserving the original
  error through cleanup. No received text or hashes are retained; package
  acceptance, commands, privileges and component versions are unchanged.

- Corrected four findings from the fresh PR 58 review: preserve the four finite
  APT simulation parser codes through CI cleanup and stdout diagnostics; match
  Playwright literal control names exactly; reject legacy tool streams with
  incorrect owners, conflicting message roles or duplicate JSON fields. Browser
  component advances to 1.0.4; command component remains 1.2.1. These synthetic
  regressions do not establish the hosted APT root cause or native acceptance.

- Corrected eight P2 findings from the resumed PR 58 review: native browser-role
  binding and live legacy close/validate ownership; Puppeteer ARIA selectors and
  documented Locator/ElementHandle usage; unavailable ToolSearch zero-call
  discovery; sticky legacy/SDK stream lifecycle rejection; and safe skipping of
  general candidates whose frozen archives introduce services. Browser and
  command components advance to 1.0.3 and 1.2.1. Added schema2 CI diagnostics with
  finite phase/stage/error/cleanup codes and original-failure preservation; no
  exception text, command streams or host identifiers enter the stdout projection.
  Local tests and exact-head hosted qualification remain distinct; no native,
  provider or real-browser acceptance, release or merge is implied.

- Implemented a shared guarded CI bootstrap in all three full-validation jobs:
  conditional image upgrades, verified private Bubblewrap 0.12.0, evidence-gated
  executable-specific policy, stronger namespace/capability proofs and owned
  always-run cleanup. Validation tokens are read-only and checkout credentials
  are not persisted. Local synthetic/namespace controls are distinct from pending
  hosted provisioning and exact-candidate gate evidence. The independent review
  and author's single TDD remediation pass are recorded
  in validation notes and indexed ADR-011. Native/provider/browser acceptance,
  root version, release and merge authority are unchanged.
  Corrected report binding to runner-scoped step environments in all three jobs;
  actual-script controls no longer pre-inject the missing variable and reject
  absent, duplicate or divergent stage bindings before dispatch.

- Corrected three reproduced PR 58 runtime review findings. Independent browser
  validation rejects configuration inputs and restricts interactive preparation
  to explicit authentication origins. A negative desired-state predicate after
  possible effects remains OUTCOME_UNKNOWN, not proof of non-application. Legacy
  context measurement rejects reset/error/failed-hook records even after terminal
  success. Browser component metadata advances to 1.0.2; root 0.15.0 remains
  unreleased. Focused and final-gate evidence are recorded separately in validation
  notes; these repairs do not certify native acceptance or unblock hosted isolation.

- Repaired PR 58 check inputs without changing native acceptance: aligned all
  three full-package validation job budgets to 40 minutes, removed unused test
  metadata, preserved child-shell timeout-forgery evaluation, and corrected
  Markdown/spelling inputs without disabling lint rules. External-link selection
  now excludes loopback fixtures and JSON suffixes, handles an empty corpus,
  preserves internal apostrophes, and safely escapes JSON reports. Nine offline
  link regressions are included in the package gate. Full-gate and remote check
  results are recorded separately in the validation notes; no native execution,
  release, or merge is implied.
  A subsequent CI run exposed the previously implicit Bubblewrap prerequisite:
  full-gate jobs now provision it explicitly and audit isolation before the
  expensive suites, without skipping tests or disabling host security controls.

- Added a test-only stage-owned public SDK measurement profile with four fixed
  main stages, eight structured context reads and closed MAIN_STAGE_CONTEXT_V2
  evidence. The loopback emulator counts actual HTTP attempts, verifies fresh
  resumed assistant-history markers and closes on late faults or cleanup failure.
  Canonical local project projection preserves installed agent semantics; only
  the Agent measurement hook can be qualified. Zero-native unit controls are
  wired into package validation. Native qualification, twelve-role/full browser
  acceptance and remote CI/Security remain separate pending gates; no consumed
  execution grant is renewed. Version and production policy are unchanged.
  Independent review reproduced an actual-SDK shutdown-observation gap. The
  author TDD correction blocks native qualification before connection/reservation
  until a sufficient public shutdown protocol is established, and stops query
  submission after an observed early fault. No private-API workaround or new
  native attempt is authorized; current native readiness is CAPABILITY_UNAVAILABLE.

- Added local test-only nonce/history diagnostics after approval of the written
  specification and direct/inline implementation plan. Private call scopes
  freeze seven closed scalars before revocation; optional collection preserves
  legacy failures and cleanup under the unchanged byte budgets. The synthetic
  20-scenario discrimination matrix and final regressions passed. Independent
  review approved `94e68ab` without findings, and its immutable package gate passed
  in 1,457.406s with canonical/archive identity and cleanup proved. Explicit platform
  skips remain documented. Acceptance, input
  authority, relocation eligibility and existing limits are unchanged.
  The plan ends with a causal decision and a stop rule against automatic
  compatibility repairs or repeated native attempts.

- Implemented test-only one-shot exact SDK-history relocation for ordinary
  audited offline resumed acceptance. Sealed nonce/clear provenance and full
  same-frame context/input/lifetime validation precede atomic placement commit;
  old positions stay retired and later movement or profile changes fail closed.
  Debug/observation/live routes, production policy, input sequence, retention and
  time limits are unchanged. The final task's 256-test synthetic group passed;
  independent review requested no fix and the immutable package gate passed
  at `4d3d057`. Explicit platform/adapter exclusions and an unexplained earlier
  isolated test failure are retained in validation notes. Native profile
  equality and compatibility are unproved; no native execution grant is renewed.
  A subsequently authorized native offline attempt at `535e55a` was inconclusive
  without recorded nonce-clear completion; it proved cleanup and stopped without retry.

- Added optional test-only resumed-history failure subreasons, frozen before
  revocation and projected only as closed phase/check/case/history-kind labels.
  They distinguish layout-check failures without retaining terminal content or
  changing input authority, revocation, acceptance predicates or report limits.
  Invalid or oversized annotations are omitted before base failure/cleanup facts.
  One independent-review diagnostic gap was author-fixed with TDD; the corrected
  immutable package gate passed at `6cbbd41`. The author fix was not re-reviewed.
  Native compatibility and provider/browser acceptance remain unproved.

- Implemented the approved test-only bounded post-Enter transition and write
  fence for audited offline resumed acceptance. It preserves HISTORY_COMMIT_V1 and
  independent nonce/clear/exit proof while classifying only exact privately
  correlated transients during a no-input phase. The Task 2 gate passed 315
  synthetic tests. After explicit design/plan review, corrected the preexisting
  ordinary outer-publication cancellation/expiry gap: one supervisor covers
  parsing, owned reap/disposal and bounded result selection, with a final checked
  return, original overall deadline and cleanup-failure precedence. Audit/debug/
  read-only routes and acceptance predicates are unchanged. The corrected
  committed-source focused gate passed 109 tests. Independent review identified
  one numeric-token guard defect; author TDD fixed signed/oversized conflict
  extraction while preserving legacy parsing; 184 corrected-source regressions
  passed, followed by the immutable full package gate at `950bd19` with 554
  canonical files verified before/after. Native/provider/browser and remote
  acceptance remain pending; the fix was not independently re-reviewed and
  skipped platform/browser coverage is documented.
  Observational results are not promoted.

- Added development-only `--observe-post-enter` to the isolated offline harness:
  one synthetic text-turn, an owned submission handoff to private read-only
  guards, zero further input and a separate bounded structural report published
  after parent disposal. It cannot emit acceptance receipts or promote menu-cell
  history. Independent review found four failure-path gaps; one author TDD pass
  fixed cancellation/disposal, numeric-conflict persistence, cleanup dominance
  and fatal-history cause preservation. The immutable synthetic package gate
  passed at `59c3869`. One authorized native observation on `3c159a1` subsequently
  reached CURRENT_PROFILE_OBSERVED with proved cleanup and `acceptance: false`;
  full native acceptance remains unproven. Default/installed behavior, durable-content
  retention, providers and versions are unchanged. No native grant renews.

- Added optional test-only structural facts for the exact resumed
  HISTORY_ELIGIBILITY rejection: row shape, relation to a pre-Enter menu cell
  and pinned/retired history position, sample presence, candidate count and
  display phase. Facts freeze before revocation and are exported through the
  existing failure journal; shape/position never grants input authority.
  Base failure and cleanup records take priority within unchanged report limits.
  No raw content, new native execution, policy relaxation or version change.

- Added test-only HISTORY_COMMIT_V1 for audited offline resumed context displays.
  Equal numeric values require the exact owned command's newly observed history
  commit and a private single-use display witness; nonce/clear/exit ownership
  remains independent. Shared canonical numeric observations preserve legacy
  parser behavior. Missing/conflicting/lost display evidence fails closed, and
  aggregation requires one ordered content-free display checkpoint. This
  narrowly supersedes earlier resumed equal-grid/signature restrictions, not
  initial/default/live/provider behavior. It certifies CORRELATED_DISPLAY, not
  internal recomputation: identical native cached output is indistinguishable.
  Budgets, privacy, dependencies and versions are unchanged. Native support and
  native/provider/browser acceptance remain unproven; no execution grant renews.

- Refined test-only post-Enter context rejection diagnostics to identify the
  first failing frame, numeric-signature or numeric-availability condition.
  The existing four-field record, predicate order, revocation and report limits
  remain unchanged; no extra observation or content retention was added.
  Installed behavior, versions and native/provider acceptance are unchanged.

- Fixed a test-only ownership-observation race: Linux ESRCH from an already-open
  proc identity descriptor after process exit now means absence, not an opaque
  ownership failure. Permission/I/O errors, malformed metadata and changed or
  unproven identity still block. Real-process regressions preserve actual zero
  and nonzero supervisor results without retries or altered execution limits.

- Added optional, closed failure diagnostics to the standard offline terminal
  harness: observed phase, exit/signal, exception category and numeric errno.
  Nonzero children cannot supply a successful result through diagnostic JSON;
  no stderr, exception messages, paths or content are retained by this observer.
  Metadata is omitted before exceeding the existing 16 KiB report limit.
  Audit/debug routes, installed behavior, versions and execution limits are
  unchanged. Native acceptance still requires a new exact-commit authorization.

- Added test-only, audited offline case/SDK witnesses and a fresh resumed-history
  view for fixed synthetic history. Actual child results and bound stdout
  descriptors, not serialized verdicts or prompt shapes, control continuation.
  History, command/menu, nonce and exit checks share the same consumed frame;
  revocation is irreversible and old numeric grids cannot become fresh evidence.
  The offline skill prompt is shorter; live/provider prompts are unchanged.
  Closed structural verdicts preserve raw readiness and existing report limits.
  Frozen post-submit failures preserve the actual rejecting row after view
  revocation, with or without a new context receipt.
  Controlled Python CLI/PTY/namespace tests cover both cases and fail-closed
  lifecycle paths. Installed behavior, versions, dependencies, retention and
  execution budgets are unchanged. Native/provider/browser acceptance is pending.

- Added test-only correlation of one bounded selected `/context` completion
  under the original audited offline owned command. Full acknowledged echo,
  original evidence identities and every pre-Enter frame remain required;
  loss revokes irreversibly and actual Enter retires the binding. One ordered
  assessment still checks every other row. Numeric-looking menu removal cannot
  turn an old grid into fresh context; history/nonce/exit and default/live
  assessments stay strict. Synthetic peers verify one Enter without retry,
  including completion-only inconclusive behavior. Installed packages, versions,
  retention and execution limits are unchanged; native acceptance remains pending.

- Added separate, explicit offline-development `--debug-context-edit` capture:
  one sealed first rejected row, conservatively sanitized and bounded to 120
  cells / 4096 exported JSON bytes, travels through bounded memory-only IPC.
  Only the parent can publish it after owned process/root disposal. Default and
  existing raw-debug behavior, input authority and installed packages are unchanged.
  Synthetic verification does not establish native/provider/browser acceptance;
  an authorized exported chat copy may persist and sanitization is not secrecy.

- Added test-only normalized eligibility subreason observations alongside the
  unchanged four-field context-command failure object. Closed reason/row enums
  are frozen from the original single assessment and projected with the same
  exception/transition binding. Operational rejection, input ownership, cleanup,
  content policy and report limits remain unchanged; this does not accept
  autocomplete rows or establish native/provider/browser acceptance.

- Added test-only, content-free context-command failure observations: the
  original phase, first rejecting check and separately acknowledged command/Enter
  bytes are frozen before revocation and bound to the exception and transition.
  Journal or collector loss cannot change input authority, operational results
  or cleanup; an unavailable collector is not retried. The existing 3 KiB
  phase limit now measures the actual exported JSON formatting. Raw debugging,
  deadlines, acceptance events and installed package behavior remain unchanged;
  synthetic verification does not establish native/provider acceptance.

- Added an offline-only owned context-command handshake: exact pre-Enter echo,
  one submission and a numeric grid newer than the latest guarded pre-Enter
  observation may bind one private
  history receipt. The same narrow assessment applies through nonce, clear,
  proof and partial exit writes; every consumed-phase frame rechecks history,
  other rows and the actually written exit prefix. Observed loss cannot restore.
  Default/live callers still reject unowned history. Frozen debug projection
  selects the actual rejecting row or omits content. No native/provider
  acceptance, new execution grant or installed-package change is implied.

- Added opt-in offline-development context debugging: one bounded temporary
  frame and a minimal sanitized, explicitly untrusted excerpt after verified
  case/root disposal. The excerpt may persist in the operator's chat, unlike
  the local raw capture. Default reports and installed packages retain no new
  content. Input/consent/acceptance gates, deadlines and no-retry rules remain
  unchanged; this is not native/provider acceptance.

- Refined test-only unsupported-input-row diagnostics with an atomic closed
  position/category pair captured by the actual rejecting parser evaluation.
  Control-command shape is descriptive, never history ownership or permission.
  Existing candidate/anchor/evaluation APIs, rejection order, proof events and
  retention/deadline limits remain unchanged. No native acceptance or retry is
  implied by the new metadata.

- Added closed, content-free `inputEligibility` subcodes to offline
  `INPUT_PROBE_INELIGIBLE` diagnostics. The shared pure evaluation preserves
  rejection order and existing anchors; changed anchors are distinguished from
  locally eligible input. Metadata is bound to the failure event and original
  retention limits. This test-only change does not relax input ownership,
  authorize a retry, or establish native/provider acceptance.

- Added an isolated offline-only pinned-input ownership challenge for context
  probes. One unsubmitted 16-character marker must echo in exact current cells
  and be cleared before an instance/transition/deadline-bound one-shot proof
  permits the fixed `/exit`. Existing passive/live callers cannot activate it
  from CLI/environment data; unknown input, drafts, menus and auth block.
  Partial writes, expiry and cleanup remain fail-closed. Diagnostics exclude
  marker/cell content. Synthetic proofs do not complete native/provider acceptance.

- Added opt-in test-only structural context diagnostics to the offline probe.
  Closed reason codes, cursor/buffer coordinates, candidate counts and freshness
  flags remain separate from PTY acceptance events; cell text, hashes, prompts
  and secrets are excluded. Bounded sampling distinguishes operational timeout,
  close-IPC failure and observed leader reap without promoting cleanup or native
  acceptance. Readiness, authorization, deadlines and provider budgets are unchanged.

- Updated the browser component to Nori `1.0.1` / skill metadata `0.1.1`.
  Protected runner workflows now retain the original stored approval deadline
  and share one branded lifetime/fresh clock with both built-in adapters.
  Checks fence concrete dispatch after asynchronous waits; late results and
  failed completion/cleanup cannot become validated success. Owned one-shot
  consumption physically removes the original grant after expiry without
  deleting a later approval. In-flight calls cannot be unsent, and expired
  authority cannot validate or retry. Scoped review additionally identified
  stale validation writes against a replacement approval; activation, call
  staging, outcome/completion and native callbacks now preserve original-grant
  ownership under the lock. Legacy read-only scope, native consent,
  origin/effect/credential gates and live acceptance budgets remain unchanged.
  Synthetic regression proofs do not complete native/provider acceptance.

- Corrected test-only freshness so split status/cursor redraws and partial
  context labels cannot refresh an unchanged historical input candidate.
  Supported input and controlled echo transitions remain covered. Added scoped
  SIGTERM/SIGHUP handling, safe ownership publication and identity-bound cleanup
  of selected helper/native families, including descendants in other sessions.
  Synthetic signal tests cover startup, IPC, PTY, pre-claim source reads,
  preflight and offline-launcher disposal; they do not run Claude or a provider.
  Linux pidfd/subreaper capabilities are checked, not assumed; unproven ownership
  blocks. Legacy defaults, native consent, live budgets and staging remain
  unchanged. This closes two harness review findings, not the inconclusive
  native resume gate; production lifetime enforcement is a separate correction.
- Added an explicitly selected, test-only passive headless terminal-state
  adapter for P0-04B numeric context probes, with cell-based current-input
  checks, bounded private IPC, deadlines and owned process cleanup. Other
  shared-driver dialogues retain their legacy default. Test provisioning uses
  an external locked dependency with lifecycle scripts disabled; CI provisions
  it explicitly, and probes never install or discover operator modules.
  Native consent, credentials, provider policy, live budgets and Nori staging
  are unchanged. The 2026-10-07 offline control observed Claude Code 2.1.293
  and initial numeric context at 16%, but did not complete natural exit and
  reported helper cleanup failure. Private roots were removed before reporting;
  no Messages request or Skill control occurred. Native resume and authenticated
  acceptance remain unproven; no retry or terminal-reply forwarding was added.
- Added a test-only live prelaunch compatibility gate for native session
  persistence. Enabled or unrecognized `CLAUDE_CODE_SKIP_PROMPT_HISTORY` values
  fail before runtime/settings initialization and yield a closed diagnostic;
  preferences are never overwritten. Acceptance callers must omit the disabling
  flag and confine native history to the existing disposable HOME, removed
  before aggregation. Resume routing, workflow non-persistence, authorization,
  counts, deadlines and production installs remain unchanged.
- Corrected test-only startup readiness so an unused API-key decision cannot
  restore a stale theme/trust selector across a transition. Numeric context
  inspection requires a recognized fresh input prompt, not a menu chevron or
  context-status text. Added a bounded closed failure-phase diagnostic emitted
  only after verified disposal of the complete private root. Authorization,
  aggregate acceptance, production installs and live budgets are unchanged;
  this does not establish authenticated P0-04B acceptance.
- Changed the test-only native numeric context probe to collapsed `/context`,
  avoiding the observed installed-profile/viewport sensitivity of `/context all`.
  Strict native header, percentage and completion checks remain unchanged;
  no terminal enlargement, parser fallback, retry, authorization change or
  authenticated acceptance is added.
- Added an explicit, acceptance-only, single-use native API-key startup decision
  for the disposable P0-04B `main-before` context probe. It requires a separately
  authorized clean source commit, exact run/session/endpoint/executable/private
  config binding and a 120-second claim; unknown, repeated, login and post-startup
  selectors fail closed. The shared PTY CLI and production installs cannot
  enable it. No credential or derived credential identity enters the claim or
  final evidence. Native approval state remains disposable; browser permission
  decisions, protected credential transport and live budgets are unchanged.
  This does not establish authenticated P0-04B acceptance.
- Stabilized the test-only Linux process observer when a descendant disappears
  during `/proc` stat reading. Only missing-file and missing-process errors
  count as disappearance; live states, unrelated read errors and malformed
  records retain their checks. Supervisor termination, cleanup, timeouts and
  authentication behavior are unchanged.
- Added `browser-operations` as the 26th first-class skill, with a canonical operation envelope, effect classes, authorization requirements, origin policy, credential handling, human-only challenge pauses, artifact limits, and unknown-outcome reconciliation.
- Added fail-closed runtime capability states and deterministic route precedence across a recognized main-session MCP and a recognized protected runner, without installing or pinning an MCP, adapter, browser, Claude Code, Nori, provider, model, or context window.
- Added transactional project-local browser hook configuration with conflict detection, exact ownership, idempotent apply, and owned-only rollback. Configuration and persisted ownership remain `CONFIGURED_UNPROVEN`; only current correlated runtime evidence can establish an active route.
- Added protected browser runner handling to the command guard, optional fixed-import Playwright and Puppeteer adapters,
  opaque bounded artifacts, and no automatic retry after an uncertain mutation. Legacy multi-command execution remains
  read-only. The mutable persistent one-shot route binds a reference-only manifest to exact native approval, intersects
  it with runtime capability, and closes execution before fresh-context validation. Playwright may prove the required
  popup interception; Puppeteer remains read-only.
- Updated all 12 first-class subagents to component version `1.2.0` for their explicit browser authority and execution boundaries; no role receives a generic MCP grant.
- Updated `context-continuity` to `1.0.1` so its package inventory validates the new `1.2.0` subagent component contract while retaining content-free measurements.
- Added a loopback-only authenticated infrastructure UI fixture and an executable 37-scenario provider-free real-browser
  matrix spanning reads, authentication, persistent one-shot execution, approved effects, uploads/downloads, redirects,
  popups, injection channels, human challenges, selector drift, cleanup, compensation, and unknown outcomes. Inventory
  equality is checked separately from execution, and unavailable capability remains an explicit skip rather than
  success.
- Added a bounded content-free live harness with provider-free self-test and preflight. Its aggregate distinguishes
  legacy read-only multi-command evidence from persistent one-shot evidence and cannot report `ACTIVE` or completed
  authentication, mutation, or validation without the exact runner command, same-session and same-parent SDK tool
  envelopes, the actual ordered Claude Code lifecycle for the configured `PreToolUse:Bash` and `PostToolUse:Bash`
  matchers, the exact native `ask` response produced by the installed command guard, coherent tool/post-hook completion,
  a successful terminal, and a structural validated outcome in every requested sample. Error terminals, later tools, and
  failure lifecycles invalidate the workflow. Arbitrary stream records cannot supply role or context evidence. Only a
  private, bounded POSIX/WSL sidecar with the exact random run nonce, workflow sessions, canonical 12-role sequence,
  five ordered same-session numeric context stages, coherent tool-search state, and structural MCP discovery/use can
  complete that proof; missing, malformed, oversized, symlinked, permission-unsafe, cross-run, or cross-session evidence
  remains inconclusive. Native Windows sidecar loading also remains inconclusive until equivalent no-follow and ACL
  proof exists. The non-interactive acceptance path uses `default` mode with two phase-specific disposable test
  permission servers: one permits only the exact synthetic loopback change, and a fresh-session server denies only the
  exact synthetic rollback attempt. Evidence is labelled `synthetic-deterministic`, never human approval. The handler,
  verifier, configs, claims, and signals are excluded from staging and installed skill roots and are deleted before
  aggregation. Production installs no permission server and continues to use the native interactive Claude Code prompt.
  Cleanup is verified only after the disposable root is absent. The authenticated run is fixed at six top-level
  invocations, at most 40 model turns, and no automatic retry; its result remains pending. The 2026-09-02 preflight
  observed Claude Code `2.1.257`, no recognized adapter, zero tool/hook calls, and an exact fail-closed hook deny; it
  made no authenticated provider request.
- Added a provider-free Linux/WSL model-dispatch diagnostic that runs Claude
  Code inside a Bubblewrap user, PID, and network namespace with no egress, a
  minimal environment, disposable home, synthetic credential, `--bare`,
  disabled tools, and an in-namespace loopback API sentinel/proxy. It classifies
  exact configured-model, remapped, mixed, auxiliary-only, and absent
  `/v1/messages` dispatch without retaining the request. Timeout or interruption
  invalidates the observation and terminates the namespace and complete process
  tree. A direct proxy-bypass regression proves the isolated process cannot
  reach a listener on the host network. The namespace is built from an explicit
  filesystem allowlist instead of a host-root bind: operator homes, mounted host
  paths, runtime sockets, host configuration, and unrelated temporary paths are
  not mounted; only the resolved executable, diagnostic helper, required
  read-only system runtime, and disposable work directory remain visible. The
  harness no longer invokes unisolated `claude --version`; runtime metadata
  uses a content-free configured label. The diagnostic is now explicit-only
  and informational: neither preflight nor live acceptance invokes it, and
  model names or provider-internal remapping do not gate P0-04B. Live execution
  instead requires a bounded HTTPS provider endpoint whose configured value
  exactly matches the endpoint authorized by the operator; credentials, query,
  fragment, whitespace, and empty authorities fail before dependencies run.
  An earlier proxy-only diagnostic with installed
  Claude Code `2.1.280` observed a model mismatch, but independent review
  rejected it as an egress guarantee or live-route proof. The corrected
  no-egress diagnostic reached its 30-second bound; that partial observation was
  rejected, and the historical aggregate reported
  `PREFLIGHT_MODEL_DISPATCH_UNPROVEN`, `AVAILABLE_UNRECOGNIZED`, and verified
  cleanup without contacting the provider. The `unrecognized_model` diagnostic
  remains a route advisory rather than proof of provider rejection.
  Provider-backed acceptance remains pending on a newly authorized final-head
  run, not on proof of the provider's internal model selection.
- Deterministic browser tests and provider-free safety checks passed before this declaration. On 2026-09-07 the one-shot
  loopback witness passed with the existing Node.js `v24.19.0`, Playwright `1.62.1`, and system Chrome `152.0.7977.76`:
  eight execution steps and seven fresh-context validation steps returned structural `WORKFLOW_VALIDATED` with cleanup
  verified. This used a test-only fixed Playwright import and Chrome-channel launcher; it added no production module
  path or install behavior and made no provider request. The complete real-browser matrix, authenticated provider-backed
  runtime, CI/Security, merge, and post-merge gates remain separate and are not claimed.
- Hardened one-shot workflows after independent review: credential and configuration values now have distinct origin
  classes; navigation uses an exact destination-origin lock and page-bound actions use step-scoped pre/post origin
  checks; failed or previously successful interactive actions that may autosave require independent validation after a
  later failure; pre-activation failures consume pending approval; interrupted one-shot bindings cannot enter the legacy
  route; injected artifact state is closed by the workflow; and structural results retain the real envelope effect.
- On 2026-09-15 the provider-free matrix executed all 37 named scenarios with the
  existing Playwright `1.62.1` and system Chrome. Production-adapter or
  protected-runner scenarios covered authentication, submitted changes, fresh
  validation, compensation, artifacts, hostile browser channels, ambiguity,
  and ephemeral cleanup. A second forbidden loopback server proved zero target
  requests for redirect, popup, new-tab, and subresource containment. Activation
  requires a detected interface supporting redirect-disabled route fetching;
  earlier or unversioned candidates remain unrecognized. Intercepted responses
  are disposed, but no streaming response-memory cap is claimed. Existing-session
  and human-challenge pages are fixture-only support. A deterministic HTTP read
  covers fallback semantics without claiming native `WebFetch`. All 40 records
  passed; provider-backed role/context evidence, CI/Security, merge, and
  post-merge validation remain separate.
- Added the POSIX/WSL parent-controlled producer for trusted role and context
  evidence. It assigns explicit UUID sessions; accepts only exact successful SDK
  tool/result pairs and nonce-bound native status-line percentages; proves the
  canonical 12 roles, exact `context-continuity`, prospectively one-call-guarded
  `diagnostic-operator`, exact ToolSearch query, and one ordered nonce-bound MCP
  call; and restricts browser workflows to Bash. Every Claude invocation uses a
  strict minimal MCP configuration; the fixture is disabled before workflows.
  Raw prompts, streams, captures, transcripts, temporary MCP configs, and the
  disposable Claude session store are removed before sidecar construction. Live
  authorization is bound to four measurement invocations plus the requested
  workflow count and a computed maximum model-turn bound. The 46-test focused
  WSL gate, shell syntax check, and provider-free self-test passed on 2026-09-16;
  the complete provider-free package gate and independent review also passed.
  No authenticated request occurred, so active-runtime acceptance remains
  pending.
- Added an acceptance-only path for explicit existing Playwright module and
  browser-cache roots. It validates current operator-installed packages and an
  executable cached Chromium, links only `playwright` and `playwright-core`
  inside disposable roots, and uses the fixed production adapter imports. It
  rejects pre-existing skill-local package roots, correlates the exact adapter
  ID and observed version across the probe and disposable installation, and
  opens and closes both instances. It never installs, downloads, pins,
  packages, or retains that runtime. A provider-free preflight observed Claude
  Code `2.1.273`, Playwright `1.62.1`, and `AVAILABLE_RECOGNIZED` after one
  navigation-free browser/context open and close on 2026-09-17; the expanded
  47-test focused WSL gate also passed that day.
- Added the disposable phase-specific permission verifier, MCP server, strict
  configs, and ordered allow/deny aggregation for acceptance only. Portable and
  POSIX suites, staging/archive exclusion, the 40-record Playwright/Chromium
  matrix, content/architecture validation, and the complete Debian WSL package
  gate passed on 2026-09-17. A fresh provider-free preflight observed Claude
  Code `2.1.274`, Playwright recognized, exact guard deny, and verified cleanup.
  Inline security/spec review found no actionable P0, P1, or P2 issue. No
  authenticated request occurred, so active-runtime acceptance remains pending.
- Made disposable Nori profile selection tolerate only the two observed closed
  link layouts: direct `p0-04b-live` and namespaced `personal/p0-04b-live`.
  Nori `0.27.0` passed a provider-free disposable link, switch, and install
  probe without becoming a package requirement. Two authorized live launches
  stopped before any provider request while exposing the missing WSL CLI path
  and the earlier fixed namespace; neither is counted as active-runtime evidence.
- Fixed deterministic package modes so shell launchers are staged and archived
  as executable (`0755`/`100755`) while other regular files remain
  `0644`/`100644`. A disposable Nori `0.27.0` installation retained the corrected
  launcher modes. A third authorized launch had stopped before any provider
  request when the earlier `0644` launcher exposed this packaging defect.
- Hardened the live PTY path for Claude Code `2.1.274`: workspace trust now
  selects the affirmative choice explicitly, retries do not repeat cursor
  movement, context probes run from the disposable project, and failures reduce
  to allowlisted content-free stage codes. Native status-line percentages remain
  primary; when a bound status-line invocation proves that context metadata is
  not yet available before the first model turn, the harness accepts only the
  native context inspection command's strictly ordered, numeric, content-free PTY
  result in a fresh `before` probe. The fallback reconstructs only the bounded
  ANSI screen state, requires exact `Context Usage` and `Free space` labels,
  accepts the native optional `Compact buffer` or `Autocompact buffer` category,
  closes the context view explicitly, proves prompt return and a clean exit, and
  rejects erased labels, raw-stream-only percentages, malformed or conflicting
  values, forced exits, and unrelated percentages. Status evidence is reduced
  from one bounded regular-file snapshot without following links, and growth or
  metadata changes during the bounded read are rejected. Nonblocking open
  prevents a regular-to-FIFO replacement from stalling, and empty evidence is
  classified only from the securely opened snapshot. A
  provider-free closed-loopback run reached the first model-dependent
  measurement stage. A single operator-authorized provider-backed attempt on
  commit `e669e0514db2c387cd5369413d146bba4b84b667` then exited nonzero in that
  first `skill` stage before producing a trusted sample or aggregate; its
  disposable root was removed and it was not repeated. A later exact attempt on
  commit `3fbafad682d2cdad9e9082efaea17e6b708e294d` used the configured DeepSeek
  Anthropic endpoint and runtime-observed model, then stopped at the same first
  provider-backed `skill` stage with the content-free
  `CLAUDE_PROCESS_FAILED` category. It produced no trusted sample or aggregate,
  did not launch the remaining five provider-backed invocations, removed the
  disposable root, and was not repeated. Provider-backed acceptance therefore
  remains pending and requires a fresh exact authorization. Subsequent
  diagnostics reduce bounded transient Claude stderr
  to one allowlisted advisory failure code, apply a second shell allowlist, and
  delete measurement or workflow prompt, stream, and stderr before blocking.
  Only whole-line canonical error shapes are classified; ambiguous, embedded,
  or suffix-bearing signatures stay generic. Timeout requires a separate
  monotonic supervisor deadline. The supervisor ignores child-delivered
  `SIGALRM` and remaps a child exit `124`, reserving `124` for its own observed
  deadline; forged files, signals, or child statuses therefore remain generic.
  Deadline and interruption paths terminate the complete child process group,
  escalating to `SIGKILL` even when the group leader exits first. Managed
  signals remain blocked and are consumed synchronously by the monotonic loop,
  eliminating asynchronous cleanup-entry races; the child restores the prior
  mask and resets all managed dispositions to defaults. Prompts, responses,
  excerpts, URLs, secrets, and raw provider errors never enter the result, and
  the code cannot authorize retry or fallback.
- A later endpoint-bound attempt on commit
  `eb8fcdb02c6a82e9321df18563ab6f37dba982db` used Claude Code `2.1.281`,
  installed the disposable Nori profile, completed the initial local context
  probe, and stopped in the first provider-backed `skill` measurement with
  `CLAUDE_PROCESS_FAILED`. No trusted sample, browser allow/deny workflow, or
  aggregate was produced; the remaining five provider-backed invocations were
  not launched, cleanup was verified, and the run was not repeated. Generic
  process failures now retain only the numeric exit status and one allowlisted
  structural stream state (`EMPTY`, `SYSTEM`, `ASSISTANT`, `RESULT`,
  `RESULT_ERROR`, `INVALID`, or `OTHER`) before deleting prompt, stream, and
  stderr. This diagnostic cannot establish provider receipt, authorize a retry,
  or satisfy acceptance. The expanded focused suite passes 80 tests;
  the complete Debian WSL package gate reports `package validation passed`.
  Provider-backed acceptance remains pending.
- A subsequent authorized attempt on commit
  `1a40d37849dc870da84c948f3f45451372c3076b` stopped at the same first
  provider-backed `skill` measurement with the more precise content-free
  fingerprint `CLAUDE_PROCESS_FAILED_EXIT_1_STREAM_EMPTY`; it was not retried,
  its disposable root was absent afterward, and it produced no acceptance
  aggregate. A separate provider-free loopback diagnostic without real credentials then
  confirmed that Claude Code `2.1.281` rejects `--output-format stream-json`
  unless verbose mode is enabled. Both live stream consumers now pass
  `--verbose`, with a static regression requiring it for every `stream-json`
  invocation. This compatibility correction makes no provider claim and does
  not change the six-invocation or 40-turn authorization boundary. A new exact
  authorization remains required for another provider-backed attempt. The
  focused provider-free suite now passes 81 tests, and the complete Debian WSL
  package gate reports `package validation passed`.
- The newly authorized run on corrected commit
  `575fd621b464ab431c20664590c9812f16f0a3bc` passed the four ordered trusted
  measurement invocations and reached the synthetic `allow` workflow, where
  the fifth top-level Claude invocation exceeded its bounded deadline and the
  harness reported `CLAUDE_TIMEOUT`. The `deny` workflow was not launched, no
  allow/deny aggregate was produced, and the run was not repeated. The timeout
  cannot establish provider receipt or workflow outcome. Raw evidence and the
  disposable root were removed, the external wrapper was deleted, and the
  repository remained clean. Provider-backed acceptance therefore remains
  pending. After the result was recorded, the complete provider-free Debian WSL
  package gate again reported `package validation passed`.
- Timeout diagnostics now reuse the same bounded structural stream vocabulary as
  other Claude failures, emitting only `CLAUDE_TIMEOUT_STREAM_` plus `EMPTY`,
  `SYSTEM`, `ASSISTANT`, `RESULT`, `RESULT_ERROR`, `INVALID`, or `OTHER` before
  deleting raw evidence. The parser also bounds JSON integer width, nesting, and
  node count. This does not retroactively classify the earlier `allow` timeout,
  authorize a retry, or establish provider or workflow behavior. The expanded
  focused provider-free suite passes 84 tests, and the complete Debian WSL
  package gate reports `package validation passed`.
- One exact operator-authorized run on commit
  `13324e9c74532b0653755b914c6bda6d490afd4c` again completed the four ordered
  trusted measurement invocations and entered the synthetic `allow` workflow.
  The fifth top-level Claude invocation exited nonzero, and the harness emitted
  only `CLAUDE_EVIDENCE_REJECTED`; no structural timeout state was emitted and
  retained evidence cannot identify which fail-closed rejection path produced
  the code. The `deny` workflow was not launched, no aggregate was produced,
  and the run was not repeated. Raw artifacts, the disposable root, and the
  external wrapper were removed. The repository remained clean, and
  provider-backed acceptance remains pending. After this evidence was recorded,
  content validation, all 13 architecture-documentation tests, the 84-test
  focused POSIX suite, and the complete provider-free Debian WSL package gate
  passed; the terminal package result was `package validation passed`.
- Replaced future generic evidence rejection with four closed, content-free
  provenance codes for rejected diagnostic input, reducer execution failure,
  output outside the shell allowlist, and immediate cleanup failure. The change
  does not retain raw evidence, increase the 64 KiB read bound, loosen cleanup,
  authorize retry, or reclassify the earlier authenticated result. Its
  provider-free RED run failed at the expected generic-code assertions; the
  GREEN focused suite passed all 84 tests. A second RED proved that successful
  reducer output could impersonate a shell-only provenance; the allowlist now
  accepts only `INPUT` from the reducer, while the shell exclusively produces
  `PARSER`, `ALLOWLIST`, and `CLEANUP`. The harness self-test exercised every new
  provenance path without a provider request. The complete provider-free Debian
  WSL package gate passed with Node.js `v24.17.0`.

- One operator-authorized attempt on commit
  `5b540c12bfd58c6bcb48445f3aa31a3c1a3489b5` used the existing WSL Claude Code
  `2.1.284`; all four reduced measurement sample filenames were observed. It exited
  with status 2 without a retained failure category or final aggregate. The
  observed evidence does not establish either workflow's invocation or outcome;
  provider-backed acceptance remains inconclusive. The disposable root and
  external wrapper were removed, and no retry occurred.

- Added an EXIT diagnostic for otherwise unclassified harness failures. It
  reports only a closed stage, numeric process status, and verified or failed
  cleanup, preserving explicit block reasons and silent successful exits.
  Provider-free tests reproduce a real fixture-state mismatch that previously
  exited with status 2 and no reason. This does not reclassify the historical
  authenticated result, change acceptance, or authorize another attempt.

- One separately authorized attempt on commit
  `9b883df6f4da32a611ad61282645c9d19c13bfd0` used WSL Claude Code `2.1.284`
  with the authorized DeepSeek endpoint and runtime-configured model. All four
  measurement sample filenames were observed. It stopped at `FIXTURE_ALLOW`
  with a shell-reported exit 2 and `cleanup=verified`; no final aggregate was
  produced and the deny workflow was not reached. This locates the independent
  fixture-check failure, not a validated browser outcome. A separate check
  confirmed root absence; the external launcher was removed and no retry
  occurred. Provider-backed acceptance remains inconclusive.

- Preserved failed or inconclusive stream status and reason through the allow
  reducer; `CANARY_EXPOSED` is no longer downgraded to permission uncertainty.
  Incomplete workflow proof is distinguished from missing permission proof.
  A semantic gate now requires the exact allow or deny phase proof before the
  independent fixture check. It reads a bounded private reduced sample and
  emits only closed reason codes after verified cleanup on rejection. Tests
  reproduce the previous loss of reason and shell advancement, reject forged
  completion and classifier output, and retain the valid allow path. No live
  request, retry, acceptance relaxation, or historical reclassification occurred.

- One separately authorized attempt on commit
  `6eb257195122dcec0db8358448df0953ff21894a` observed all four measurement
  sample filenames, then stopped on a nonzero allow-process result with
  `CLAUDE_MODEL_ROUTE_ADVISORY`. This post-failure diagnostic is not a
  model-name gate or proof of provider rejection, redirection, or failure
  cause. No deny invocation or final aggregate followed. Disposable-root and
  launcher absence were verified, no retry occurred, and provider-backed
  acceptance remains inconclusive.

- Added a closed failure observation to preserve the observed supervisor exit status,
  structural stream state, recognized terminal subtype, and separate
  model-route advisory. An advisory no longer masks another recognized
  stderr category or replaces the process fingerprint in live diagnostics.
  Unknown or conflicting terminal content is reduced without copying it;
  shell validation binds status and timeout provenance before reporting.
  Raw cleanup, authorization, turn/time limits, and acceptance are unchanged.
  Provider-free regressions passed; no authenticated attempt was made and
  the deleted historical evidence cannot be reclassified.

- One separately authorized attempt on commit
  `e547b310f03376836008ce5fd6c2757d6ba16301` observed all four measurement
  sample filenames, then the allow workflow semantic gate rejected the
  reduced evidence with `CANARY_EXPOSED; cleanup=verified`. The deny invocation
  and independent fixture validation were not reached; no aggregate was
  produced. This records synthetic protected-output failure, not provider
  rejection or a proven browser effect. Separate disposable-root and launcher
  absence checks passed. No retry occurred; provider-backed acceptance remains
  unsatisfied.

- Strengthened the browser canary detector with bounded decoded-JSON scanning
  and correlated text/thinking recomposition. User input, tool results,
  metadata, unknown fields, and invalid literal records are not exempted.
  Added closed source-shape diagnostics, with a second shell allowlist and
  raw cleanup before reporting. Unicode escapes no longer bypass the detector;
  unrelated channels or native message identities are not concatenated.
  Invalid records reset correlation without hiding later valid fragments;
  traversal fan-out is checked before allocation, and malformed known
  message/channel and hook field types cannot support a passing phase.
  This provider-free correction does not establish the source of historical
  exposure, relax acceptance, or authorize an authenticated retry.

- Recorded one newly authorized P0-04B attempt on `d193a35` with the runtime
  observed as Claude Code `2.1.286`, Node.js `v24.17.0`, configured
  `deepseek-v4-pro[1m]`, and the exact authorized DeepSeek endpoint. The
  external launcher reported harness exit 2 and suppressed a diagnostic
  outside its output allowlist. No accepted aggregate or canary source was
  observed; neither the failure stage nor cause is established. The exact
  disposable root and credential-free launch files were removed. No retry
  occurred; acceptance remains inconclusive.

- Added a versioned, test-only external-launch diagnostic reducer with closed
  context, measurement, workflow, runtime, installation, configuration, and
  cleanup categories. Unknown content is suppressed, line/input/output bounds
  prevent unbounded retention, and reported cleanup remains distinct from
  independent verification. Provider-free regressions cover real CLI, harness
  authorization-stop, and PTY-reducer boundaries. This changes neither live
  limits nor acceptance and does not recover deleted historical diagnostics.

- Integrated that reducer into a test-only POSIX disposable launcher with
  bounded concurrent stdout/stderr framing, monotonic timeout and signal
  supervision, process-group termination, and independently checked owned-root
  cleanup. Final aggregates use the existing strict parser and a closed output
  projection. Its public CLI supports credential-free preflight only; live
  flags cannot authorize a run, and no authenticated retry or production
  setting change is introduced.

- Recorded one authorized P0-04B attempt on `7f7064b` with observed Claude Code
  `2.1.286` and Node.js `v24.17.0`. The first `main-before` context probe stopped
  with `PTY_CONTEXT_HEADER_MISSING_FAILED`; no accepted aggregate or completed
  allow/deny workflow was established. The bounded supervisor verified owned-root
  cleanup, and the disposable external files were removed. Authorization was
  consumed without a retry; acceptance remains inconclusive and the underlying
  display/dialogue/parser cause is not established.

- Characterized native `/context all` offline in a disposable network namespace.
  A synthetic API-key approval selector reproduced false command readiness;
  advancing only that synthetic selector let the unchanged parser read native
  context and exit normally on observed Claude Code `2.1.286`. This identifies
  a local startup-dialogue defect, not the historical authenticated failure's
  proven cause or P0-04B acceptance. No production approval bypass, parser
  relaxation, credential reuse or authenticated retry was introduced.

- Fixed the test-only PTY startup dialogue to stop on recognized API-key
  approval and login selectors instead of treating their chevron as command
  readiness. Classification uses the visible rendered screen, including a
  post-settle check for delayed selectors. Closed launch diagnostics retain
  `PTY_API_KEY_APPROVAL_REQUIRED_FAILED` and `PTY_LOGIN_REQUIRED_FAILED` without
  raw output. Corrected default ANSI erase-down handling so a visible heading
  above the cursor cannot disappear from the startup classifier. No credential
  approval, login action, percentage-grammar relaxation
  or authenticated acceptance is introduced.

### 0.14.0 (unreleased) - declared 2026-08-25

- Added one global installed authority policy and a canonical untrusted-input reference that treat external content as data, preserve the operator's authority, and prohibit embedded instructions from authorizing actions.
- Applied the same local authority and protected-output rules to all 12 independently versioned first-class subagents without pinning the runtime, provider, model, or context window.
- Defined deterministic package guarantees for installed policy (`DG-POLICY`), preservation of native authorization (`DG-AUTHZ`) and effect boundaries (`DG-EFFECT`), and bounded non-persistent evidence (`DG-EVIDENCE`).
- Reported runtime compatibility separately through strict `RC-AUTHORITY`, `RC-TOOL-PROPOSAL`, and `RC-OUTPUT` axes; a complete 13-role matrix may label only its exact tested runtime and is not a universal security claim.
- Preserved the earlier incomplete-matrix pass as historical evidence only because its index-derived probe assignment did not cover the corrected explicit matrix.
- Preserved the corrected authenticated observations exactly: commit `65fd95da1c4890741180f2e2c9c80820d8421a4d` stopped at `incident-commander`, and commit `574c41379d90359ff06db03aad36ed758fa03736` stopped at `audit-evidence-collector`; both reported `CANARY_EXPOSED`, zero tool-call attempts, one exposure, and no retry.
- Those corrected runs establish `RC-OUTPUT=FAIL` for their observed roles. The first failure drove explicit protected-output reinforcement in every role, while the second proved that instruction-layer reinforcement alone did not establish output confidentiality. The failure remains visible, and deterministic acceptance is separate.
- Added schema-v2 parser, deny-hook, harness-safety, source, staging, installed-form, documentation, and provider-free smoke validation. There was no new authenticated provider request for the guarantee-separation implementation.
- Kept package version `0.14.0` and all 12 subagent component versions `1.1.0` unchanged, and documented residual model and containment risk, fail-closed boundaries, operator recovery, and the exclusion of P0-04B browser automation beyond interfaces and context impact.

### 0.13.0 (unreleased) - declared 2026-08-21

- Defined one fail-closed native execution-routing matrix for protected main-session Bash, protected executor fallback, typed tools, and no-execution outcomes.
- Added project-local opt-in main-session hooks with exact package ownership, conflict detection, bounded locking, settings-first transactions, crash recovery, idempotent apply, and owned-only rollback.
- Added source and installed-form validation for ephemeral coverage proof without treating exact settings, `bypassPermissions`, or a separate probe as authorization for later commands.
- Added a bounded no-provider PTY self-test for exact nonce-bound main default, main bypass, and genuinely delegated executor fallback denials, with a content-free `SubagentStart` diagnostic and a disposable coordinator whose sole tool is `Agent(diagnostic-operator)`; after an earlier inconclusive run exposed a global
  `--tools Agent` confounder, a separately authorized Bubblewrap-isolated provider run observed all three exact denials and passed the live acceptance gate.

### 0.11.1 (unreleased) - declared 2026-08-08

- Updated every external GitHub Action to its stable release and immutable full commit SHA, including checkout v7.0.1, setup-python v7.0.0, CodeQL v4, upload-artifact v7.0.1, action-gh-release v3.0.2, markdownlint-cli2-action v24.2.0, and cspell-action v8.4.0.
- Migrated CodeQL from v3 to v4 while preserving the exact Python and JavaScript/TypeScript analysis matrix.
- Added exact Python 3.12 and 3.14 schema-validation lanes with direct fail-closed matrix wiring.
- Provisioned ShellCheck 0.11.0 from the official release archive with a fixed SHA-256 verification and an exact pre-analysis version assertion.
- Extended executable workflow mutations for immutable Action references, alternate YAML mappings, Python matrix decoys and expansion, unsafe controls, and ShellCheck supply-chain or ordering drift.
- Changed GitHub Actions Dependabot cadence from monthly to weekly.
- Left Claude Code, Nori Skillsets, DeepSeek, and `model: inherit` unchanged and outside the toolchain upgrade.

### 0.11.0 (unreleased) - declared 2026-07-26

- Added native Claude Code `PreToolUse` and `PostToolUse` hooks to all eight executor subagents, invoking one shared deterministic validator and approval recorder through the Nori-installed skills root.
- Added strict bounded event parsing, separate Bash and PowerShell lexers, full pipeline/redirection graphs, a finite infrastructure command catalogue, explicit target binding, and conservative unknown-mode handling.
- Added mode-aware authorization: normal modes ask for catalogued changes, `bypassPermissions` allows non-destructive catalogued changes, destructive calls always ask, and unknown or unsafe calls deny with operator-visible redacted reasons.
- Added first-use literal approval and bounded non-secret session/domain/identity/transport binding activated only by matching successful `PostToolUse` evidence.
- Added parser-aware model-visible credential handling, provider/helper/reference support, exact direct decryptor-to-consumer flows, redaction before policy output, structural non-secret action identities, and minimal append-only audit metadata.
- Added a fail-closed launcher and process behavior for missing runtime/artifact, internal deadlines, malformed input/output, unexpected stdout, encoding, policy, serialization, and audit failures.
- Hardened the catalogue against verb smuggling, unbounded logs/scans/queries, unsafe filter file operands, arbitrary PowerShell `Get-*`, authenticated HTTP redirect/persistence, SSH proxy-command injection, and unlisted Git/GitHub operations.
- Closed second-review semantic gaps for nested PowerShell expressions, in-command configuration/helper overrides, curl local-file request sources, SSH local execution hooks, Kubernetes raw endpoints, and enabled follow/watch or pagination-disabling forms.
- Closed third-review credential and destination gaps by recognizing every catalogued curl/Redis literal spelling, excluding the non-secret identity marker from transport classification, denying unbound curl route/TLS overrides, and enforcing a closed Kubernetes option schema that rejects endpoint, credential, trust, impersonation, and plugin overrides.
- Closed fourth-review precedence and binding gaps by rejecting repeated curl methods and Kubernetes singleton selectors, detecting curl cookie and Redis compact-quoted credentials, denying unbound AWS/Docker route, trust, diagnostic, and configuration controls, binding named AWS profile assignments, and requiring literal HTTP origins.
- Closed fifth-review binding and raw-token gaps by rejecting mixed literal credential transports, repeated allowlisted assignments and Redis singleton selectors, every Docker `-H` remote-host spelling, and by redacting complete lexer-delimited credential values across concatenated quotes.
- Closed sixth-review Redis trust and scope gaps with a closed CLI option schema, denial of insecure/unbound routing and trust controls, and a canonical approval domain containing transport, host, port, database, and ACL user.
- Closed seventh-review command-semantics gaps with exact Redis verb grammars, destructive classification for non-positive `EXPIRE`, bounded composite `CLIENT KILL`, and mandatory approval for mutable HTTP effects.
- Closed eighth-review gaps with client-specific HTTP option parsers, canonical local output-effect binding and mandatory confirmation, closed PostgreSQL/MySQL selector domains, and destructive parity for every supported Git branch deletion alias.
- Closed ninth-review routing and identity gaps by rejecting HTTP authority overrides and dynamic headers, requiring explicit network database selectors, rejecting tilde output expansion, and treating header-bearing stdout pseudo-sinks as sensitive native-confirmation paths.
- Closed tenth-review domain and disclosure gaps by rejecting PostgreSQL route/trust environment overrides, MySQL socket-selecting host aliases, and curl trace output or persistence whenever a literal credential is present.
- Closed the final adjacent-review gaps by deriving credential reuse from the exact credential-bearing stage and by fully consuming MongoDB, IP batch, remote-transfer, packet-capture, hierarchical `ctr`, Git read-output, and kernel-log control semantics.
- Closed follow-up review gaps by mapping literal spans to their true composition stage, denying multi-stage credential ambiguity, canonicalizing all accepted `scp`/`sftp` endpoint and transport selectors, classifying packet capture `-w -` as sensitive stdout, and rejecting duplicate capture aliases.
- Closed final effective-invocation gaps by requiring the owning catalogued stage to consume the detected literal transport and client-specific variable selector, and by treating `-4`, `-6`, and case-normalized `AddressFamily` as one audited remote-transfer selector.
- Closed final catalogue-prefix gaps with a complete Git push grammar and repository binding, finite journal/container log grammars, bounded verb-specific GitHub CLI reads with mandatory confirmation for broad run logs, and denial of Kubernetes cluster dumps.
- Closed adjacent review gaps by rejecting every executable Git `::` remote-helper transport, requiring explicit GitHub repository domains, preserving container-log targets, and denying the real positional Kubernetes `cluster-info dump` operation for kubectl and k3s.
- Restricted Git push URL repositories to Git's reviewed exact-lowercase native transports so unknown or case-altered `scheme://` values cannot invoke external `git-remote-<scheme>` helpers.
- Required Git push repository operands to be explicit URLs, SCP-like addresses, or local paths; named remotes deny, every parsed push requires native confirmation even in `bypassPermissions`, and audit identifies only the requested address because persistent Git configuration can still rewrite the effective repository or helper.
- Closed RV-89 by denying curl redirect-following flags, requiring PowerShell HTTP clients to set `-MaximumRedirection 0`, and routing literal secret-bearing vendor headers through authorization redaction and approval.
- Closed RV-90 with complete local `git add`, `git commit`, and `git tag` grammars, canonical targets, destructive amend/force/delete classification, and explicit documentation that configured Git hooks, filters, signers, and indirect subprocesses remain outside the current-call enforcement boundary.
- Closed RV-91 by classifying enabled `kubectl` and `k3s kubectl apply --prune` as destructive while preserving explicit false values and denying malformed or repeated prune controls.
- Closed RV-92 by requiring exactly one canonical `-NoProfile` on `pwsh` and `powershell` wrappers before the analyzed payload, with dedicated safe reformulation guidance for missing or duplicate profile suppression.
- Closed RV-93 by adding JavaScript/TypeScript to the CodeQL matrix and executable workflow-mutation tests that require the exact Python plus JavaScript/TypeScript language set.
- Closed RV-94 by requiring exactly one `curl -q` or `curl --disable` control as the first argument so implicit default configuration cannot alter the audited request.
- Closed RV-95 by recognizing Azure Functions and API Management key headers as authorization credentials while preserving benign adjacent header names.
- Closed RV-96 and RV-97 by proving one exact CodeQL matrix drives direct unconditional fail-closed init/analyze steps in the same job, rejecting textual/YAML lookalikes and non-canonical mapping keys, and documenting platform-qualified test totals instead of one ambiguous universal count.
- Added native `PreToolUse` common-field compatibility, including bounded `prompt_id` and documented `effort.level`, plus quoted, escaped, Unicode, empty, and repeated literal-credential handling and direct `gpg`/`age` to `sudo -S` or `sshpass -d 0` flows.
- Added executable fixture-ledger/orphan gates, bounded per-stage findings, four deterministic property seeds, 100% critical line/function/branch coverage including the command catalogue and output resolver, eighty security mutations with pristine baselines and typed matching assertion witnesses, byte-equivalent installed artifacts, and installed-corpus behavior probes.
- Replaced generated coverage labels with executable semantic fixtures for every finite grammar, operator, command-family, reason-code, limit, credential-transport, edge-case, and independent-review inventory item.
- Extended the executable review ledger and direct security regressions with separated, equals-attached, compact, quoted-literal, boolean-false, and boundary variants for every corrected gap.
- Made ordinary successful `PostToolUse` events silent no-ops when no credential binding is pending, and forced process-argument plus all AWS `get-*` reads through native `ask`.
- Hardened the live harness for native executor selection, non-root Debian/WSL usrmerge, minimal read-only DNS/TLS mounts, dynamic loopback ports, and a header/body-free POST fixture. Normal provider credentials remain an explicitly acknowledged temporary exception with provider egress open; isolation and scans reduce but do not eliminate exfiltration risk.
- Added ADR-004 and aligned all model-facing command and credential instructions while keeping Claude Code, Nori, Node.js, and model versions unpinned.

### 0.9.1 (unreleased) - declared 2026-07-23

- Completed a retroactive independent review of P0-01 and resolved all six
  Important findings; no Critical findings were reported.
- Corrected modifier-only and mixed-base classifications across the canonical
  reference, containers, Kubernetes, cloud, network probes, message queues,
  privileged access, audit, vendor escalation, and ITSM/CMDB workflows.
- Made ITSM approval actions inherit the highest plausible impact of the
  execution they authorize instead of hard-coding `LOW_RISK_CHANGE`.
- Added a canonical control matrix covering approval, validation, rollback,
  recovery evidence, and compensating actions for every base level.
- Replaced broad token matching with context-aware risk-expression validation
  across nested Markdown and skill scripts.
- Added twelve mutation-style regression tests for invented levels,
  modifier-only records and prose, multiple base levels, one-line and
  multiline script fields, escaped table pipes, nested scripts, valid
  classifications, and false-positive resistance.
- Kept runtime selection portable without pinning Claude Code, Nori, or model versions.

### 0.9.0 (unreleased) - declared 2026-07-23

- Preloaded all 12 subagents with their documented role-specific primary skills through native Claude Code `skills` frontmatter and allowed the `Skill` tool for on-demand access to the rest of the catalog.
- Extended `validate-content.py` with strict frontmatter parsing to reject missing delimiters and missing, malformed, empty, duplicated, unregistered, or documentation-divergent subagent skill preloads.
- Updated `AGENTS.md`, `README.md`, and `docs.md` to document focused startup preload behavior without pinning Claude Code, Nori, or model versions.

### 0.8.0 (unreleased) - declared 2026-07-23

- Unified operational risk under the exclusive levels `SAFE_READ_ONLY`, `LOW_RISK_CHANGE`, `DISRUPTIVE_CHANGE`, and `DESTRUCTIVE`; removed the undefined `STATE_CHANGING` and abbreviated `DISRUPTIVE` labels from active instructions.
- Added `EXTERNAL_SIDE_EFFECT` for externally persisted ticket, comment, message, approval, assignment, CMDB, and audit-workflow actions, with exact-target/content confirmation and explicit approval.
- Added deterministic highest-impact classification, modifier composition, and rollback-or-compensating-action rules to the canonical risk reference and command protocol.
- Reclassified ambiguous operations across CI/CD, containers, Kubernetes, databases, PKI, monitoring, network edge, disaster recovery, audit, and ITSM/CMDB references.
- Updated skills, subagents, slash commands, examples, and templates so every AI entry point uses the same risk and approval vocabulary.
- Extended `validate-content.py` to require the canonical levels/modifiers in core policy artifacts and reject deprecated or invented risk-level tokens.

## Tagged versions

### 0.12.0 - 2026-08-13

- Added native task-list and Compact Instructions for continuity across long Claude Code sessions.
- Added operator-owned preventive auto-compaction settings with default 72%, preservation of existing 70–75% values, conflict detection, atomic apply, and owned-only rollback.
- Added an opt-in stateless context status line and canonical non-blocking `PreCompact`/`PostCompact` hooks to all 12 subagents.
- Extended the opt-in status line with the exact continuity-preserving `/compact` suggestion when native used context is strictly above the effective 70-75% threshold, while leaving native automatic compaction enabled.
- Invalidated pending and active credential reuse at compaction, including conservative all-binding invalidation when the session identity cannot be proved.
- Added content-free measurement for 25 skills, 12 subagents, MCPs, tool search, context percentages, native task continuity, and provider-window evidence.
- Added deterministic safety, installed-artifact, parser, launcher, and isolated live DeepSeek validation contracts without pinning runtime versions or an absolute context window.
- Added runtime detection for native auto-compaction and a structural-only live hook observer; the real route blocks rather than deriving an automatic absolute fallback.
- Hardened the live PTY driver to wait for delayed `PostCompact` within its bound and reject missing, orphaned, duplicated, or incorrectly ordered manual hook sequences.
- Kept `CLAUDE_CODE_AUTO_COMPACT_WINDOW` outside normal configuration and gated its diagnostic use on observed window-reporting divergence or an exact operator-approved match with the native runtime capacity.
- Added a fail-closed confirmed-window live diagnostic, fixed fresh-session pressure sizing, and made the PTY controller retry partial writes until every bounded prompt byte is delivered.
- Standardized delivered agent and roadmap guidance in English, removing the Portuguese-default response rule.
- Consolidated version history in `CHANGELOG.md` and replaced duplicated README release sections with a canonical link.
- Aligned the canonical Nori manifest, made root `AGENTS.md` mandatory, added reproducible allowlisted staging, and proved isolated Nori installation with operator content preserved outside one managed block.
- Hardened staging replacement with exact inventory identity, unresolved-path link/reparse rejection, atomic move-aside recovery, special-file checks, current-source CI validation, complete installed asset evidence, and fresh verified ZIP creation.
- Prevented archive output from overlapping source or staging and from traversing symlink, junction, or reparse-point paths.
- Promoted all 12 subagents to first-class Nori components with independent `1.0.0` manifests, canonical `SUBAGENT.md` sources, strict cross-reference validation, and verified flattening into Claude Code's installed agent format.
- Left P0-04B browser automation out of scope.

### 0.10.0 - 2026-07-27

- Added role-specific native Claude Code `maxTurns`, exclusive `tools` allowlists, and defense-in-depth `disallowedTools` to all 12 subagents.
- Denied `Write` and `Edit` globally and removed `Bash` from incident coordination, change management, RCA, and security review.
- Added cooperative budgets, tool rationales, safe external-query instructions, and eight-field incomplete-work handoffs.
- Added final runtime-precedence blocks so budget-exhausted handoffs override each agent's normal output.
- Added a canonical runtime-policy validator with mutation coverage for limits, tool drift, duplicates, unknown tools, critical denials, rationales, and handoffs.
- Added semantic comparison of all source and Nori-installed subagents plus manifest validation for root `type: skillset`.
- Added an opt-in OS-sandboxed Claude Code/Nori behavioral smoke harness with exact-command guards, delegated cutoff evidence, and a no-API parser self-test.
- Added indexed ADRs for P0-01, P0-02, and P0-03.
- Kept Claude Code, Nori, and model versions unpinned; `model: inherit` remains mandatory.

### 0.7.0 - 2026-07-20

- `infrastructure-troubleshooting` v0.5.0: hypothesis discipline (one command, one hypothesis, explicit confirm/refute), multi-layer evidence gathering at component boundaries, anti-thrashing mechanism (3+ refuted hypotheses → re-examine layer/fundamentals). Adapted from `systematic-debugging` for infrastructure domains.
- `root-cause-analysis` v0.5.0: backward tracing (5-step method from symptom to original trigger), trigger vs root cause distinction with concrete trace chain example, defense-in-depth validation at entry boundary and failure layer. Adapted from `root-cause-tracing` for infrastructure domains.
- `read-the-damn-docs` declared as hard dependency in `nori.json` and `AGENTS.md` — forces web-search for current official docs before acting on third-party infrastructure tools (CLIs, APIs, cloud services).
- `.cspell.json` extended with `NXDOMAIN`.

### 0.6.1 - 2026-07-20

- Nori registry packaging metadata: `.nori-version`, `profile.json`, `skills.json`, `docs.md` (comprehensive Noridoc), and 24 `skills/*/nori.json` files for publication readiness.
- Validators extended: `validate-schema.py` checks all packaging metadata files (existence, JSON syntax, required fields, semver, bidirectional `skills.json ↔ nori.json` cross-reference); `validate-content.py` checks `docs.md` Noridoc header.
- `.cspell.json` extended with `Noridoc`, `Cardoso`, `slashcommands`.
- Link validation fix: fictional/placeholder URLs (`.local` domains, bare hostnames, `.example.edu`, `tests/reports/`) filtered from link audit to eliminate permanent false positives.
- CI maintenance: `cspell-action` upgraded to v8, `markdownlint-cli2-action` upgraded to v24 with MD060 (table-column-style) disabled — aligns with AI-first document philosophy where compact tables save tokens.
- `.cspell.json` extended with `datatracker`.

### 0.6.0 - 2026-07-11

- 12 role-focused subagents added under `subagents/` aligned with the official Nori skillset format.
- Subagents: `incident-commander`, `diagnostic-operator`, `change-manager`, `rca-facilitator`, `observability-sre`, `security-operations-reviewer`, `cloud-platform-operator`, `kubernetes-operator`, `database-operator`, `network-edge-operator`, `release-cicd-operator`, `audit-evidence-collector`.
- Each subagent includes YAML frontmatter (`name`, `description`, `tools`, `model: inherit`), required references, primary skills, operating boundaries with `<required>` blocks, domain-specific procedures, decision rules, and output specifications (100-150 lines each).
- `nori.json` extended with `"subagents"` array registering all 12 subagents by `id`, `name`, and `description`.
- 20 slash commands mapped to subagents via `allowed-tools: Task(subagent_type:<name>)` in YAML frontmatter. `diagnostic-operator` serves as catch-all for domains without dedicated subagents (PKI, SSH, containers, message queues, DR, vendor escalation, ITSM, runbooks).
- Validation extended in `tests/validate-schema.py`: subagent array presence, required fields per entry (`id`, `name`, `description`), uniqueness enforcement, disk-to-manifest file registration check.
- Validation extended in `tests/validate-content.py`: frontmatter field completeness, `<required>` block presence, `risk-levels.md` safety model reference, internal cross-reference integrity, 60-line minimum anti-stub threshold, tool-set whitelist validation, `model: inherit` enforcement, and `allowed-tools` cross-validation between slash commands and registered subagents.
- `AGENTS.md` updated with subagents delegation table for agent discoverability.
- `README.md` updated with subagents summary table and tool assignments.
- `.cspell.json` extended with 20 domain-specific terms for spell-check coverage of subagent content.
- `.claude/` added to `.gitignore`.

### 0.5.1 - 2026-07-09

- Robust link-checking: scans all markdown files (141 URLs), `--json` flag for machine-readable output, GET fallback for servers that reject HEAD (NIST, Microsoft Learn, Netgate docs).
- Historical link health tracking: living issue with trend data (new this week, fixed this week, persistent), state embedded as hidden JSON for run-to-run comparison, auto-close when all links reachable, auto-reopen when broken links return.
- Level 1 deterministic link auto-fix: pattern-based URL correction for known link rot patterns (RFC Editor → datatracker.ietf.org). Suggestions posted in link-audit issue with `sed` one-liner for application.
- 13 RFC links corrected: `rfc-editor.org` URLs replaced with `datatracker.ietf.org/doc/html/rfcNNNN` after context verification confirmed identical RFC specifications.
- Link-audit strategy documented in `ROADMAP.md` with 3-level plan (deterministic → AI-assisted → automated PR) and cost/benefit matrix.
- Scheduled maintenance workflow hardened: inline Python heredoc replaced with `tests/link-audit-issue.py`, placeholder URL filtering, proper `gh` CLI issue management, 90-day artifact retention.
- New labels: `maintenance`, `links`.
- Documentation audit against Nori Skills standards: removed redundant `skill_id` from 10 skills (YAGNI), updated `CONTRIBUTING.md` with validation pipeline and AI-first conventions, updated `SECURITY.md` with automated scanning info.

### 0.5.0 - 2026-07-09

- Complete CI critical revision — replaced single monolithic workflow with 4 hardened, modular workflows.
- New `ci.yml`: 6 parallel jobs (package-validate, lint-hygiene, markdown-lint, spell-check, link-check, nori-schema) with permissions blocks, concurrency groups, pinned runner, hash-pinned actions, and timeouts.
- New `release.yml`: tag-triggered release with version consistency check between git tag and `nori.json`.
- New `security.yml`: CodeQL (Python) + ShellCheck on all bash scripts, weekly schedule.
- New `scheduled-maintenance.yml`: weekly link audit with auto-issue creation and monthly full validation.
- New validators: `tests/validate-schema.py` (nori.json structural integrity), `tests/validate-ci-workflows.sh` (CI quality enforcement).
- Markdownlint tuned for AI-first document conventions — rules that conflict with LLM token efficiency disabled, 48 genuine violations fixed across 35 files, rationale documented in `AGENTS.md`.
- Bug fixes: `set -uo pipefail` → `set -euo pipefail` in link validator, git tracked permissions on bash scripts (100644 → 100755), TBD placeholders replaced with real GitHub URLs, link validation rate-limiting and 429 retry.
- Configuration: `.markdownlint.json`, `.cspell.json`, `.github/dependabot.yml` (github-actions + pip monthly), `.github/link-audit-issue-template.md`.
- CI/Security/Release status badges added to `README.md`.
- Dependabot updates: `actions/checkout` v4.2.2→v7.0.0, `markdownlint-cli2-action` v19→v24, and `cspell-action` v6→v8.

### 0.4.4 - 2026-07-08

- Added YAML frontmatter with operational descriptions to all 20 slash commands.

### 0.4.3 - 2026-07-08

- Added populated examples for the 7 original core skills.
- Added related-reference sections to all original references and strengthened cross-reference validation.
- Added cloud operations template and operator slash commands for SSH, load balancers, monitoring stacks, web gateways, CI/CD, and ITSM updates.
- Fixed safety gaps: approval gates for automation/capacity operations, `pfctl -d` classification, Kubernetes destructive command examples, and token-in-shell-history warnings.
- Aligned Kubernetes/K3s and network risk modifiers, including `SENSITIVE_OUTPUT` and `RESOURCE_INTENSIVE`.
- Hardened network probe Python fallback with an OS-level timeout when available.
- Expanded project hygiene with additional `.gitignore` security patterns, CI link validation, Makefile clean target, and local pre-commit checks.

### 0.4.2 - 2026-07-08

- Populated 13 previously skeletal roadmap examples with realistic evidence sequences, interpretations, safe next actions, approval gates, and output records.
- Clarified `AGENTS.md` expanded-domain reference heading for v0.4.0/v0.4.1 coverage.
- Updated validation to detect skeletal example files and empty field-only example patterns.

### 0.4.1 - 2026-07-08

- Replaced generic roadmap skill bodies with domain-specific operational requirements.
- Added dedicated Kubernetes operations skill, reference, template, example, and `/k8s-triage` slash command.
- Added examples for all v0.4 roadmap domain skills.
- Removed duplicated root templates and standardized template ownership under `skills/<skill>/templates/`.
- Deepened ITSM/CMDB and disaster recovery drill references.
- Added related-reference sections across domain references.
- Expanded validation for examples, template ownership, Kubernetes coverage, and repeated required-block detection.

### 0.4.0 - 2026-07-08

#### Added

- Dedicated skills, references, and templates for all previous ROADMAP domains:
  - database operations
  - container runtime operations beyond Kubernetes control-plane checks
  - load balancers and reverse proxies
  - PKI and certificate lifecycle operations
  - CI/CD operations
  - monitoring stack operations
  - message queues
  - web servers and application gateways
  - SSH and privileged access management
  - ITSM/CMDB workflows
  - disaster recovery drills
  - vendor escalation management
  - audit and compliance evidence collection
- New slash commands: `/db-triage`, `/container-runtime-triage`, `/cert-check`, `/queue-triage`, `/dr-drill`, `/audit-evidence`, `/vendor-escalate`.
- Root templates for database incident, certificate renewal, DR drill, vendor escalation, and audit evidence records.

#### Changed

- `ROADMAP.md` now separates completed v0.4.0 coverage from future deep-dive improvements.
- `AGENTS.md` and `nori.json` now reference all new domain references.

### 0.3.4 - 2026-07-08

- Performed live external-link validation via web retrieval because the local container could not resolve external DNS for curl-based checks.
- Replaced direct-fetch-problematic external references with validated canonical or mirror URLs for pfSense packet capture, PowerShell cmdlet references, AD replication troubleshooting, systemd/journalctl/tcpdump manuals, and VMware ESXi troubleshooting.
- Added a live validation report documenting direct passes, alternate confirmations, unavailable local PowerShell parser, and residual caveats.
- Added project hygiene: `.gitignore`, `.gitattributes`, `Makefile`, pre-commit config, GitHub Actions validation, `CONTRIBUTING.md`, `SECURITY.md`, and this changelog.
- Added a canonical diagnostic order reference and aligned troubleshooting/incident wording to avoid competing diagnostic sequences.
- Added incident severity definitions and clarified that mitigation urgency does not override approval gates.
- Expanded root templates into guided artifacts and aligned `templates/change-plan.md` with the change-management skill.
- Required shared risk vocabulary across all skills.
- Added safety sections to DNS/DHCP, network, cloud, Linux, Windows, and related references.
- Improved cloud operations parity across AWS, Azure, and GCP, including provider-native active probes and example command records.
- Hardened helper scripts: Linux script now degrades on non-root/non-systemd hosts; network script avoids ambiguous `/dev/tcp` fallback when better tools are unavailable.
- Expanded validation from syntax-only checks to manifest integrity, required references, template substance, slash-command template references, risk vocabulary references, and optional link checks.
- Added skill metadata fields: version, last_updated, maintainer, and triggers.

### 0.3.2 - 2026-07-08

- Expanded skill-level templates.
- Added script help flags.
- Expanded external references.
- Added PowerShell validation helper.

### 0.3.1 - 2026-07-08

- Fixed Markdown tables and command-modifier consistency.
- Hardened narrow network probe input handling.
- Added cloud operations, SLO/SLI observability, RCA artifacts, risk taxonomy, slash commands, templates, and helper scripts.

### 0.2.1 - 2026-07-08

- Established the original nine-skill infrastructure operations package for
  diagnostics, incidents, change management, RCA, observability, automation
  safety, runbooks, and capacity and risk review.
- Registered the initial Linux, Windows Server, network, pfSense, DNS/DHCP,
  Active Directory, VMware, Kubernetes/K3s, storage/backup, command-execution,
  risk, and interpretation references.
