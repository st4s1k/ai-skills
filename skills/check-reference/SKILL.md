---
name: check-reference
description: 'Answer from reference repositories (architecture docs, ADRs, schemas, API contracts) at their latest origin/main, fetched first without touching local checkouts.'
allowed-tools: Bash(git *) Read
---

# Check reference repositories

Answers from reference repositories (listed in `TEAM.md` or provided by the user) must come from their latest
`origin/<default-branch>`, never from a potentially stale or dirty local working tree.

Never run `git pull`, `checkout`, `reset`, or `stash` inside a reference repository, and never read its working tree
files directly with `Read` or `cat`. Fetch only `origin/<default-branch>` and read directly from git objects:

```bash
# 1. Fetch latest default branch without modifying the working tree
git -C <repo> fetch origin <default-branch>
git -C <repo> rev-parse --short origin/<default-branch>

# 2. Browse directories
git -C <repo> ls-tree --name-only origin/<default-branch>[:<dir>]

# 3. Search across the repo
git -C <repo> grep -n -E '<pattern>' origin/<default-branch> [-- <path>...]

# 4. Read a file at that exact commit
git -C <repo> show origin/<default-branch>:<path>
```

Write what you report by the `writing-std` skill.

## 1. Fresh reads

- Fetch `origin/<default-branch>` before reading. If fetch fails (offline, permissions, moved remote), continue with
  what is locally cached and state the exact commit and fetch failure in your answer ("architecture fetch failed:
  offline; read `origin/main` at `abc1234`").
- Record the short SHA you read so every link you cite is pinned to that commit, never a moving branch name.

## 2. Find the right place

Reference repos vary in layout. List the root first before assuming paths. Typical locations:

- **Decision records:** `adr/`, `adrs/`, `decisions/`, `docs/adr/` (`0042-<title>.md`)
- **Domain/service docs:** per-domain folders holding context, data model, flows, event registry, quality attributes
- **HTTP contracts:** `api/*.yaml`, `openapi*.yaml` or `.json`
- **Event schemas:** JSON Schema, Avro, or Protobuf under `schemas/`, often beside a registry config and changelog

Two traps:

- **A doc set is not always complete.** If an event or field is missing from the producer's docs, grep across every
  reference repo — consumers often document fields the producer forgot to list.
- **Architecture docs give intent; schema repos give the wire contract.** They drift. Read both and say which one you
  read when they disagree.

## 3. Answer with the source

- Lead with the answer, then the evidence — each fact linked to its file and line at the exact commit SHA read.
- Name the commit once ("architecture `main` at `abc1234`, fetched just now").
- **Released or registered?** Do not take a ticket's word for it — verify the changelog and release pipeline on
  `origin/main`.
- **A service's own repo beats a copied spec on wire contracts.** Copies of OpenAPI specs in architecture repos go
  stale. Check the service repo for what it accepts today and flag any drift against the reference repo.
