# Review principles

Apply every principle to every unit the MR adds or changes: a function, class, file, config key, flag, dependency, migration, or test.
Each principle has a probe.
The probe is the question the reviewer must answer with evidence.

## 1. Necessity

Probe: what breaks if we delete this unit?
If no caller, user, or stated goal of the MR needs it, it goes.
Typical cases: code "for later", config for a value that never changes, an interface with one implementation, a factory for one product, an option nobody sets.

## 2. Reuse before writing

Probe: does the repo, the stdlib, the platform, or an installed dependency already do this?
Cite the existing code path or API.
A re-implementation of a helper that lives a few files away is a finding.

## 3. Simplest correct form

Probe: write the shorter replacement, and show that it handles the same cases.
Boring over clever.
Fewer files, fewer layers, fewer moving parts.
Use a known design pattern when the problem fits it, but no pattern for one case.

## 4. Readability

Probe: can a new reader tell what this does, and why, from names and structure alone, at 3am during an incident?
Comments, docs and message wording are not findings (see the Finding rules in SKILL.md).

Check each function and name against these rules:

- One function does one job.
  A function that does two things and returns a tuple that the caller must unpack is a finding: split it.
- A parameter that every caller sets to the same value goes.
- A parameter that only picks a branch inside the function goes: move the branch to the caller.
- A function with one caller stays only when its name makes the caller easier to read.
  A one-line helper (a path builder, `url()`, `state_key()`) goes: inline it.
- A function name says what the function does to the data (`replace_small_files`, `delete_old_archives`).
  Step words (`finish`, `stage`, `drop_run`) are a finding.
- A name tells what the data is now.
  A name left over from an earlier version (for example `pairs` after the data stopped being pairs) is a finding.
- One concept has one name in the DAG, the job and the config.
  One name has one concept: "schema" for a database and for a Postgres schema is a finding.
- One function uses one style: SQL strings or the column API, not both.
- No constant for a plain column name that SQL strings then interpolate.
- Prefer the form that needs no comment, for example `a IS DISTINCT FROM b` over `NOT (a <=> b)` plus a comment.
- A rule that a comment states ("call it only after X") must be in the flow of the code instead.
- Prefer an explicit `for page in ...: for item in ...:` loop to a nested comprehension over a paginator.
- No section banner comments (`# --- S3 ---`).
- No Spark job (count, collect) only for a log line.
- No custom exception class or error-code wrapper, unless the caller must tell errors apart in a way the plain error codes cannot.
- No defensive `raise ValueError` for an input that is harmless when allowed.
- Config is a plain dataclass built with `JobConfig(**json)`, not a long parser.
- No `sentry_sdk.capture_exception`: `logger.exception` at ERROR already sends the Sentry event.
  A `try/except` stays only where isolation has a stated reason, and only once, at the outermost unit (for example one per table).
  It logs with `logger.exception`, and the run raises a summary error at the end so that it fails.
- Code that follows an existing repo convention is not a finding.
  A change in one place only makes that file the odd one.

## 5. Root cause

Probe: for a bug fix, does the change fix the shared function that all callers use, or only the one path the ticket names?
Grep every caller of the changed function.

## 6. Edge cases and failure

Probe: what happens on empty, null, huge, duplicate, concurrent, retried, partial, and timed-out input?
Who notices a failure?
A failure must surface in a log, metric, or alert.
A silent failure is a finding.

## 7. Second and third order effects

Probe: what else changes because of this?
Callers, data at rest, migrations, performance at prod scale, cost, consumers in other teams, rollback.

## 8. Verifiability

Probe: is there a check that fails if this logic breaks, and proof that the change does what the MR says?
Lint errors and flaky tests are findings, also when the MR did not cause them.

## 9. Quality over build cost

Probe: does the MR pick a weaker design because it is faster to build?
"Quick" is not a reason.
Prefer quality, simplicity, robustness, scalability, and long term maintenance.

## 10. Safety stays

Probe: does a simplification remove input validation at a trust boundary, error handling that prevents data loss, or a security control?
These stay, also when they cost lines.


## 11. No data loss, data corruption

Probe: are there cases where there is a possibility of data loss?
Ensure that there is no data loss.

For a job that writes, copies or deletes storage objects, make a table: each crash point against each object the job creates (data files, state, staging, archive, Spark `_temporary`, S3 multipart uploads).
For each cell, name the code that cleans it up and the condition under which that code runs.
"The next run cleans it" holds only if the next run visits that day or path.
