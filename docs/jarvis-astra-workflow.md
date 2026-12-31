# Jarvis–Astra workflow

Jarvis manages delivery under Jude's selected execution route. Astra provides high-value judgment and independent review. Implementation ownership depends on the applicable route. The [canonical orchestration policy](../settings/agent-orchestration.md#owner-selected-jarvis-execution-route) governs selection, authorization and recovery.

## Roles

| Role | Responsibility | Deliverable |
| --- | --- | --- |
| Jarvis | Coordinate, inspect, verify, integrate and manage authorized delivery | Durable plan, actual diff, evidence and verified outcome |
| Selected implementation executor | Implement, test and correct assigned work under the approved route | Exact candidate and reproducible evidence |
| Astra High | Substantial planning, difficult diagnosis and required independent review | Bounded decision or exact-candidate GO/NO-GO |

Apply the existing owner-selected model and execution route. Direct Jarvis implementation requires an applicable direct-work selection or explicit exception. Reuse accepted plans and reserve Astra for decisions and required independent reviews. Apply existing contract, scope, permission and CI rules. Approval to review a PR does not authorize implementation, merge or deployment.

## Handoff

1. Jarvis investigates inexpensive facts and narrows the specific decision Astra should answer. Include immutable repo/branch/head, relevant files, observed symptom, constraints, acceptance criteria and a clear stop condition.
2. Astra supplies the recommended approach, evidence, why alternatives lose, risks and the minimum test plan. Jarvis reads the answer; do not repeatedly ask Astra to reimplement or rerun the same work.
3. The designated executor applies the decision incrementally and tests the actual user workflow with realistic fixtures. Jarvis inspects the result and verifies evidence. Retain mature reference gates and check side effects before retrying.
4. Keep commits, PR description, reproducible benchmarks/log summaries, evidence manifest, and current remaining work available to the next executor. Screenshot files/traces belong outside the product Git tree unless expressly requested. Review the actual diffs rather than treating a text report as proof.
5. If an allowance is exhausted, preserve the workspace, branch, changes, evidence and unresolved work. Resume only through an applicable authorized route. Direct Jarvis execution requires existing authorization for that scope. Never purchase credits or silently change models. Send Jude concise linked progress and report physical-device or permission limitations honestly.

## Concrete lesson from Pocket DAW

The rewrite's initial synthetic tests missed a real 20–25s edit freeze. An Astra High review profiled a realistic project with MIDI clip metadata and identified catastrophic regex backtracking. A bounded scan and removal of redundant parses reduced measured mobile-emulated resize latency from 22.5 seconds to 112ms median; a failing-before/passing-after regression and complete suite verified the patch. Jarvis integrated the patch, ran the checks again and published the corrected preview (not the original production app).

A second long-running Astra UI job and separate architecture review encountered the shared Codex limit. Their partial code, screenshots and tests remained usable. The lesson is not to avoid Astra entirely: use it where its reasoning changed the outcome, checkpoint the decision and transfer execution early. For large tasks, isolate branches so work can continue without losing or overwriting a tested fix.

## Applicable repositories

Use this overlay in product repositories and [Agent Workspace](https://github.com/judigot/agent-workspace) whenever Jude selects the Jarvis route. Agent Workspace's PR shells and existing trusted execution workflows remain the record of authority; this guide does not grant new permissions. For billing and usage availability, consult the current official documentation rather than assuming a static model allowance.
