---
name: pr-review
description: 'Review a pull request thoroughly: read the ticket and full files at PR head, verify every finding before posting, assess blast radius, post actionable inline comments, and triage what CI cannot.'
allowed-tools: Bash(gh *) Bash(git *) Read Grep Glob
---

# Pull request review

Review one pull request at a time. The goal is to catch real defects, spec mismatches, and operational risks — never
style nitpicks that linters already own.

## Core principles

- **Advise, never stall.** Findings must be clear, verified facts with sources linked so the author can act quickly or
  push back if you are wrong. Never post unverified suspicions as facts.
- **Check PR state before posting.** Re-check `gh pr view <n> --json state,headRefOid` right before posting comments;
  never post stale findings on a merged PR or an outdated head commit.
- **Read full files, not just diff hunks.** Most real bugs live in how the diff interacts with surrounding code,
  callers, transactions, retries, and migrations.

## 1. Check gates and fetch context

```bash
gh pr view <n> --json number,title,state,baseRefName,headRefName,headRefOid,body,reviews,comments
gh pr checks <n>
gh pr diff <n>
```

Check:
- Is the PR still `OPEN` and not a draft?
- Are required CI checks green or failing (and why)?
- Does it stack on another open PR? If so, review only the delta this PR owns.

## 2. Spec check — ticket and contracts first

- Read the linked ticket (`jira-ticket` skill) and acceptance criteria before judging the code.
- Read relevant ADRs, OpenAPI specs, and event schemas (`check-reference` skill) at latest `origin/main`.
- Build a quick mental (or `WORK.md`) **Ticket vs PR** check: verify every acceptance criterion against code at the PR
  head, not the diff alone.

## 3. Code and blast-radius check

Read every touched file in full at the PR head (and key callers/consumers):

- **Correctness & edge cases:** nulls, empty collections, retries, idempotency, partial failures, crash points,
  concurrency, timezone/rounding.
- **Contract & compatibility:** backwards compatibility for rolling deploys (expand → migrate → contract), schema
  registry rules, API error responses.
- **Tests:** do the new tests actually fail if the production fix is removed? Are mocked boundaries testing real
  behavior or just implementation shape (`tests` skill)?
- **Blast radius:** what breaks if this change is wrong, and is it a one-way door (migration, deleted field) or a
  two-way door (easy revert)?

## 4. Disprove each finding before posting

For every candidate finding:
1. Try to prove yourself wrong by reading callers, config, framework defaults, and existing tests.
2. Check existing PR comments and resolved threads so you do not repeat settled decisions.
3. Drop nitpicks, speculative "what ifs", and anything outside the PR's blast radius.

## 5. Write and post actionable comments

Follow `writing-std` for every comment:
- Lead with the conclusion in one blunt sentence: what happens now and what is expected.
- Include one concrete example (inputs, states, or numbers) and link the spec/ADR/file line.
- Keep each inline comment focused on one problem. Never name AI tools or attribution in PR comments.
- Rank the summary triage clearly:
  - **Must fix / wrong:** business rule missed, data corruption, crash bug, broken contract, unproven AC.
  - **Questions / follow-ups:** ambiguities or non-blocking improvements.

## 6. Re-review rounds

On a follow-up push:
- Check `git diff <old-head>..<new-head>` and re-read every open thread you posted.
- Resolve threads that are genuinely fixed; edit or withdraw any comment you got wrong; reply concisely where a fix is
  still incomplete.
