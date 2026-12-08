---
name: triage-issues
description: >-
  Investigate bug reports and review pull requests, including re-reviews and batches.
  Validate the premise, reproduce defects, and assess product fit before recommending fixes or approval.
  Use when given a bug report, issue, or error report to investigate, or a pull request to review or re-review.
---

# Investigate issues and review pull requests

For a queue of issues or PRs, also read [Batch reviews](references/batch-reviews.md).

## Reuse context and evidence

- Pin the base and head, using a stacked PR's actual base; save the metadata, discussion and diff once and work from those files.
- Check workspace `.agents/reviews/` for prior reviews of the same PR or code; reuse their findings and test results only when the tested code and setup still match.
- Cite a link only after opening it; store the source and the claim it supports with the evidence.

## Establish the premise first

Read the report, discussion, and original fixtures. Before judging the implementation or proposing fixes, establish what fails, for whom, and why it violates the intended contract. State this and the evidence limits in the first substantive update and the verdict; if unproven, withhold endorsement.

- For issues, RFCs, and pull requests, first establish the practical need and whether solving it justifies the added complexity. If that is not shown, ask for a representative use case or recommend declining before assessing the solution.
- For bugs, reproduce the failure on a pinned baseline and rule out correct-by-design behavior. For features, establish intended behavior and product fit.
- If discussions or guidance conflict with the project's implementation or API, agree on the intended behavior with the maintainer before judging the change against it.
- Type-check or run fixtures with the relevant compiler, runtime, or format checker, including files outside the test's assertions. Repair invalid inputs minimally, keeping original and corrected evidence distinct.
- Use required settings, defaults, and an ordinary supported case as controls to separate an opt-in edge case from a general failure.
- When a representative fixture establishes the defect and scope, do not request a project link or flag its absence.
- Create a minimal reproduction when none exists, and label synthetic cases; proving behavior or finding matching syntax elsewhere does not establish prevalence or project impact.

For StackBlitz: `pnpx stackblitz-zip https://stackblitz.com/edit/{name} {filename}.zip`.

## Assess the solution

- Trace failing inputs or changed behavior through callers. Use docs, tests, and history to find the owning layer. Read the whole PR diff and check co-author trailers. Scrutinize and flag core logic written by a weak model.
- Flag unusual mechanisms, duplicated work or state, misplaced logic, bypassed extension points, and shared code changed for one caller, even when tests pass. For each material departure, trace the same input through the closest existing path. Cite a call site or run a case showing where it suffices or falls short.
- Compare complete results for identical valid inputs on pinned base and head. Cover the original acceptance cases and edge cases, and confirm the new path ran. Verify reviewer claims and compare proposed fixes with base on the same and adjacent inputs, including any newly excluded.
- Separate regressions, incomplete intended behavior, and inherited limitations. Before recommending broader scope, explain the affected workflow and consequence.
- If a PR has no check runs, run its checks locally on the head.
- For JavaScript or TypeScript performance concerns, use the optimize-javascript skill's measurement guidance when available.

## Reach a verdict

- Require fixes for confirmed duplication or misplaced core logic. Favor the established path when it suffices. Recommend declining changes whose costs outweigh their benefits. For an unresolved trade-off, tell the user which option you recommend, why, and what would change your mind.
- Weigh a change's size, performance impact, coupling and connascence, against what it fixes. If it is out of proportion, assess what an efficient solution looks like, and relay back the diff. A recommendation to close the PR is not out of order.
- Approve only with a verified premise, product fit, justified design, correct behavior, and relevant passing checks. Rank defects, design findings, and test gaps by user impact, putting material design concerns ahead of test refinements. Give each finding's severity, trigger, consequence, location, and evidence.
- Raise structural fixes in the first round and require them before merge. Defer helper and style choices until the structure is settled. If a contribution stalls, offer a maintainer fix-up on the author's branch.
- On re-review, refresh revisions, reuse valid checks, and limit new edge-case requests. Record each prior material concern, including the user's, as open, resolved with evidence, or deferred by the user. Explain downgrades.
- For a duplicate, recommend closure with a pointer to the preferred PR. For a superseded PR, cite the landed replacement commit before recommending closure.
- Save reports, evidence, and bulk logs under the workspace `.agents/reviews/` by issue or PR id and date. Check that the path is unused each round. Report conclusions and verification limits.
