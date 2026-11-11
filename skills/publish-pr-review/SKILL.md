---
name: publish-pr-review
description: Draft or publish a completed pull request review with inline findings, or carry out its closure recommendation. Use when asked to draft a response or comment after a PR review, prepare review findings for posting, post or submit a review, or close a pull request after review. Do not use to conduct the review itself.
---

# Draft or publish PR review

Draft or publish the verdict and findings of a completed review from this conversation, or carry out its authorized closure recommendation. Use its evidence when composing the public copy; do not conduct another review or add findings.

## Review draft format

Save the Markdown draft with the repository, PR number and reviewed head SHA. Label these four parts in the draft and when showing it for confirmation. Only the body and inline comment text are public copy.

| Part | What to show |
| --- | --- |
| Event | `APPROVE`, `REQUEST_CHANGES` or `COMMENT`. |
| Greeting | The first name and its source (profile or commit), or the fallback login and where you checked. On a follow-up, write `follow-up`. |
| Body | The exact review body, including its opening. |
| Inline | Each comment's `path:line` or `path:start-end`, diff side and exact text. Write `none` when there are no inline comments. |

## Public copy

Write to the pull request author as a colleague discussing the change. Use the completed review and the PR conversation to decide what needs saying.

- Open our first review or comment on a PR by thanking the contributor by first name. Check their profile, then their commits if needed. Use `@login` if neither gives a first name.
- Reuse approved wording verbatim, including when moving a finding inline. Limit edits to the opening greeting, paths and links for the PR UI, and priority labels as described below.
- On follow-ups, acknowledge the revisions and continue the discussion. Keep appreciation brief, proportionate, specific when the evidence supports it, and don't use contributor's name repeatedly.
- Use the body to explain what is ready or what still needs attention. A short paragraph usually suffices; leave detailed evidence in the inline comments and let the GitHub event carry the formal verdict.
- An approval carries a body: one or two sentences on what the change delivers.
- Preserve each finding's impact, evidence, and certainty. Explain the condition that causes the problem, its effect, and the needed outcome in the order that makes the concern easiest to follow.
- Omit formal priority or severity labels such as `[P1]` unless explicitly requested or already used in that PR.
- Make requests courteous and concrete: explain the result needed and give the author room to choose a fix. Keep blockers distinct from optional suggestions.
- Omit command logs, test ledgers, tool names, local paths, and review-process narration.

Pass the assembled body and comments through `review-prose` when available. It owns factual fidelity, wording, and active house style; this skill owns review-specific communication and placement. Check that the body and inline comments work together without repeating the same explanation.

## Place the findings

- Anchor each actionable finding to the changed line it concerns. Keep one concern per inline thread.
- When no changed line can honestly anchor a finding, put it in the body with its file and line rather than anchoring it to an adjacent line.

## Before publishing

1. Confirm the user explicitly authorized the action. Publishing a review, closing the PR, changing code, applying labels, requesting reviewers and merging each require their own authorization.
2. Compare the PR head with the reviewed SHA. If it moved, return the PR for re-review. For a merged PR, check each finding against the merge commit and drop findings the merge resolved.
3. Read the existing reviews, threads and PR comments, including those from other people and earlier revisions. Omit findings already covered. Tell the user which findings you dropped before posting. If you dropped every proposed finding, skip publication.
4. If the review depends on an unresolved maintainer decision, return it to triage.
5. An explicit request to post findings the user has reviewed covers those findings and any requested wording changes. Ask again only if the target, verdict or substance changes. For other reviews and closures, show the exact copy and inline locations for confirmation before posting.

## Submit

1. On an open PR, submit one review with the verdict and inline findings. Use `APPROVE` when ready, `REQUEST_CHANGES` for a blocker, or `COMMENT` otherwise. On a merged PR, post surviving findings in one authorized conversation comment. For an authorized closure, post one comment explaining the reasons and close the PR.
2. Verify the published text, head or merge commit, any inline locations and, for a closure, the closed state. Record the review or comment link in the draft. If submission returned no link, check the PR before retrying.
3. When the request fails or is refused, stop and report the error. Do not publish the copy through another channel, such as a pull request comment, without asking.
4. Report a direct link, and nothing else.

## GitHub review API

Prepare `review.json` with the reviewed SHA for `commit_id` and the submission `event`. When confirmation is needed, show the event, body, inline text and locations from that file alongside the greeting source.

```json
{
  "commit_id": "PINNED_HEAD_SHA",
  "event": "REQUEST_CHANGES",
  "body": "REVIEW_BODY",
  "comments": [
    { "path": "src/parse.js", "line": 42, "side": "RIGHT", "body": "FINDING_1" },
    { "path": "src/parse.js", "start_line": 55, "start_side": "RIGHT", "line": 58, "side": "RIGHT", "body": "FINDING_2" }
  ]
}
```

Before showing the draft, use `gh api --paginate repos/OWNER/REPO/pulls/NUMBER/files` to check each anchor against its file's `patch`. Use `RIGHT` for added or context lines and `LEFT` for deletions. Keep both ends of a range in one hunk. One invalid anchor can cause GitHub to reject the whole review.

Immediately before posting, check `gh pr view NUMBER --repo OWNER/REPO --json state,headRefOid,mergeCommit`. If the PR is open and its head matches `commit_id`, submit the authorized review. If it merged, follow the merge check above.

```sh
gh api --method POST repos/OWNER/REPO/pulls/NUMBER/reviews --input review.json
```

Verify inline text and locations with `gh api --paginate repos/OWNER/REPO/pulls/NUMBER/comments`, filtering by the returned review ID. The review-specific comments endpoint can omit `line` and `side`.
