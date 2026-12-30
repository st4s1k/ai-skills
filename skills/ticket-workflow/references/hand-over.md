## 11. Hand over

*Stage the work for the user, open and keep true the PR and Jira texts, and report what is left ranked by what is wrong.*

- **Never commit or push new work without the user's word.** The user optimises imports, reviews, and pushes.
  Soft-reset the branch and say what is staged. Only push when told to. Standing exception: rebasing a dependent branch
  whose commit is unchanged (§7).
- **Run the `writing-std` self-check on every Jira comment, PR body, and GitHub reply before posting.** Never name AI
  tools or sessions (Claude, Claude Code, Antigravity, `Co-Authored-By`) in any Jira comment, ticket, PR description, or
  GitHub reply.
- **The stack pass, bottom PR first.** For each PR in the stack:
  1. Soft-reset: check out the branch, `git reset --soft <base>`. The base is `origin/main` for the bottom PR,
     otherwise the parent branch. The whole change is now staged. If `origin/main` moved past the branch's merge
     base, rebase first: a soft reset onto a newer main stages a revert of main's new commits.
  2. The user optimises imports and formats in the IDE. Then check the staged code against the team's code-style rules
     (main and test rules), fix only what is new, and restage. Read every staged file in full against the rules before
     handing the branch over for the IDE pass and again after it.
  3. Compare with the pushed head: `git diff --cached <pushed head>`. No difference: `git reset --soft <pushed head>`;
     no commit, no push, CI does not rerun. Different: commit with the same subject,
     `git push --force-with-lease=<branch>:<pushed head>`, update the description's "Tests:" line, post a push note;
     if the hash changed, `git rebase --onto <new> <old> <next branch>`.
  4. Next branch: its base is now the branch just finished.
  **A stack stops at the first staged subtask.** Hand the lower one over staged and draft the next subtask in the
  ticket folder (`draft-<KEY>/`, with a README saying where each file goes), not in the repo tree. Never bypass git
  hooks (`core.hooksPath`, `--no-verify`).
  **Build and test the draft before calling it done**, in a throwaway clone in the scratchpad
  (`git clone --local --no-checkout`, fetch `origin/main` and the lower subtask's stash, apply the stash then the
  draft). Remember that a local clone's `origin` points to the folder it was cloned from: set `origin` back to the
  remote URL before pushing from a clone.
- **After the user's import/format pass, re-check every non-code file the change touches** before committing: a
  formatter can break templates and config files (`TEAM.md` lists the render or lint command for each kind).
- **Opening the PR, when told to.** Commit subject **and** PR title are both
  `[<subtask key>] <Jira title>` — the subtask's Jira summary with its `[BE]`/`[FE]` prefix dropped.
  **A follow-up PR on the same subtask gets its own short title:** `[<subtask key>] <what this PR does>`, so two PRs
  into one service never carry the same title.
  No AI attribution anywhere in the commit or the PR.
  Then:
  ```bash
  git push -u origin feature/<KEY>
  gh pr create --base <parent branch or main> --head feature/<KEY> --title "[<KEY>] <Jira title>" --body-file <file>
  ```
  `--base` is the parent branch whenever this is stacked on an open PR, never `main`.
  **A stacked PR gets no test run where pipelines trigger only on PRs into `main`** (`TEAM.md` says whether yours do).
  Until its base merges and it targets `main`, state the local check in the Tests line:
  "Tests: no CI run while stacked on #<n>; it runs once this PR targets `main`. Locally on `<sha>`: `<TestClass>` 7/7."
  **Nothing merges into a branch other than `main`.** Merge one PR at a time from the bottom of the stack up, then
  rebase and retarget the next PR onto `main`.
- **A PR that removes or renames a method can break PRs merged just before it without a git conflict.** Before merging,
  rebase on latest `main`, compile everything including tests, and state in the description which methods it removes.
- **A merge to `main` may deploy automatically to dev** (`TEAM.md` says how your pipeline deploys). Never write
  "deploy after X" when merges deploy automatically; use a short heads-up line for any cross-service flow blocker.
- **A story's text that differs from what was built gets a Jira comment, not an edit.** The story belongs to its
  author; update only subtasks you own. Put agreed differences in the status comment's "Differs from the ticket"
  section.
- **The story gets one status comment, always in the same shape, kept up to date.** Post it once the first PR of
  the story is open, then edit that same comment in place after each change (`jira-ticket` §4b); never add a second
  one. Write it from [JIRA-UPDATE-TEMPLATE.md](JIRA-UPDATE-TEMPLATE.md) to `JIRA-COMMENT.md` in the story folder.
  Sections in order: Summary, Pull requests (table), Differs from the ticket, Not changed, Waiting on, For QA.
  Omit empty optional sections; always keep "For QA" (saying "No" with the reason when nothing can be tested).
  Keep the comment id in `WORK.md`.
  **PR links come from `gh pr view <n> --json url -q .url`, never typed from memory.**
  **QA steps use only tools QA can reach** (`TEAM.md` lists them: HTTP API, database console, message topics). Never
  include GitHub links, commits, or CI runs in `For QA`. Every request body, query, and expected value must be
  complete and verified against code (and run once in dev when reachable).
- **Subtasks close as their PRs merge; the story goes to Ready to Test with the comment for QA.** Move merged subtasks
  to the closed status (`jira-ticket` §4c; `TEAM.md` names the status), with a short closing comment. Once the last PR
  merges and deploys to dev, move the story to QA's pickup status with the `For QA` section up to date (or close it
  when `For QA` says "No").
- **Delete merged local branches in the same step.** `git fetch -p`, confirm `git cherry -v main <branch>` prints only
  `-` lines and no worktree holds it, then `git branch -D <branch>` and report its old sha.
- **Every push to an open PR gets a PR comment: what changed and why.** Name the commit, then one numbered line per
  change led by the problem it fixes, then what was run.
- **A follow-up PR on a merged subtask opens with why it exists.** Name the earlier PR and what was decided after it.
- **Keep the PR description true after every push.**
  - Update numbered items, remove stale "still open" / "merge X first" notes when dependencies merge, and keep the
    `Tests:` list pointing at the current head (`Class.method` mapped to ACs, plus the CI run link).
  - Keep the description minimal, blunt, and scannable (`writing-std`). Put per-commit timings/measurements in a closed
    `<details>` block or one updated "Measurements" comment rather than cluttering the body.
  - Link every decision to its source (Slack thread, Jira comment, ADR) — never a bare name and date.
- Update `WORK.md`: tick what is done, move what is left, record decisions with their source links.
- **Triage what is left, do not just list it.** Separate real blockers/defects (missed business rule, ADR conflict,
  unproven AC) from follow-ups so hand-over stays clear.

### The sweep: comments and descriptions, GitHub and Jira, every time something moves

Run this sweep unasked whenever work resumes, a PR opens/pushes/merges, a review lands, a blocker moves, or before
reporting a PR as ready:

**GitHub (every open or recently merged PR of the story):**
1. **Others' comments.** Read inline threads, reviews, and comments via `gh pr view <n> --comments` and GraphQL
   `reviewThreads`. Reply in each thread with what changed (or why not), and resolve fixed threads (`resolveReviewThread`).
   Keep open any thread waiting on a decision or follow-up ticket.
2. **Our own replies and push notes.** Re-check claims against HEAD; edit stale unanswered notes in place (`gh api`)
   or add a short correction reply if already answered.
3. **The description.** Keep `Tests:`, numbered items, dependency links, and decision links current (`gh pr edit <n> --body-file <file>`).

**Jira (the story and every subtask, fetched fresh via `jira-ticket`):**
1. **Status and assignee.** Check every open-PR ticket is in Pending / Code Review and every merged subtask is Closed.
2. **Others' comments** (QA, PO, architect). Reply in-thread (`parentId`, `jira-ticket` §4b) after verifying every claim.
3. **The status comment.** Update PR table states, `Waiting on`, `When`, and `For QA` in place. Mark "In dev" only once
   the deploy run on `main` succeeded (`gh run list --branch main --workflow <name>`).
4. **Our other comments.** Edit stale comments in place unless someone already reacted to them (then add a short reply).
5. **Descriptions.** Keep subtasks we wrote in step with code (`jira-ticket` §4d); put differences against someone
   else's story in the status comment's `Differs from the ticket`.
6. **QA reads one message: the status comment's `For QA`.** Add follow-up QA scenarios there rather than scattering
   steps across multiple comments.

Record the sweep in `WORK.md` (when, what changed, comment ids) and report one line per PR and ticket.

### When someone asks how much work something is

Never quote a number before these checks:
1. Split into subtask-sized pieces per repo.
2. Compare each piece with a similar completed Jira subtask (`timeoriginalestimate`, `timespent`).
3. Read what consumers do today in their repos.
4. Prefer recent actuals over rough guesses, and note both human-scale and agent-assisted time when useful.
5. Size every option, including "do nothing", from today's code.
6. Put the breakdown in `<THING>-ESTIMATE.md` (pieces, comparisons, risks, recommendation).

### After a correction or a review round: learn, in the same turn

Every accepted correction or review comment gets checked for a general rule. If it would bite again, record the rule
and its reason in the skill that owns it:

| The lesson is about | Skill |
|---|---|
| main or test code rules | the team's code-style skill |
| running checks, reading build output | `verify-changes` |
| delivering a ticket: branches, hand-over, commits, PRs | `ticket-workflow` |
| the team's own facts: repos, people, statuses, dev tools | `TEAM.md` |
| messages to people: architect, Slack, Jira comments | `writing-std` |
| ticket text | `write-ticket` |

Tell the user which skill changed and why so they can veto it.
