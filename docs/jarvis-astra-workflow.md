# Jarvis–Astra workflow

Jude's preference, clarified December 23, 2026: use the strongest model selectively for its judgment; let Jarvis carry out the work when its own authorized environment is capable. No permanent runtime or model fallback is implied. The canonical rule is [agent orchestration](../settings/agent-orchestration.md#owner-selected-jarvis-execution-route).

## Roles

| Role | Task | Deliverable |
| --- | --- | --- |
| Jarvis | Orchestrate, inspect repo, draft spec/PR shell, implement, test, Git, publish, verify and report | Small commits, durable PR contract, checks and outcome |
| Astra, explicitly selected | Original architecture, hard root-cause diagnosis or independent high-value review | Short decision/report with evidence, unresolved risks and acceptance checks |
| Other approved workers | Only if needed for separately authorized bounded work | Isolated code/test evidence; no unapproved provider or billing changes |

Astra is not the default executor for a long implementation, visual inventory or CI loop. Jarvis asks for model choice before starting a **separate** model job, while direct work under the selected Jarvis route continues autonomously. Apply the existing contract, scope, permission and CI rules. Do not confuse user approval to review a PR with permission to implement, merge, or deploy it.

## Handoff

1. Jarvis investigates inexpensive facts and narrows the specific decision Astra should answer. Include immutable repo/branch/head, relevant files, observed symptom, constraints, acceptance criteria and a clear stop condition.
2. Astra supplies the recommended approach, evidence, why alternatives lose, risks and the minimum test plan. Jarvis reads the answer; do not repeatedly ask Astra to reimplement or rerun the same work.
3. Jarvis applies the decision, works incrementally and tests the actual user workflow with realistic fixtures. Retain mature reference gates. Check side effects before retrying.
4. Keep commits, PR description, reproducible benchmarks/log summaries, evidence manifest, and current remaining work available to the next executor. Screenshot files/traces belong outside the product Git tree unless expressly requested. Review the actual diffs rather than treating a text report as proof.
5. If the Codex allowance runs out, preserve the existing workspace/branch, review uncommitted changes and failed tests, and resume only missing work using Jarvis if that route is already authorized. Never purchase credits, change model or resume an expensive worker just because quota is low. Send Jude concise linked progress and report remaining physical-device or permission limitations honestly.

## Concrete lesson from Pocket DAW

The rewrite's initial synthetic tests missed a real 20–25s edit freeze. An Astra High review profiled a realistic project with MIDI clip metadata and identified catastrophic regex backtracking. A bounded scan and removal of redundant parses reduced measured mobile-emulated resize latency from 22.5 seconds to 112ms median; a failing-before/passing-after regression and complete suite verified the patch. Jarvis integrated the patch, ran the checks again and published the corrected preview (not the original production app).

A second long-running Astra UI job and separate architecture review encountered the shared Codex limit. Their partial code, screenshots and tests remained usable. The lesson is not to avoid Astra entirely: use it where its reasoning changed the outcome, checkpoint the decision and transfer execution early. For large tasks, isolate branches so work can continue without losing or overwriting a tested fix.

## Applicable repositories

Use this overlay in product repositories and [Agent Workspace](https://github.com/judigot/agent-workspace) whenever Jude selects the Jarvis route. Agent Workspace's PR shells and existing trusted execution workflows remain the record of authority; this guide does not grant new permissions. For billing and usage availability, consult the current official documentation rather than assuming a static model allowance.
