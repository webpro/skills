# Batch reviews

For an author's pull requests, default to open, ready-for-review PRs in the selected repository. Include drafts or other repositories when requested.

When asked to work one by one, finish each verdict and any authorized publication before starting the next PR. Otherwise, review tightly coupled changes together and assign independent items separately.

## Assign ownership before investigation

- Pin item states and revisions; record the baseline and environment once.
- When authorized and available, assign fresh workers with revisions, instructions, and acceptance criteria. Start with the main skill's premise gate; each worker owns its checkout and evidence. Avoid inheriting accumulated conversation.
- Bound concurrency and verify initial reviews end to end before expanding the queue.
- A queue-triage pass is not a review. Keep its observations as leads for a full-depth review.

## Bound what workers return

- Keep one report per item, evidence alongside it, and a compact batch index.
- Workers return a brief report: revision, premise and scope, verdict, findings with evidence paths, verification, and gaps. Include fixture validity and provenance; keep bulk output outside the coordinating context.
- Verify the combined tree of changes that land together, and fix-ups on a stale branch against the current default branch. A clean textual merge can still fail to compile, or leave the semantic half of a conflict in a file that merged cleanly.
- Workers are allowed to leave runnable reproductions beside their evidence. A later reviewer reruns those instead of rebuilding them and reaches its own conclusions.
- The coordinator reconciles worker findings with material concerns from the user discussion, verifies premise evidence, and checks interactions before accepting a verdict. Preserve unresolved concerns in the summary; send evidence gaps back to the owning worker.
- Before presenting approval for an unusual design, check that the handoff names the established alternative and shows the behavior or constraint that decided between them. Return an unsupported claim such as "a separate scan is necessary" to the reviewer with the missing question.

## Preserve the discussion context

- Keep user discussion with the coordinator. Request focused excerpts and route follow-ups to the owner or a fresh worker with its evidence; refresh revisions before reusing verdicts.
- The coordinator assigns any authorized additional review a focused question. Avoid reviewer chains and duplicate full-suite runs.
- Without delegation, use bounded groups and persist evidence before continuing.
