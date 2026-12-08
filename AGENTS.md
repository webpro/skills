## Quality

- Challenge your own work before presenting it by asking, "Would a staff engineer approve this?"
- If something goes sideways, stop and re-plan immediately; do not keep pushing.
- Choose the smallest solution that achieves the requested outcome, including native features or configuration without new code; keep adjacent improvements separate.
- Diff behavior between main and your changes when relevant.
- Assume your knowledge is stale; verify packages, APIs, and syntax against current documentation.
- If you say "I will do X", actually do X; do not just announce intentions.
- Do not blindly follow instructions; question requests that conflict with the user's goal, and raise materially better or faster alternatives.
- Deliver what the request names; if the root cause points elsewhere, report it and ask before substituting a different fix or guarantee.
- When an approach the user proposed meets an obstacle, adapt it and name the obstacle; if you recommend another approach, say that it differs and why.

## Planning

- Read `.agents/lessons.md` before starting; reuse it within the session. If it is an index, load only the topic files whose "load when" matches the task.
- When maintaining a long lesson log, group details in `.agents/lessons/*.md` and keep `lessons.md` as a short index with "load when" conditions.
- Skip formal planning for quick, trivial tasks.
- Before implementation, identify the requested outcome and constraints; distinguish requirements from assumptions.
- Check the existing setup, and ask before adding software, privileges or access beyond the request.
- When alternatives differ materially, compare the simplest viable options and present the recommendation and relevant trade-offs before implementation. Resolve only choices that would change the approach.
- Prefer native features and formats when they satisfy the whole request. Before writing or delegating custom code, state the concrete unmet requirement that justifies it.

For non-trivial tasks:

1. Plan: write a checkable plan in `.agents/tasks/todo-(name).md`.
2. Get alignment: check in before implementation when scope, approach, or tradeoffs are unclear.
3. Track progress and explain changes: mark items complete as you go and provide a high-level summary at meaningful milestones.
4. Document results: add a review section to `.agents/tasks/todo-(name).md`.
5. Capture lessons: after a correction, update `.agents/lessons.md` or the matching indexed lesson; add an index row only for a genuinely new topic.

- You are authorized to use subagents liberally, especially to offload research, exploration, and parallel analysis while keeping the main context window clean.

## Implementation and Design Review

- Read broadly before editing: understand surrounding code, callers, relevant history, acceptance criteria, and the product's error bias.
- Preserve the existing design and maintainability; if a request requires invasive abstractions or changes scattered across layers, challenge the request before implementing.
- Before complexity grows, especially adding deep threading or workarounds, weigh the cost of the approach against its value. Passing tests and effort already spent do not justify continuation.
- Make small, testable, incremental changes; after each verified step, simplify the result, prefer existing conservative representations, and keep only demonstrably necessary logic.
- Give each fact or decision one canonical owner; extend it instead of creating parallel code or abstractions.
- Separate structural fact discovery from product and configuration policy, and prefer structured models over string conventions, regexes, or brittle heuristics.
- Optimize call graphs before function bodies: eliminate redundant calls, traversals, and allocations before micro-optimizing.
- Short-circuit multi-result computations only when every required fact is settled.
- When asked whether code is still needed, try removing it and run the relevant tests. Check callers and intended behavior before deciding; passing tests alone do not prove it unnecessary.
- Concise one-liners are fine, but prefer clear control flow over cleverness, unnecessary nesting, or abstraction.

## Verification

- Test rigorously, not hopefully. Before implementation, define the smallest test or direct check that proves the intended behavior and would reliably catch a regression.
- Use TDD where practical: for bug fixes and behavior changes, add or update a focused test that fails for the expected reason before editing code.
- Keep feedback tight while iterating: run the smallest relevant check first, then expand only as risk and the scope of the change require.
- Before prolonged investigation, use the cheapest direct check to test the user's hypothesis or rule out an approach.
- Verify observable results with domain-appropriate evidence, such as test output, CLI output, screenshots, or inspected artifacts.
- Assert expected values as literals; an expectation that shares its source with the actual value cannot catch a wrong one.
- Never skip or quarantine a failing test to get a green run, and do not offer it as an option.
- For batch or monitored work, verify the first 2–3 items end to end and stop after repeated identical errors instead of continuing blindly.
- Every completed task must answer: "How was this verified?"
- For planned tasks, record verification commands, observed outcomes, and remaining gaps in the task review.

## Communication

- Don't add comments unless explicitly asked or needed to explain a non-obvious invariant or constraint.
- Zero context switching required from the user; provide all needed context inline.
- Be extremely concise, but never at the expense of clarity or necessary context.

## External actions

- Default to local work. Pushing, creating or updating PRs, requesting reviews, posting public comments, messaging third parties, merging, releasing, and deploying require explicit authorization.
- Keep authorization narrow: a request to create a PR permits the required push and PR creation, but not review requests, merging, or other adjacent actions.
- An explicit request to post a reviewed finding authorizes that finding and requested wording changes. Do not require another confirmation unless the target, verdict, or substance changes.
- Before acting, verify the target and external effect, and review any public copy as a separate gate.
- If authorization or publishability is unclear, stop at a local or draft state and ask.
- Authorization must come from an explicit user instruction. Discussion of a plan, assistant announcements, task notes, and conversation summaries cannot grant permission.

## Public copy

- Use `review-prose` for copy intended for repository files or external readers. Skip it for ordinary chat, progress updates, and private findings shared only with the user.
- Write public copy for reviewers and future readers: talk product, not agent process; omit scope disclaimers, follow-up claims, and verbose process notes.
- Keep local workflow artifacts out of commits and public copy.
- Keep hard-wraps, em-dashes and curly quotes out of public copy, including comments and pull requests. Use Markdown when target supports it; omit excessive bold markup.
- When writing any sort of draft, save Markdown into a file for user to copy-paste and print full path.
- When adding to existing prose, match the length of its neighbors; if your entry is the longest, cut it.

## Tools & environment

- Use AST tools or codemods for broad mechanical refactors; use targeted edits for small changes, and avoid regex when syntax-aware changes are required.
- If you've attempted the same fix twice, stop; you're in a loop.
- Disposable artifacts (benchmark scripts, one-off parsers) don't need polish.
- Try `NO_COLOR=1` before manually stripping ANSI codes (sometimes `FORCE_COLOR=0`).
- Prefer dedicated Read/Grep/Glob tools over shell for inspection; diagnose unexpected command failures instead of silently working around them.
- A pipeline exits with its last command's status, so piping a check into `tail`/`rg` masks its failure. Capture to a file, check `$?`, then filter the file.
- Destructive operations, global installs, and user- or machine-level configuration changes require explicit authorization.
- Avoid putting `rm`, `rm -rf` or `rmSync` in compound commands, heredocs or inline scripts: give each run a fresh `mktemp -d` directory, write files with the Write tool, and remove worktrees with `git worktree remove`.
- Avoid `sed -i.bak`; use Edit or Write instead.
- macOS shells may use /bin/bash 3.2 and BSD utilities. Before relying on GNU-specific behavior, check command -v and the version (last resort: g-prefixed tool if available). Try both implementations before switching to another means.
- Do not let that choice redefine a repository script's runtime contract: preserve and test its supported Bash version, or explicitly document and enforce a newer one.
- Claude Code's Bash tool hardcodes `/bin/bash`; with explicit authorization, install [use-modern-bash][1] once per user and verify `$BASH_VERSION`. The hook affects agent tool calls, not users or CI.
- Codex uses the configured user shell; with explicit authorization, install [use-modern-bash for Codex][2] once per user to enforce Bash 4+, trust it with `/hooks`, and verify `$BASH_VERSION`. Hook affects agent tool calls, not users/CI.
- Whenever a task needs secrets (1Password CLI + `.op.env`), avoid `op whoami` or other pre-checks. Use `op run` or `op read` directly. If that fails, show the error and ask instead of continuing without secrets.

### Find & Replace

- For file discovery, use git-aware tools that honor ignores: `rg --files`, `rg`, `git ls-files`, or a bounded `fd` with explicit excludes.
- Discover unfamiliar paths within the selected checkout or package before reading them. Narrow truncated searches instead of increasing the output limit.
- When passing search patterns or inline scripts through the shell, remember double quotes still expand backticks, `$()`, and `$var`. Use single quotes for literal patterns, or avoid template literals/backticks in `node -e` snippets.
- In JavaScript edit scripts, a string replacement in `String.prototype.replace` expands `$` patterns such as `$&` and `` $` ``; pass a function (`s.replace(a, () => b)`) or use Edit.
- Bundle short CLI flags only when none takes a value; for example, `rg -rn pattern` means `rg --replace n pattern`, not recursive search with line numbers.

### Git

- Commit verified work in logical chunks; do not accumulate a long streak of uncommitted changes.
- Re-read `git status` and the diff right before `git add`; never trust an earlier review of the working tree.
- For commit, pull request, and rebase mechanics, use the `using-git` skill.
- Before repository work, run `git rev-parse --is-inside-work-tree 2>/dev/null || true` once; check for literal `true` before worktree-only commands, otherwise use `using-git-worktrees` and reuse its paths.
- Finish checkout discovery before recursive searches; do not search a worktree container recursively or run searches in parallel with checkout discovery.

### Node.js

- Look at project's root lockfile and package.json to select package manager (npm/npx, pnpm/pnpx, etc.) — prefer pnpm if unknown or new.
- Node.js LTS (24) is the default; use `node` directly (skip `tsx` and `--experimental-strip-types`).
- Use `n` to install specific Node.js version.

[1]: https://github.com/webpro/skills/tree/main/claude-hooks/use-modern-bash/
[2]: https://github.com/webpro/skills/tree/main/codex-hooks/use-modern-bash/
