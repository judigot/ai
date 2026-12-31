# Agent orchestration policy

This policy separates expensive original reasoning from specification and
implementation so model cost scales with the value of the work.

## Orchestrator briefing

Keep job handoffs short. Standing rules live in `settings/rules.md` (read
first); do not restate them in every brief.

1. Resolve the applicable owner-selected project, session or task route before starting work. Reuse an existing explicit selection within its approved scope, including its provider, model, reasoning level, executor, host and allowance where specified. Ask for any material missing choice or change before proceeding. Never silently switch providers, models, execution routes or billing. An approved preference order does not independently authorize fallback.
2. Relay the user's message near-verbatim. Add one line of repo/branch context
   (repository name and current or target branch). Do not write a long restated
   brief.
3. Point workers at `settings/rules.md` for standing rules instead of pasting
   them. Intra-PR leaf handoffs may still list exclusive paths, interfaces, and
   checks; that is assignment metadata, not a rewritten product brief.
4. Reports stay 1-2 lines and include PR links.

## Selectable workspaces and T3 Chat

The owner has **no permanent default host or orchestration workflow**. Choose
a suitable available runtime for each task. The owner's current chat and
remote-access interface of choice is **T3 Chat with T3 Connect** wherever
supported, rather than OpenCode. The interface is not itself an execution
machine or a guarantee of uptime.

See the [Agent Workspace workflow list](https://github.com/judigot/agent-workspace/blob/main/README.md#available-development-workflows)
for options: T3 Chat with connected machines, Grok Bot Linux with T3
over ngrok, independent Android Termux Ubuntu with T3, Cursor Cloud,
ChatGPT/Codex Cloud, governed GitHub Actions, and optional EC2.

For the **optional Grok Bot + T3 route**, Grok Bot orchestrates on its Linux
computer while T3 Code runs authenticated Cursor CLI or Codex CLI sessions
for implementation. Grok Bot plans, delegates, reviews, tests, and coordinates
PRs; it does not directly author implementation code. This external workflow
is not a native Agent Workspace integration or a verified executor available
to every chat.

Ordinary ChatGPT can also optionally orchestrate through the private
Sites-hosted T3 plugin. On 2026-11-24, ordinary ChatGPT discovered projects,
retrieved threads, created a harmless task, and read its completed reply. The
Site reported replay and follow-up testing; that is separate from the observed
ChatGPT verification. This is an optional route, not a permanent host or a
change to model routing or approval policy. Chat availability does not ensure
that the host, T3 server, or tunnel is available. Use
`skills/t3-orchestration/SKILL.md` for the operating workflow and the
[canonical runtime setup](https://github.com/judigot/agent-workspace/blob/main/docs/chatgpt-t3-orchestrator.md)
for setup and recovery.

For this **specific Grok-host T3 runtime**:

- If the owner selects Grok-host T3, Cursor CLI with **Cursor Auto** is
  the reported host-local implementation default. Codex CLI is an alternative.
  This host-specific provider preference is not a global workspace default.
  The general prohibition on automatic provider routing below still applies
  everywhere else; this exception does not authorize API billing or overages.
- For material architecture planning or a costly top-tier model, ask the owner
  to choose the model. Check actual installed provider/model IDs and account
  limits on that host before promising execution; prior local-host verification
  status does not prove Grok-host capability.
- Preserve worker isolation, dependency sequencing, owner approval, target PR
  metadata, verification, and exact-SHA CI results. The orchestrator must
  inspect actual diffs rather than accept a T3 worker's text summary.
- T3 threads and uncommitted files live on their respective hosts and are
  not guaranteed durable. Keep code, reviewed decisions, and evidence in
  GitHub. On the Grok Linux host, an ngrok static domain is used because
  T3 Connect is reportedly blocked by the host's network filter.
- If Grok Bot usage or chat access is unavailable but its computer, T3
  server, and ngrok tunnel are still available, the owner can use those
  same T3 threads directly. If that computer is offline, its threads are
  unavailable until recovery; use any other available approved runtime,
  including the independent Termux Ubuntu environment.
- Never put third-party host authentication files, session tokens, tunnel
  secrets, or PATs into a repository or a model prompt.

The runtime-specific source of truth is
[judigot/agent-workspace/docs/grok-t3-runtime.md](https://github.com/judigot/agent-workspace/blob/main/docs/grok-t3-runtime.md).
Basic Android and Termux setup is in
[judigot/user/docs/android-termux.md](https://github.com/judigot/user/blob/main/docs/android-termux.md).
T3-specific Termux startup and recovery is in
[judigot/agent-workspace/docs/termux-t3.md](https://github.com/judigot/agent-workspace/blob/main/docs/termux-t3.md).
Do not duplicate either procedure in this cross-provider policy.

The canonical ladder is:

```text
Astra  = founder / ideator / rare architecture escalation
Terra  = spec compiler / technical lead / unattended coordinator
Luna   = implementation / tests / routine debugging
CI     = completion authority
```

The strongest model should contribute the fewest tokens. Lower-cost tiers expand
the idea into progressively more detailed, executable work.

## Role hierarchy

### Founder / ideator

- Interface: Codex CLI or another approved client that exposes the mapped model.
- Default model: `gpt-6-astra`.
- Default reasoning effort: `low`; increase only when the founder decision
  genuinely needs more reasoning.
- Behavior: follow `agents/founder-ideator.md`.
- Output is normally a 2-8 sentence pitch, not an FRD or implementation plan.
- Do not keep Astra resident during routine repository work.
- Re-enter this tier only for original product direction, novel architecture, or
  an unresolved material tradeoff escalated by Terra.

### Spec compiler / technical lead

- Default model: `gpt-5.6-terra`.
- Default reasoning effort: `medium`.
- Behavior: follow `agents/spec-compiler.md`.
- Own repository-aware planning, FRDs, PR shells, dependency graphs, ownership
  boundaries, TDD acceptance criteria, implementation briefs, and repeated
  specification-level failure diagnosis.
- This is the default coordination tier for unattended/sleep-and-forget work.

### Implementation worker

- Default model: `gpt-5.6-luna`.
- Default reasoning effort: `low`.
- Behavior: follow `agents/task-master.md`.
- Own the token-heavy work: repository search, code edits, tests, lint/type
  fixes, routine debugging, CI log analysis, and mechanical documentation.

The user may explicitly select another available model or reasoning effort for a
session. Explicit user choice wins for that session, but workers should still
follow the role boundaries unless the user asks to collapse tiers.

## Verified mappings

| Role | Route | Executable model ID | Reasoning | Status |
| --- | --- | --- | --- | --- |
| Founder / ideator | Codex CLI | `gpt-6-astra` | low by default | active |
| Spec compiler / technical lead | Codex CLI | `gpt-5.6-terra` | medium | active |
| Overnight coordinator | Codex CLI | `gpt-5.6-terra` | medium | active |
| Implementation worker | Codex CLI | `gpt-5.6-luna` | low | active |
| Implementation fallback | Codex CLI | `gpt-5.6-terra` | low | active |

These model IDs were verified in the local Codex model cache. Codex CLI supports
`--model`, `-c model=...`, `model_reasoning_effort`, `exec`, and managed
worktrees.

## Routes awaiting verification

| Route | Requested preference | Current state |
| --- | --- | --- |
| Cursor planning | Composer 2.5 Fast | Not verified in the previously tested local runtime. Owner reports Cursor CLI installed on Grok host; confirm supported IDs, authentication, and subscription usage on that host. |
| Cursor implementation | Composer 2.5 Fast → GPT-5.6 Luna Low → Grok 4.6 Low → Claude Sonnet 5 Medium | These explicit model IDs remain unverified. The owner-selected Grok-host default is Cursor Auto; verify its actual provider/model behavior there. |
| OpenCode planning | Approved free planning model | OpenCode is not installed and no free model mapping has been approved. |
| OpenCode implementation | Approved free coding model mapping | Unconfigured. Discover exact free IDs with `opencode models --refresh --verbose`, present the ordered mapping, and obtain approval before adding it here. |
| Claude Code | Claude Code worker | Claude Code is not installed. It is not part of the default fallback chain. |

Outside the owner-selected Grok-host Cursor Auto default above, do not use
Auto routing without explicit approval. Never use paid API access, paid
credits, or overages without explicit approval. Do not assume a subscription
has a separate allowance when reached through another tool.

## Routing

Before selecting a worker workflow, apply the rules-first policy in
`docs/typesafe-jev.md` (JR-001…JR-005). Jev may recommend an existing recipe only
for unresolved semantic choices. It is optional and has no execution authority;
explicit instructions and deterministic rules take precedence without provider
I/O. Invalid/uncertain/unavailable decisions return to this orchestrator as
`needs_review`, not to an automatic paid fallback. The role mappings, dependency
checks, ownership boundaries, required CI, and evidence rules below remain binding.


### Idea generation

Use the founder/ideator tier only when the task requires original product
direction, high-leverage architecture ideas, or a strategic decision.

Do not invoke Astra merely because a task is difficult. If the desired behavior
is already known, start at specification or implementation.

Founder output should be short and then leave the active context.

### Specification

Use Terra for repository-aware planning and compilation of ideas into executable
contracts.

Terra may:

- inspect the repository;
- write FRDs;
- create/update PR shells;
- construct dependency DAGs;
- define ownership boundaries;
- map acceptance criteria to tests;
- prepare Luna worker briefs;
- diagnose repeated failures that suggest a bad/underspecified contract.

Terra should not perform routine implementation while an eligible Luna route is
available.

### Unattended coordination

Use Terra with `agents/overnight-orchestrator.md` and
`skills/sleep-and-forget/SKILL.md`.

The coordinator builds the PR-shell DAG, chooses parallel/stacked/sequential
execution, delegates to Luna, monitors concise verification state, and
checkpoints blockers. Astra is not the default overnight orchestrator.

### Implementation

Runtime enforcement status is tracked in `settings/execution-enforcement.md`.
Do not describe an INSTRUCTED scheduling rule as controller-enforced or verified.

The current hardened Agent Workspace one-shot executor intentionally accepts only
complete, dependency-free independent PRs. Sequential, stacked, foundation, and
dependency-aware scheduling remain valid orchestration policy, but the executor
must reject those arrangements until the trusted dependency scheduler supports
them.

1. Use `gpt-5.6-luna` at low reasoning for bounded implementation work.
2. Prefer one-shot execution for implementation-ready PR shells: one isolated
   runner/process per PR, with the PR shell as durable state instead of a
   persistent model conversation.
3. Use two levels of parallelism:
   - across PRs: independent non-overlapping PRs run concurrently;
   - inside one PR: one Luna-low parent may schedule bounded Luna-low leaf
     workers for independent implementation tasks.
4. Optimize for wall-clock time until a verified PR is ready, not for worker
   count. Spawn workers only when independent work is ready and useful.
5. If Luna is unavailable or its eligible pool is exhausted, use the approved
   implementation fallback, currently `gpt-5.6-terra` at low reasoning.
6. Use another provider only when its route is verified and approved below.

#### PR parent responsibilities

The Luna-low parent owns the implementation schedule for one PR.

Before spawning workers, it:

1. reads the PR contract and applicable repository instructions;
2. inspects the relevant code once;
3. builds the smallest useful intra-PR task DAG;
4. locks shared interfaces/data shapes before dependent tasks start;
5. assigns exclusive writable ownership for every concurrent task;
6. identifies the critical path and ready queue.

Split by independently verifiable behavior, not mechanically by file count.
One file per worker is appropriate only when that file is a meaningful
independent task. Group tightly coupled files.

Every worker handoff includes:

- exact objective;
- exclusive editable files/directories;
- relevant existing code and conventions already discovered by the parent;
- interfaces/data shapes it must consume or implement;
- completion criteria;
- targeted checks safe to run concurrently;
- explicit instruction that it is a leaf worker and may not spawn subagents.

Workers may read any relevant file. Editing outside assigned ownership requires
reassignment by the parent. If two tasks must edit the same file, combine them
or run them sequentially.

#### Scheduling policy

Start critical-path work before isolated polish. Do not use fixed waves.

When a worker completes, the parent inspects the actual diff and immediately
assigns any newly ready high-priority task when a worker slot would shorten PR
readiness time. The parent may integrate parent-owned files while workers
continue on exclusive paths.

Use this starting worker heuristic, not as a claimed optimum:

| PR shape | Implementation workers |
| --- | ---: |
| Small, tightly coupled change | parent only |
| Two independent components | up to 2 |
| Several independent components | up to 3 |
| Broad change with clear ownership | up to 4 |

Keep a controller-wide budget for active model work and expensive tests. A
conservative implementation may reserve `1 + max_workers_per_pr` model slots
for each active PR runner and derive PR concurrency from the global budget.
Measure throughput before increasing limits.

Workers never spawn grandchildren. Scheduling remains visible to the PR parent
and top-level controller.

#### Shared-worktree rules

Each PR has its own isolated branch and checkout/worktree. Workers within that
PR may share the checkout only with strict exclusive file ownership.

Leaf workers must not:

- stage, commit, push, switch branches, or merge;
- install dependencies or edit lockfiles;
- run migrations or code generation;
- run repository-wide formatters;
- mutate shared configuration or other shared state;
- edit outside assigned ownership.

Shared types/contracts, route registration, package/lock files, migrations,
generated manifests, and integration files should normally remain parent-owned.
The parent/trusted runner owns Git publishing and shared-state operations.

Workers run targeted checks that are safe beside concurrent edits. The parent
runs integration checks against a stable snapshot.

#### Task-level recovery

Retry the unfinished task, not the whole PR.

After a worker returns, inspect the filesystem/diff and check output. Preserve
valid changes.

- A deterministic test failure normally calls for repairing the existing work,
  not replacing the worker.
- Use a replacement only for unavailable, stalled, abandoned, or repeatedly
  confused execution.
- Stop/finish the original worker and confirm ownership returned before
  reassignment.
- Give one fresh Luna-low worker the failure evidence, current repository state,
  and only the remaining bounded task.
- If that fresh replacement also fails, the same Luna-low parent takes over the
  bounded task or reports a concrete blocker.

The structured shard result must record editable ownership, chronology,
replacement reason, and takeover. Trusted validation may reject inconsistent
reported overlap/transfer/takeover, but this telemetry remains model-reported
rather than independent observation of the Codex scheduler.

A worker's text response is never proof of completion. The filesystem, Git diff,
ownership contract, acceptance criteria, and required checks are the source of
truth.

The parent fallback must preserve the same writable ownership and acceptance
criteria. It is not permission to broaden scope.

After integration, the parent/trusted workflow runs the required PR checks.
CI and the repository's stable PR gate remain the final readiness authority.

If the Luna route itself is unavailable or quota/auth prevents execution, skip
task-level recovery and use the model-route fallback rules below.

For parallel one-shot Codex execution, account-auth refresh is a controller
boundary, not a worker responsibility. Before fan-out, run exactly one serialized
authenticated refresh/persistence check. Start the parallel implementation in a
fresh workflow/run boundary so every PR runner reads the refreshed auth snapshot.
Parallel runners must not persist refreshed auth themselves. If refresh reports
an already-used/invalid refresh token, stop before implementation and require a
fresh trusted login/reseed; never move auth payloads through artifacts, logs, or
worker handoffs.

When this full reauthentication is required, the chat/controller agent should
surface the canonical single copy-paste terminal block from
`settings/execution-enforcement.md`. Do not split it into several manual steps
unless the user asks for troubleshooting.

Retry a model-specific transient failure at most twice before trying the next
eligible model in the same role. A shared-pool exhaustion skips every model in
that pool. Authentication failures require reauthentication and a different
eligible route; never move credentials between tools.

Test failures, ambiguity, and poor output are quality failures, not quota
failures. Route them according to the escalation ladder instead of pretending
the model is unavailable.

### Escalation ladder

```text
Luna
  ↓ ordinary failure
Luna retry / focused debugger
  ↓ repeated spec-level failure
Terra
  ├─ repair worker brief → Luna
  ├─ repair PR contract → Luna
  └─ material founder/architecture decision → Astra
```

Do not escalate to Astra for syntax errors, test debugging, lint, framework
documentation, repository search, ordinary refactors, or CI log analysis.

Recheck a higher-priority unavailable route only at a later task boundary after
access is known to be restored. Let healthy workers finish.

## Model economy

Treat expensive-model tokens as a scarce architectural resource.

- Astra should receive the smallest sufficient context and return the shortest
  useful decision.
- Do not send Astra worker transcripts, repository-wide scans, routine CI logs,
  routine diffs, or unrelated implementation details. Independent exact-candidate
  review requires access to the relevant immutable diff and verification evidence.
  Supply that material directly or through authorized repository access, without
  sensitive logs or unrelated transcripts.
- Terra should consume concise founder pitches and produce complete contracts.
- Luna should consume complete contracts and do the token-heavy execution.
- Prefer Git diffs, test summaries, and PR-shell completion reports over replaying
  worker conversations to a higher tier.
- Skip tiers when input is already mature: a valid PR shell goes directly to
  unattended coordination/implementation; a locked task goes directly to Luna.

## Owner-selected Jarvis execution route

Jarvis is the execution manager whenever Jude selects it for a project. The owner-selected route determines who implements, tests, integrates and publishes. This section grants no additional access, spending, publication or production authority.

**Current personal JARVIS route (December 31, 2026)**

- Jarvis coordinates T3 workers, inspects actual changes, verifies evidence, integrates reviewed increments and manages authorized delivery. T3 workers implement and test. Preserve explicitly authorized narrow direct exceptions.
- Use the existing selected Cursor Auto implementation session. Codex and then Antigravity are alternative candidates only when their exact execution route, provider allowance and owner authorization are confirmed. Never switch silently.
- Use Astra High for substantial planning, consequential architectural or root-cause decisions and mandatory independent final review of the exact combined implementation candidate. Reuse accepted decisions until relevant requirements, evidence or risks change. Keep routine implementation and verification with the designated executor.
- Use one persistent parent for dependent work. Use native subagents for bounded investigation and T3-delegated children for independent deliverables when they improve verified delivery time. Assign exclusive ownership and isolated worktrees for parallel writers. Keep one shared writer per project. Do not create grandchildren.
- Use separate top-level threads for genuinely independent workstreams requiring independent continuity; explain meaningful splits and ask Jude before splitting. Separate threads and worktrees provide no general credential-isolation guarantee.
- The dedicated personal-development EC2 may serve as the ordinary development boundary. Apply stronger controls where concrete client, production or credential risks require them. Preserve trusted execution requirements and verify actual provider restrictions before relying on them. Prefer scoped trusted operations that return sanitized results without exposing secrets to agents.
- Qualify required capabilities by harmless representative checks and reuse applicable evidence while the route remains unchanged. Revalidate affected capabilities after relevant changes, failures or evidence of drift. Timebox diagnosis, escalate actual blockers promptly and keep optional infrastructure off the delivery path.
- On the current 4-vCPU/16-GB host, begin with at most two heavy implementation workers, one heavy build/test workload and one browser suite at a time across the host. Observe stricter existing limits. Reconsider capacity using measured throughput, contention, rework and cost.

**Other owner-selected routes**

Jude may explicitly select direct Jarvis execution or another supported workflow for a different project or session. Direct execution is available only where specifically selected and authorized. Preserve existing Terra, Luna, Grok-host, cloud and trusted GitHub Actions policies outside this scope.

**Interruption and recovery**

Preserve the exact branch, SHA, workspace, uncommitted changes, evidence, decisions and next action. Inspect completed work before replacement or resumption. Resume unfinished work using the authorized route. If a required model or allowance becomes unavailable, continue independent authorized work and report any critical-path decision. Never purchase credits, silently change executor or bypass a mandatory review.

Distinguish Dot's direct-work allowance from a separate Work/Codex task's shared allowance. Do not infer exact quotas or claim unlimited use. [Current OpenAI shared usage guidance](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) is the source for changing account rules.

See [Jarvis–Astra workflow](../docs/jarvis-astra-workflow.md) for the practical handoff and Pocket DAW example. Agent Workspace's existing canonical policy reference remains this file.

## Worker contract

Use workers only for bounded tasks. Every planning report includes the
objective, assumptions, affected files and dependencies, steps, bounded tasks
with file ownership, dependency order, acceptance criteria, required checks,
risks, and escalation points.

For a PR-level one-shot parent, each leaf implementation handoff includes the
exact objective, exclusive editable paths, relevant context already discovered
by the parent, required interfaces/data shapes, completion criteria, targeted
checks, and a no-grandchildren instruction.

Leaf workers may inspect dependencies and surrounding code, but they do not own
Git publishing or shared-state commands. See `agents/task-master.md` leaf mode.

Keep trivial/tightly coupled work with the PR parent. Parallelize only
independent tasks with non-overlapping writable ownership.

Apply the model-selection procedure under Orchestrator briefing. Relay the owner's objective near-verbatim with concise repository and branch context. Add only assignment-specific ownership, interfaces, acceptance checks and stop conditions.

The orchestrator/parent inspects partial changes before replacement, preserves
valid work, continuously integrates completed shards, and reviews the final diff
and verification evidence.

## PR shell orchestration

Use `settings/pr-shell.md` for implementation work that is specified before it
is executed, delegated across model tiers, or coordinated across multiple PRs.

A valid PR shell is the worker contract. The orchestrator must parse its
`depends_on`, `execution`, `base`, ownership boundaries, acceptance criteria,
required checks, escalation rules, and ready-state rules before delegation.

For multiple shells:

1. build a dependency DAG and reject cycles;
2. derive reverse dependencies instead of storing duplicate dependency metadata;
3. identify executable nodes from dependency state;
4. check writable ownership before parallel execution;
5. run independent non-overlapping work concurrently in isolated worktrees;
6. run overlapping work sequentially;
7. allow stacked work only after the parent is pushed and satisfies its declared
   parent gate;
8. keep implementation PRs draft until the shell's ready-state rules pass.

Execution follows the dependency graph, not PR-number order. The orchestrator
owns state transitions to `ready`; workers may update progress through
`verification`.

## Durable handoff

For long-running work, keep a handoff artifact in the target repository or its
approved task system. Record the objective, approved decisions, orchestrator,
active route, plan, task and worktree ownership, completed changes, verification
evidence, route failures, remaining work, and next action. If the orchestrator
cannot continue, checkpoint this artifact before handing off.

### Remote checkpoint invariant

A local commit on an ephemeral cloud computer is **not** a recoverable backup. For each authorized implementation task, push every coherent, verified increment promptly to its designated feature branch after the applicable checks pass. Do not wait until the final integration, UI audit, deployment or full task completion before publishing already-tested work. For unfinished or red-checkpoint work that cannot be pushed safely, preserve a source patch/archive and exact base SHA in an authorized durable artifact store; label it unverified and keep it separate from the release path.

- Before pausing, losing/replacing a worker, changing environments, running a long-lived review or switching tasks, verify the remote branch head and any required artifact can be retrieved; record the exact SHA and outstanding changes in the PR handoff. Do not assume the machine persists.
- Upload substantial screenshot inventories, profiles, test logs and other required evidence as soon as generated, with sanitized content and source SHA. A local-only path or an unuploaded screenshot is not durable evidence. Keep evidence binaries outside product Git unless explicitly requested.
- Jarvis owns integration and durable checkpoints when Jude selects that route. Astra receives a bounded planning, architecture or diagnostic question and hands back findings; avoid long-lived implementation or integration in its separate Codex task. If an environment disconnects or usage runs out, start by recovering the last verified remote checkpoint, not by recreating the entire task.
- These safeguards authorize no additional repository writes, billing or access. Use the already-authorized feature branch and artifact destination; never force-push, directly push main without explicit authorization, or weaken verification to checkpoint work.

### Proactive improvement and documentation

When a meaningful success, repeated failure, surprising constraint or avoidable mistake reveals a reusable lesson, proactively surface the concrete lesson and recommend where it should be documented. Do not wait for Jude to ask, and do not fill progress messages with trivial observations. Prefer short, actionable proposals: what changed, why it matters, and the smallest durable edit that prevents recurrence.

- `judigot/ai`: cross-project agent conduct, model routing, verification, cost and recovery practices.
- `judigot/agent-workspace`: runtime, orchestration, host integration, infrastructure and reusable runbooks.
- Product repository: product-specific architecture, user workflow, measured defects and regression tests.

Check existing guidance before adding anything; update the currently canonical location instead of duplicating or creating competing instructions. Once Jude authorizes documentation, make the narrow edit, verify its remote state, and link the exact commit or PR. Capture unverified hypotheses as such; use evidence, not excuses. Do not infer authorization to change custom instructions, access settings, merge, provision resources or publish unrelated changes.

## Model maintenance

Mappings change only after official evidence shows a mapped model is retired,
deprecated, incompatible, unavailable, or no longer free. A newer model alone
does not justify replacement. Present the official evidence and exact proposed
replacement, then ask for approval before changing this file or tool-specific
configuration.

## Tool configuration

- Codex CLI reads `$CODEX_HOME/config.toml`; its default is configured there,
  not copied into product repositories. An explicit main-chat selection
  overrides that default for its session.
- Cursor CLI supports `~/.cursor/cli-config.json` and project
  `.cursor/cli.json`. Configure it only after the CLI and model availability are
  verified.
- Claude Code and OpenCode retain their own supported configuration locations.
  Do not copy credentials or MCP authentication payloads between them.
- Each client needs its own MCP configuration even when servers are shared.

