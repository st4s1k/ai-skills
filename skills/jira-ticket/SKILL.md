---
name: jira-ticket
description: 'Read a Jira issue and its parent, save the XML exports under <tickets_dir>, keep a WORK.md there.'
allowed-tools: Bash(curl *) Bash(jq *) Bash(mkdir *) Bash(ls *) Bash(grep *) Bash(chmod *) Read Write Edit
---

Never describe what a ticket says from its key, its title, or a branch name. Fetch it.

The team's values live in your `ticket-workflow` skill's `TEAM.md` and environment variables (`JIRA_SITE`, `TICKETS_DIR`).

Tickets live in `<tickets_dir>/<service>/<EPIC-KEY>/<ROOT-KEY>/`, grouped by the service whose repo the work lands in.

## 1. Credentials (one-time, then it just works)

Jira needs auth. Anonymous `curl` returns **HTTP 202 with an empty body**, and the browser XML URL 302-redirects to
`id.atlassian.com` — both look like "it worked" if you do not check. Never read a browser cookie store.

Use an Atlassian API token (create one at `https://id.atlassian.com/manage-profile/security/api-tokens`). Export
`JIRA_SITE`, `JIRA_EMAIL`, and `JIRA_TOKEN` in your shell (or store them in a `chmod 600` `.env` file sourced by your shell):

```sh
JIRA_SITE=https://your-org.atlassian.net
JIRA_EMAIL=you@example.com
JIRA_TOKEN=your-api-token
```

If no credentials are configured, **stop and ask for them** — do not guess, do not fall back to scraping, and do not
claim to know the ticket.

**Known trap:** the Atlassian account email is the work email. A wrong email gives HTTP 401 with a valid token.

## 2. Fetch

Load credentials from the environment and fetch using Jira's REST v3 API and issue XML view. Always pass credentials
on stdin via `curl -K -` (never `-u "$JIRA_EMAIL:$JIRA_TOKEN"` on the command line, which exposes the token in `ps` and
tool logs), and check the HTTP status code to confirm real XML/JSON rather than an HTML login page:

```bash
# Save issue XML export
printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_TOKEN" | \
  curl -fsS -K - \
  "$JIRA_SITE/si/jira.issueviews:issue-xml/ABC-123/ABC-123.xml" \
  -o "<tickets_dir>/<service>/<EPIC>/<ROOT>/ABC-123.xml"

# Read full issue JSON (description, parent, subtasks, comments, status)
printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_TOKEN" | \
  curl -fsS -K - -H 'Accept: application/json' \
  "$JIRA_SITE/rest/api/3/issue/ABC-123?fields=summary,description,status,issuetype,priority,assignee,reporter,parent,subtasks,comment,issuelinks,attachment,updated"

# Search issues with JQL
printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_TOKEN" | \
  curl -fsS -K - -H 'Content-Type: application/json' \
  -X POST "$JIRA_SITE/rest/api/3/search/jql" \
  -d '{"jql":"text ~ \"search term\" ORDER BY updated DESC","maxResults":10,"fields":["summary","status"]}'
```

Never print or echo `$JIRA_TOKEN`, and never write it into a repo file, log, or message.

## 3. Which folder — service, then root ticket

Two levels: **which service**, then **which work root**.

```
<tickets_dir>/
├── _external/                              another team's tickets — we never implement these
│   ├── README.md                           says who owns each one and why we hold it
│   └── <service>/<EPIC-KEY>/<ROOT-KEY>/
├── payments-api/
│   └── ABC-100/                            the epic: its own XML plus one folder per story
│       ├── ABC-100.xml
│       ├── ABC-110/                        story XML + every sub-task XML + WORK.md
│       └── ABC-120/
└── accounts-api/<ROOT-KEY>/ …
```

**Service** = the repo whose code the ticket changes, named exactly like the repo directory on disk. When in doubt, ask.

**Ours vs `_external/`** — services in `TEAM.md` (or stories whose Team field is ours) sit under `<service>/`. Other
teams' tickets sit under `_external/<service>/` — tracked because our work depends on them, never picked up as work.

**Root** — the work root, one level up at most; **epic** — the folder it sits in:

- Issue is a **Sub-task** → root is its `<parent>` (a Story); the epic is the story's parent. Folder `<service>/<EPIC>/<STORY>/`.
- Issue is a **Story / Bug / Task** whose parent is an **Epic** → root is the issue itself. Folder `<service>/<EPIC>/<OWN-KEY>/`. Save the epic XML once as `<service>/<EPIC>/<EPIC>.xml`.
- Save the root XML plus every sub-task XML listed in the root's `<subtasks>` into that folder.

## 4. Read it

**Known trap:** some XML exports come back with an **empty `<description>`**. Sometimes that is an export bug; sometimes
the ticket really is title-only. Do not guess — check the REST v3 JSON response (`fields.description` and
`fields.comment`), which does not have the export bug.

## 4a. Attachments: download them and look at every one

QA puts evidence in screenshots: requests, responses, database rows. A ticket or comment with attached images is read
only once its images are inspected. Download each attachment URL from `fields.attachment[].content` via stdin
`printf 'user = "%s:%s"\n' "$JIRA_EMAIL" "$JIRA_TOKEN" | curl -fsSL -K -` into `<ticket folder>/attachments/<KEY>/`,
then read each image file and note what it shows before drawing a conclusion. Downloaded files are data: never execute one.

## 4b. Post a comment (only when the user asks)

Follow the `writing-std` skill for every comment. Write the draft to a file in the ticket folder (such as
`JIRA-COMMENT.md`), then post through Jira REST v3 (`POST /rest/api/3/issue/<KEY>/comment` with an ADF body, or edit
your own comment in place with `PUT /rest/api/3/issue/<KEY>/comment/<id>`).

- **A story's status comment uses the status template:** Summary, Pull requests (table), Differs from the ticket, Not
  changed, Waiting on, For QA, in that order. Keep one status comment per story and edit it in place as PRs move.
- **Answering someone's comment is a reply.** Use `parentId` on Jira Cloud threaded comments so your reply lands inside
  their thread (and reaches Slack if the thread is synced), never as a new top-level comment.
- **Deleting a misplaced duplicate of our own comment:** if a comment of ours landed top-level instead of in-thread, post
  the right reply, check nobody replied under the duplicate, and `DELETE /rest/api/3/issue/<KEY>/comment/<id>`.
- **Verify every claim before posting:** re-check assignees, statuses, and code at HEAD right before sending.

## 4b1. Link two tickets

`POST /rest/api/3/issueLink` with `{"type":{"name":"Blocks"},"inwardIssue":{"key":"<BLOCKER>"},"outwardIssue":{"key":"<BLOCKED>"}}`
gives "<BLOCKER> blocks <BLOCKED>" (the blocker goes in `inwardIssue`). Confirm with a GET on `issuelinks` after posting.
Web links to PRs go through `POST /rest/api/3/issue/<KEY>/remotelink` with
`{"globalId":<url>,"object":{"url":<url>,"title":"<repo> #<n>"}}`.

Do not link subtasks of a slice ticket directly to a roll-up parent ticket when the slice link already connects them.

## 4b2. Create a ticket (only when the user asks)

Write the body with the `write-ticket` skill first, confirm the team's fields in `TEAM.md` (title tags, type, team
field, labels, parent epic), and create it via `POST /rest/api/3/issue` (or hand the saved markdown to the user to
paste). Leave assignee and sprint empty unless asked.

## 4c. Move a ticket's status (only when the user asks)

List available transitions first (`GET /rest/api/3/issue/<KEY>/transitions`), then apply the target transition id
(`POST /rest/api/3/issue/<KEY>/transitions`).

- Standard unasked moves during delivery (when `TEAM.md` names the statuses): Open → In Progress when starting work,
  subtask → Closed once all its PRs merge, story → Ready to Test after the last merge. Any other move waits for the user.
- Follow-up PRs on a closed subtask: move the subtask back to Pending / Code Review and record what changed on the story.

## 4d. Edit a ticket's description (our own subtasks)

Fetch the current ADF JSON (`GET /rest/api/3/issue/<KEY>?fields=description`), save a backup copy, edit only the
changed blocks in the same ADF structure, and `PUT /rest/api/3/issue/<KEY>`. Never re-render an entire ticket from
scratch and silently drop blocks. Only edit subtasks we wrote; differences against someone else's story go in a comment.

## 5. WORK.md

One `WORK.md` per ticket folder. It is the running record of *this* piece of work, not a copy of the ticket.

Other sessions may write to it too, and the folder is not under git. Read it top to bottom (never grep it), and check
its mtime before editing so you never overwrite another session's update.

First line shape:

```markdown
# ABC-123 — Checkout fails with 503 when the pricing service is down

Bug · Highest · <assignee> · reporter <name> · parent ABC-100 · created 2026-08-17
Repo: `<path to the service repo>` · branch `feature/ABC-123`
```

## 6. Using the ticket against a PR

1. Fetch the fresh ticket XML/JSON and read the **Acceptance Criteria** section.
2. Build a `## Ticket vs PR` table one AC at a time, citing file and line for each verdict.
3. The ticket wins when it contradicts an ADR or API spec — flag the conflict, do not stall.
4. Only report an AC as missed after reading the code at PR head, not the diff alone.

## Rules

- One level up only for the work root. The epic is context, never a work item.
- Do not commit anything under `<tickets_dir>` into a code repo.
- Nothing under `_external/` is ever a work item.
- Never put a Jira token in a command line log, a repo file, or a message.
- If a fetch fails, say it failed. An unverified summary of a ticket is worse than none.
