---
name: adversarial-review
description: Adversarial review of a GitLab MR you review for someone else. Three agents attack the change with your principles, then try to refute each other. You get only the findings that survive, and an offer to post them as draft MR comments.
disable-model-invocation: true
argument-hint: <GitLab MR URL>
---

# Adversarial review

The user is the reviewer of someone else's MR.
Three reviewer agents attack the change.
Then each agent tries to refute the findings of the other two.
You judge what survives, report it to the user, and offer to post draft comments.

All agents use [principles.md](principles.md).

## Finding rules

A finding has all of these:

- `file:line` in the MR head.
- Evidence: the quoted code lines, plus any other code the claim depends on (a caller, an existing helper, a config value).
- A **repro** or a **replacement**.
  A repro is a concrete input or state and the wrong result it causes.
  A replacement is the code that should stand instead (or the deletion), and why it handles the same cases.
- The principle it breaks, by number.
- Severity: `blocker` (wrong result, data loss, security, prod risk), `should-fix` (principle break with a real cost), or `nit` (taste).

A claim with no evidence and no repro or replacement is not a finding.
Every "might" or "could" needs a repro behind it.
If `base_sha` differs from `start_sha`, the branch is behind the target branch.
Before you claim that something is missing, check the target branch for it (`git merge-tree --write-tree <start_sha> <head_sha>`).

Report only what the code does: wrong results, data drops, performance, security.
These are not findings:

- README text, MR description text, stale comments, comments that repeat the code, and log or error message wording, also when they do not agree with the code.
- Rollout-step wording and ops actions (trigger a job, set a variable), unless the code makes data loss possible.
  Write a real rollout risk as the code path that drops data or runs slow, with the numbers.
- A risk that needs an event that the user says does not happen on prod, for example a row delete in a source table that only gets updates.
- A process or naming question outside the code, for example a report name that differs from the name in another service.
- A principle break with no harm that you can show, for example "this conf applies to all apps".

A finding whose effect depends on the data ("if prod has X") is a claim until step 4 checks it on the data.

## Steps

### 1. Load the MR

Parse the URL into host, project path, and MR iid.
Work in your scratchpad directory.

```sh
export GITLAB_HOST=<host from the MR URL>
P=$(jq -rn --arg p "<group/project>" '$p|@uri')
glab api "projects/$P/merge_requests/<iid>" > mr.json
glab api "projects/$P/merge_requests/<iid>/discussions?per_page=100" > discussions.json
```

`mr.json` has `diff_refs` (`base_sha`, `start_sha`, `head_sha`), `target_branch`, title, and description.

Get the code at the MR head:

- If the current directory is a clone of the project: `git fetch origin <target_branch> merge-requests/<iid>/head`, then `git worktree add <scratch>/mr-<iid> <head_sha>`.
- Else: `glab repo clone <group/project> <scratch>/mr-<iid> -- --filter=blob:none`, fetch the same refs, and `git checkout <head_sha>`.

Write the diff: `git -C <scratch>/mr-<iid> diff <base_sha> <head_sha> > <scratch>/mr-<iid>.diff`.

Write the **intent** in 3 to 5 lines: the problem, and what the MR says it does.
Use the title, the description, and the linked ticket if the description names one.
The necessity lens judges every unit against this intent.

Find what earlier rounds raised:

- Read memory for this MR and ticket: earlier findings, verified facts, and items that were refuted or that the user dropped.
- Read the open discussions in `discussions.json` and the pending draft notes (`glab api "projects/$P/merge_requests/<iid>/draft_notes"`).

Write a **do-not-raise list**: items already raised, refuted, or dropped by the user.

Done when: the worktree is at `head_sha`, the diff file is not empty, and the intent and the do-not-raise list are written.

### 2. Attack

Spawn three `general-purpose` agents in one message so they run in parallel.
Each agent gets one lens.
Each agent applies all principles, but spends most effort on its lens.

| Lens | Prefix | Principles | Job |
|---|---|---|---|
| necessity | N | 1, 2, 9 | For each added unit: what breaks if we delete it? Does it already exist in the repo, stdlib, or a dependency? Grep the worktree to prove it. |
| correctness | C | 5, 6, 7, 8, 10, 11 | Break it. Trace callers and data flow outside the diff. Run the code or the tests when it is cheap. For a job that writes, copies or deletes storage objects, make the crash-point table of principle 11. |
| simplicity | S | 3, 4 | Write the replacement. It must be correct on every case the original handles. Do a readability pass on each function with the rules of principle 4: needed or not, its shape, its names. |

Prompt for each agent:

```
You are the <lens> reviewer in an adversarial review of MR <url>.
Intent: <intent>
Code at MR head: <worktree>. Read and run code there. Do not commit or push.
Diff: <diff file>
Principles: <absolute path to principles.md>. Read it first.
Your lens: <job from the table>. Principles to focus on: <numbers>.
Read past the diff: callers, tests, existing helpers. Every claim cites code you read or ran.
Do not raise these again: <do-not-raise list>
<paste the Finding rules section>
Tests run only on this machine, in Docker on the OrbStack context: read-only mount of the worktree, --network none when the test needs no network.
Never use a local venv or host pip. Never touch prod (ECR, tokens, bastions) from this machine.
Put --label rev=<lens>-<iid> on every container. Remove only your own containers. Never kill containers by image name.
Run at most one Spark test at a time for this MR.
Every wait loop has a timeout (for example `timeout 1800`). Stop all your loops and background shells before you return.
Return a numbered list of findings. Each has: id (<prefix>-1, <prefix>-2, ...), file:line, claim, evidence, repro or replacement, principle, severity.
Done when: you checked every added or changed unit in the diff against your lens.
After the findings, list each unit you checked and found clean, one line each.
```

Done when: all three agents returned.

### 3. Cross-examine

Load SendMessage (`ToolSearch` with `select:SendMessage`).
Continue each agent and send it the findings of the other two agents:

```
Here are the findings of the other two reviewers. Try to refute each one.
Re-read the cited lines. Run the repro, or trace it through the real code.
Check if the code handles the case somewhere else.
For a replacement, check that it is correct on every case the original handles, and that it is simpler in fact.
Give each finding a verdict with evidence: upheld, weakened (give the corrected claim or severity), or refuted.
Also say when the fix costs more than the problem.
Done when: every finding has a verdict with evidence.
```

If SendMessage fails, spawn a fresh agent with the same lens, the round 1 prompt header, and this text.

### 4. Judge

You decide each finding.
You have the claim from its author and two verdicts from the other agents.

- Merge duplicate findings across agents.
- Read the cited lines yourself, and check the repro or replacement.
  Do not trust a claim only because an agent made it.
- A finding that a verdict refuted with evidence that holds against the code: `drop`.
- A finding that the Finding rules exclude, or that is on the do-not-raise list: `drop`.
- A confirmed `blocker` or `should-fix`: `fix`.
- A confirmed finding that is low cost or a matter of taste: `consider`.
- A finding already raised in an open discussion or a pending draft: mark it "already raised".

Then do a data pass on each `fix` and `consider` whose effect depends on data or on prod behaviour:

- Data: read-only `SELECT` queries on the query engine of the data lake (for example Trino).
  Ask the user for approval and the credentials each time. Never store the password.
- Put a predicate on each partition column in every scan, also in subqueries and CTEs. Some engines refuse the query without it.
- Each query reads S3 and costs money.
  Query only what the verdict needs, prune to few partitions, and put many questions in one query.
  Do not read `$partitions`, `$snapshots` or `$files` unless the verdict needs them.
- Never log in to a prod database (psql), also not read-only.
- Prod run times and sizes of Spark jobs: the Spark History Server REST API, read-only.
- Drop or downgrade each claim that the data refutes.
  If you cannot check a claim, say "not checked on data" in the report.

Done when: every finding has a verdict, you checked every `fix` and `consider` against the code yourself, and each data-dependent finding has numbers or the "not checked on data" mark.

### 5. Report

Write the report in ASD-STE100.
Use plain hyphens, never em dashes.

The agent ids (N-1, C-2, S-3) and the lens letters are only for the agents.
Never show them to the user.
Give each item a number and a short plain title.
Name reviewers in words: "the correctness reviewer", "all three reviewers agreed".
Write full words, not abbreviations. Code names and table names stay as they are.
Write values that a person can read: units (GB, min, rows), digit separators, dates as `2026-12-08` with the time zone.
Do not show raw bytes, epoch times or ids without a meaning.

- One line: MR, intent, and your call (approve, approve with changes, or request changes).
- `fix` items, then `consider` items, by severity.
  Each item has:
  - number and title, and `file:line`
  - what goes wrong for the job and for the data
  - if it happens on prod, with the numbers and where they come from
  - how you checked it yourself (code you read, test you ran, query you ran)
  - repro or replacement
  - what the other reviewers said, in words
- Dropped findings, one line each, with the reason.
  This tells the user which comments are not worth the time of the MR author.

### 6. Offer to post

Ask the user which item numbers to post.
Post nothing without an answer.

Write each comment for the MR author as a short question, then only the evidence that makes the point: `file:line` and one concrete example.
Let the author find the fix.
Models, from the user's own edits:

- "`REFUND` is this type not needed? That is also one type of payment."
- "Are you sure 1 hr will cover the reversals? <retry policy with file:line>. Example: <one concrete timeline>. So no file has it."

Do not use: bold titles, "Please change...", fenced replacement code, "your call" or "follow-up" lines, side requests ("also update X"), or more than one cited line about how another service works.
Write in ASD-STE100, with no em dashes.
The comments go out in the user's name: read `~/VOICE.md` if it exists.

Put all code readability and naming nits in one comment, with one bullet for each nit: what is wrong, the evidence, and the plain alternative ("Better to use X, so that Y").
Put it on the entry point (for example `main`).
Do not post one note for each line: many small notes hide the findings that matter.

Post each one as a draft note, so the user publishes all of them as one review.
Never create discussions and never publish the review.
Do not change or delete drafts that were there before you started.

```sh
# body.json
{"note": "<text>", "position": {"position_type": "text",
  "base_sha": "<base_sha>", "start_sha": "<start_sha>", "head_sha": "<head_sha>",
  "old_path": "<path>", "new_path": "<path>", "new_line": <N>}}

glab api "projects/$P/merge_requests/<iid>/draft_notes" -X POST \
  -H "Content-Type: application/json" --input body.json
```

- Get line numbers from `git diff <base_sha> <head_sha>`, not from `start_sha`.
- For an added line, send `new_line`.
  For a removed line, send `old_line`.
  For a context (unchanged) line, send both `old_line` and `new_line`.
  With only `new_line` on a context line, "Submit review" fails, and each retry publishes the other drafts again.
- For a finding with no line in the diff, send the note with no position.
- Send JSON with the `Content-Type` header.
  `glab api -f "position[...]"` form fields are dropped with no error.
- Write the JSON to a file. Do not pipe it through `echo` (zsh expands `\n`). Do not use `path` as a zsh variable name.
- Check that `position` in the response is not null.
  If it is null, delete that draft (`DELETE .../draft_notes/<id>`) and post it again.
- To change the text of a draft, delete it and post it again with the full position.
  Never `PUT` a draft: a `PUT` with only `note` sets the position to null.

Tell the user that the drafts are pending, and that "Submit review" in the MR publishes them.

Save to memory what the next round needs: verified facts with numbers, the draft ids, and the items that were refuted or dropped.

### 7. Clean up

Remove the worktree (`git worktree remove`) or the clone.
