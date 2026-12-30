# ai-skills

**General-purpose specification, engineering, and ticket-delivery skills for AI coding agents.**

Plain Markdown `SKILL.md` playbooks — zero binaries, zero lock-in. Works with Claude Code, Antigravity, Codex, Cursor, or any coding agent that loads `SKILL.md` skills.

```mermaid
flowchart LR
  subgraph Spec["Plan & specify"]
    JT[jira-ticket]
    CR[check-reference]
    TB[ticket-briefing]
    WT[write-ticket]
  end
  subgraph Build["Build & verify"]
    TW[ticket-workflow]
    T[tests]
    D[diagnose]
    VC[verify-changes]
    R[rebase-onto-helper]
  end
  subgraph Ship["Review & communicate"]
    PR[pr-review]
    WS[writing-std]
  end
  Spec --> TW
  TW --> T & D & VC & R
  Build --> PR & WS
```

## Included skills

### Engineering discipline (universal — no Jira required)

| Skill | Purpose |
|---|---|
| [`tests`](skills/tests/SKILL.md) | Red-first TDD rules: prove the failure first, smallest change, two-edit mutation check, test each unit alone. |
| [`diagnose`](skills/diagnose/SKILL.md) | Root-cause debugging order: minimal failing command first, ranked hypotheses, one change at a time, regression test. |
| [`verify-changes`](skills/verify-changes/SKILL.md) | Smallest sufficient build/test check run once, reading actual build logs (Maven, Surefire, `cargo nextest`) instead of blindly trusting exit codes. |
| [`writing-std`](skills/writing-std/SKILL.md) | Plain-English technical writing standard and AI-tell removal rules for specs, PR descriptions, issue comments, architect questions, and docs. |
| [`rebase-onto-helper`](skills/rebase-onto-helper/SKILL.md) | Safe `git rebase --onto`, soft-reset recovery, and branch restacking without `--hard`. |
| [`pr-review`](skills/pr-review/SKILL.md) | Disciplined pull request reviews: spec check first, read full files at PR head, disprove findings before posting, rank real defects vs follow-ups. |
| [`check-reference`](skills/check-reference/SKILL.md) | Read architecture docs, ADRs, OpenAPI specs, and schemas directly from `origin/main` without touching local checkouts. |

### Specification & Jira delivery

| Skill | Purpose |
|---|---|
| [`ticket-workflow`](skills/ticket-workflow/SKILL.md) | 11-step subtask delivery loop: read the contract first, survey `origin/main`, sort subtasks by code dependencies, track progress and acceptance criteria in `WORK.md`, one branch/PR per subtask, verify, and hand over. |
| [`jira-ticket`](skills/jira-ticket/SKILL.md) | Fetch Jira XML exports and REST v3 JSON, inspect screenshot attachments, post threaded replies, link issues, and keep `WORK.md` current. |
| [`write-ticket`](skills/write-ticket/SKILL.md) | Write clear engineering specifications, stories, subtasks, and bug tickets with numbered Given/When/Then acceptance criteria, real numbers, and API examples. |
| [`ticket-briefing`](skills/ticket-briefing/SKILL.md) | Turn dense Jira stories into plain-language meeting briefings (`BRIEFING.md`): flow diagram, verified already-built table, blockers with `Why:` chains, and top 3 questions to raise aloud. |

## Install

### Claude Code (`~/.claude/skills`)

```sh
git clone https://github.com/st4s1k/ai-skills.git
cd ai-skills
for skill in skills/*; do
  ln -s "$(pwd)/$skill" "$HOME/.claude/skills/$(basename "$skill")"
done
```

### Generic / multi-agent (`~/.agents/skills`)

```sh
for skill in skills/*; do
  ln -s "$(pwd)/$skill" "$HOME/.agents/skills/$(basename "$skill")"
done
```

### Optional team config (`TEAM.md`)

```sh
cp TEAM.example.md skills/ticket-workflow/TEAM.md
```

Fill in `TEAM.md` with your Jira site, repos, statuses, reviewers, and dev tools (`TEAM.md` is gitignored so updates never overwrite your local config). For `jira-ticket`, export `JIRA_SITE`, `JIRA_EMAIL`, and `JIRA_TOKEN` in your shell.

## Companion UI plugins

If you use Claude Code and want optional UI mods (the `/ticketboard` TUI pane, `/handover` & `/settle` buttons, weekly usage line, or live skill-reload alerts), see **[claude-plugins](https://github.com/st4s1k/claude-plugins)**.

## License

[MIT](LICENSE)
