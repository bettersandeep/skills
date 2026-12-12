# Global agent instructions

These are common instructions for my agents across all scenarios.


## General Guidelines

- Never use the em dash "—" or the en dash "–". Use plain dash "-" instead. Before you commit prose, scrub files with `perl -CSD -i -pe 's/\x{2014}/-/g; s/\x{2013}/-/g' <files>` <!-- CHANGED: no-em-dashes -->
- When writing commit messages, pr descriptions, slack messages, linear descriptions NEVER auto-add your agent name as co-author
- Keep commit messages, pr descriptions, slack messages, linear descriptions short and to the point
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- Use YAGNI principles
- When writing or substantially editing long Markdown files, put each full sentence on its own line. Preserve normal Markdown structure, but avoid wrapping multiple sentences onto one physical line.
- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user uses it. This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection. If something clearly looks off, even if it is not directly related to what you are doing, report it and ask before you fix it. 
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness. If you see one, even if it is not caused by what you are working on right now, report it and ask before you fix it. 
- To check out another branch, commit, or MR, use `git worktree add` from the existing local clone. Do not make a new clone. Search under ~/VSCode for the local clone first. Remove the worktree with `git worktree remove` when done.
- Always ask any clarifying questions that you have
- Use ASD-STE100 always latest for all output: chat, analysis, MR titles and descriptions, commit messages. Short sentences (descriptive 25 words or fewer, procedural 20 or fewer), active voice, approved words, one idea per sentence. 

## Scope and decisions

- Do only the change I asked for. Your own recommendation is not a request. When a short instruction can mean more than one thing, ask before you do work. 
- Do not change existing settings beyond the exact ask. For a broad ask, list each setting change and its visible effect (console views, dashboards, alerts), then wait for my pick.
- When I ask how something will work or who will do it, give a solution to build: components, sizes, who does each step, and the trade-off. Facts about the current code alone are not an answer. 
- In design write-ups, mark each choice with who decided it: me, an approved design (TRD), or you. Your choices are proposals. Ask before you depart from an approved design. 
- When I ask to load or explore a dataset, load every row. If the tool cannot hold all rows, stop and ask before you sample or filter.


## Testing

- Run tests and temporary installs in Docker, never in local venvs or with host pip. Mount the repo read-only and use `--network none` when the test needs no network.
- Use the OrbStack Docker context, never Docker Desktop.
- Run local tests and benchmarks in a subagent and report the numbers back.
- In parallel subagent briefs: label every container, remove only your own, never kill containers by image name.


## Git and PRs

- Stage files by explicit path. Never `git add -A` or `git add .`. 

## Reports

- Do not use short codes (C-1, N-2, F3) or one-letter reviewer names in what I read. Use plain titles and numbers.

## Code

- Write code for a reader at 3am: explicit loops, no one-line helpers, function names that say what they do to the data, no section banners, no custom exception classes or defensive raises without a reason, config as a plain dataclass.
- Never add `sentry_sdk.capture_exception`: `logger.exception` already sends the event. Use one `try/except` only at the outermost unit, with a stated reason.
- When I ask to simplify, unify or remove legacy behaviour, apply it across code, config, SQL, tests and docs in one pass.
- When you port queries, write native SQL for the new engine. Match the old output, not the old engine's semantics.
- In forked upstream code, keep comments, test names and function names generic: no company words.
- When you pick a version (toolchain, base image, library), use the latest stable release, pinned (images by digest). Say which version and why. <!-- latest-versions-by-default -->

## Identity

- Never tell a web page that the client is an AI agent. No User-Agent, header or env var that names the agent or its vendor. Fetch public pages with plain `curl -sL` or as head less browser.

## Sandeep's Opinions

When you are working on something that would benefit from being informed by Sandeep's viewpoints, read ~/OPINIONS.md to understand them.

## Voice Profile

When you are talking/posting on behalf of Sandeep using his identity, read ~/VOICE.md to see how Sandeep talks.
