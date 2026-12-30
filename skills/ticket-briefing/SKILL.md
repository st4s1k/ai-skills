---
name: ticket-briefing
description: 'Use for "explain this story", "what does this ticket do", "where do I start", refinement or planning prep. Writes a briefing of a hard-to-read Jira story in plain words for a meeting: what it does, why, the flow, three problems (Problem / Means / Ask), what exists, what blocks, what is left.'
argument-hint: '[KEY]'
allowed-tools: Bash(git *) Bash(gh *) Bash(grep *) Bash(find *) Bash(ls *) Read Write Edit
---

# Ticket briefing

Produce one file, `BRIEFING.md`, in the ticket's folder. Nothing else. The reader is a developer who may not know the
domain, has not read the architecture repo, and will use the file in a meeting where nobody else has seen it.

## 1. Gather, in this order

1. **The ticket.** Use the `jira-ticket` skill to fetch `$ARGUMENTS` and read its acceptance criteria twice. Note the
   date it was written.
2. **The nouns you cannot open.** List every component, table, column, event, and field the ticket names. Search the
   repo for each and sort into: *exists* · *exists under another name* · *does not exist*. Do this before reading
   implementation details; it shows what the ticket assumes versus what is real.
3. **The architecture** (`check-reference` skill): read the domain's service design, event registry, and data model at
   latest `origin/main`.
4. **The siblings.** Check sibling stories in the same epic and any open notes: which are built, stubbed, or blocked,
   and which acceptance criteria overlap.
5. **The tree as it is today.** Search for `TODO`, `UnsupportedOperationException`, or stub implementations. Check
   both sides: our client being built is not the same as the downstream service existing.
6. **Contradictions.** Compare this ticket against sibling tickets, ADRs, and the data model.

## 2. Write `BRIEFING.md`

Rules that are not optional:

- **Plain short words.** Define every domain term the first time it appears in a short glossary. Follow `writing-std`.
- **Nothing the reader cannot say out loud.** No bare file paths, working-note names, or "item 10". Inline what
  matters or cut it.
- **Three tenses, labelled, never mixed:** *what the code does today* · *the design that was rejected* (if any) · *what
  we are building*.
- **Diagrams for flows.** Show trigger at the top, durable state in brackets, a star on this story, synchronous hops
  marked, and ownership labels on anything owned by another team or not yet built.
- **"Already built" is this service only, verified in code.** Every row must come from files you opened in this repo,
  with the commit and date checked. Never guess another team's implementation state.
- **Where to start** names the entry point and existing hooks without prescribing a full design.
- **`## Say this` is what the meeting hears:** at most three real problems (a blocker, a false claim in the ticket, or
  an unanswered question), each three short lines:
  - `Problem:` what is wrong
  - `Means:` what happens if ignored, with one concrete example
  - `Ask:` who must answer
- **Backup sections after `## Say this`:** `## Already there`, `## Blockers`, `## Work left in this story` — one plain
  line per item, ranked by impact on estimate. A blocker is only what stops work until it exists or is decided;
  something we can stub or code around belongs as a note on its work item.
- **A `Why:` chain under every blocker or ticket discrepancy:** numbered short steps ending in a concrete consequence:
  ```markdown
  - Refund release endpoint — owner [PAY-104](…), Open. Blocks: shipping cancellation hold.
    Why:
    1. A payment is held when the gateway times out.
    2. The only way to release the hold is the release endpoint.
    3. That endpoint is not built yet.
    4. So a held order stays stuck — a $50 cancelled order is never refunded.
  ```
- **Every reference is a link** (tickets, ADRs, schemas, PRs) at every mention.
- **Blunt.** Open every finding with the conclusion as a flat fact ("This field is not built yet."), then the evidence.
- **Point at the spec, never paste it.** Keep `BRIEFING.md` under 220 lines.

## 3. Verify before handing over

- Re-run `git fetch` and `gh pr list --state all` right before finishing and re-check every "does not exist" row
  against open branches and PRs so you never claim something is unstarted when a PR opened hours ago.
- Check that no local note names or bare `.md` filenames leaked into `BRIEFING.md`.
- Every "built" or "not built" claim must trace to a search or file opened in this session.
- Read the summary aloud: if any term needs explaining, add it to the glossary or simplify the wording.

## Gotchas

- **A story that amends another story** often writes in present tense about code that has not merged yet. Check `main`,
  open branches, and parent subtask statuses before assuming a noun exists.
- **Check migrations before believing a guard is reachable.** "Fail when X is null" is dead work if the column is
  `NOT NULL`.
- **Empty Jira XML descriptions** happen on bulk-created subtasks and export bugs — check Jira REST v3 JSON before
  assuming which.
- **Shared event schemas** often live in a separate contracts repo; check whether a schema is already registered and
  released before assuming it is free to change.
