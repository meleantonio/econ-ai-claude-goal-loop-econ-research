# Claude Code `/goal` and `/loop` for Economics Research

## Overview

Claude Code now gives economists two useful control patterns for repetitive research work:

- **`/goal`**: keep Claude working turn by turn until a **verifiable condition** is met.
- **`/loop`**: rerun a prompt on a **schedule** while the session stays open.

They solve different problems. Use `/goal` when you know what “done” looks like. Use `/loop` when you need Claude to keep checking back on a recurring task.

This tutorial shows how to use both in economics research workflows such as literature triage, data extraction, robustness checks, and monitoring long-running jobs.

## Why economists should care

Economists spend a lot of time on work that is repetitive but still judgment-heavy:

- screening papers for a literature review
- extracting tables from PDFs or web pages
- checking whether a regression script still runs after a code change
- monitoring a long job, a scrape, or a queue of papers
- turning intermediate results into a reproducible memo

`/goal` and `/loop` help when the work is easy to describe but annoying to babysit. The key idea is to make the task **checkable**:

- a CSV exists and passes validation
- a regression script exits cleanly
- a queue of papers has been tagged
- a scrape has finished and the data landed where expected

That matters in economics because reproducibility, traceability, and explicit checks are not optional.

## Prerequisites

- Claude Code v2.1.139+ for `/goal`
- Claude Code v2.1.72+ for `/loop`
- A trusted workspace where hooks and scheduled tasks are allowed
- A small validation script, test, or output file that tells Claude whether work succeeded

Official docs:

- `/goal`: https://code.claude.com/docs/en/goal
- `/loop`: https://code.claude.com/docs/en/scheduled-tasks
- Best practices: https://code.claude.com/docs/en/best-practices

## The technique in plain language

### `/goal`

`/goal` is a completion condition.

You give Claude a statement like “all tests pass” or “the regression table is complete,” and after every turn a fast evaluator checks whether that condition seems met from the transcript. If not, Claude keeps working.

Use it when you want a task to continue until there is a concrete end state.

### `/loop`

`/loop` is a repeating prompt.

You tell Claude to run a prompt every few minutes, or let it choose an interval dynamically. It is best for polling and recurring checks: “has the dataset downloaded yet?”, “did the scrape finish?”, “did CI turn green?”, or “any new papers match my query?”

Use it when the task should recur on a cadence rather than finish in one sitting.

### The difference in one line

- `/goal` = **keep going until condition holds**
- `/loop` = **repeat on a schedule**

## Step-by-step: a research workflow that uses both

Imagine you are building a small empirical project around a policy memo or paper replication.

### 1) Set up a tiny project structure

```bash
mkdir econ-project
cd econ-project
mkdir -p data raw outputs scripts
```

Create a simple validation script that checks whether your output artifacts exist and look sane.

```python
# scripts/check_outputs.py
from pathlib import Path
import sys
import pandas as pd

required = [
    Path("outputs/clean_data.csv"),
    Path("outputs/table1.csv"),
]

missing = [str(p) for p in required if not p.exists()]
if missing:
    print("Missing files:", missing)
    sys.exit(1)

# Lightweight shape checks
clean = pd.read_csv("outputs/clean_data.csv")
if clean.empty:
    print("clean_data.csv is empty")
    sys.exit(1)

if "y" not in clean.columns:
    print("missing outcome column y")
    sys.exit(1)

print("All checks passed")
```

### 2) Use `/goal` to finish a verifiable task

Suppose Claude is helping you clean a dataset and run a first-pass regression.

You can give it a condition like this:

```text
/goal outputs/clean_data.csv exists, scripts/check_outputs.py exits 0, and table1.csv is present in outputs/
```

That condition is good because it is:

- measurable
- visible in the transcript
- tied to your actual research artifact

A better version for economics work would be even more specific:

```text
/goal scripts/check_outputs.py exits 0, the regression script ran end-to-end, and no files outside scripts/ and outputs/ were changed
```

### 3) Use `/loop` to poll a long-running job

Now imagine you launched a data download or scrape that may take a while.

You can keep checking on it with `/loop`:

```text
/loop 10m check whether the download finished, summarize any new files in raw/, and tell me if the validator passes
```

Or, if you want Claude to choose the cadence dynamically:

```text
/loop check whether the scrape finished and whether any new CSVs need validation
```

That is useful for:

- monitoring a nightly scrape of policy speeches
- polling a job that downloads central bank PDFs
- checking whether a batch regression on many subsamples completed
- watching for updated data from a public API

## Econ use case walkthrough

### Use case 1: literature triage

Goal: turn a pile of papers into a shortlist for a review article.

Workflow:

1. Put paper abstracts or notes in `raw/`.
2. Ask Claude to tag each paper by topic, identification strategy, and relevance.
3. Set a `/goal` such as:

```text
/goal every paper in raw/ has a one-line tag, a relevance score, and a citation note in outputs/literature-matrix.csv
```

Why this helps:

- it prevents half-finished screening
- it makes the review auditable
- it gives you a structured file you can reuse later

### Use case 2: extraction from PDFs and webpages

Goal: build a dataset from tables in reports, central bank documents, or policy pages.

Workflow:

1. Ask Claude to extract rows into a CSV.
2. Validate required columns.
3. Use `/goal` to keep iterating until the output passes your checker.

Example condition:

```text
/goal outputs/extracted_tables.csv has the required columns, no required values are missing, and scripts/check_outputs.py passes
```

### Use case 3: robustness checks for a regression table

Goal: make sure a code change did not silently break your empirical results.

Workflow:

1. Keep a test script that re-runs your main specification and a few alternative ones.
2. Ask Claude to fix failures and regenerate the table.
3. Use `/goal` until the regression script exits cleanly and the table is written.

For example:

```text
/goal the main regression script runs, placebo specifications complete, and outputs/table1.csv and outputs/table2.csv are both generated
```

This is especially useful for DiD, IV, and event-study work where a tiny data or coding mistake can alter the sign of a coefficient.

### Use case 4: recurring monitoring

Goal: check whether a queue of tasks is moving.

Use `/loop` for recurring status checks:

```text
/loop 30m check the scrape status, list any new files, and report whether the validator needs to be rerun
```

That is a good fit for:

- scheduled data refreshes
- conference submission reminders
- new paper alerts
- long estimation jobs on a remote machine

## Practical prompting rules

The official Claude Code docs emphasize the same rule economists already know from good empirical work: **give the agent a check**.

A good condition or loop prompt should include:

- one clear end state
- a command or file the model can cite
- constraints that matter

Good examples:

```text
/goal python scripts/check_outputs.py exits 0 and outputs/table1.csv exists
```

```text
/loop 15m check whether the data download finished and summarize any new rows in the latest CSV
```

Bad examples:

```text
/goal make the research better
```

```text
/loop keep working until it feels right
```

## Pitfalls and when not to use this

### Don’t use `/goal` for hidden checks

`/goal` works from what Claude already surfaces in the transcript. If the success condition depends on something invisible, the evaluator cannot reliably judge it.

Good: “`python scripts/check_outputs.py` exits 0”

Bad: “the hidden data quality is excellent”

### Don’t use `/loop` as a substitute for real automation

`/loop` lives inside an open Claude Code session. It is fine for polling during active work, but not for unattended production scheduling.

If you need durable background automation, use GitHub Actions, a cron job, or another scheduler.

### Don’t leave the check vague

If the check is fuzzy, Claude may stop too early or keep going too long.

### Don’t treat either feature as a substitute for validation

For economics research, a human still needs to inspect the outputs, check identification assumptions, and confirm that the result makes substantive sense.

## When to choose each one

Choose `/goal` if:

- you have a clear definition of done
- you want Claude to keep iterating until the artifact is complete
- the output is verifiable with a test or a file check

Choose `/loop` if:

- you want Claude to check something repeatedly
- the task depends on elapsed time or an external process
- you want a recurring status summary while you wait

## References

- Claude Code goals: https://code.claude.com/docs/en/goal
- Claude Code scheduled tasks: https://code.claude.com/docs/en/scheduled-tasks
- Claude Code best practices: https://code.claude.com/docs/en/best-practices
- How Claude Code works: https://code.claude.com/docs/en/how-claude-code-works
- Common workflows: https://code.claude.com/docs/en/common-workflows
- Anthropic on agentic coding and expertise: https://www.anthropic.com/research/claude-code-expertise
- Claude Code release note mentioning `/goal`: https://code.claude.com/docs/en/whats-new/2026-w20

## Bottom line

For economists, `/goal` is the better tool when you want Claude to keep working until a reproducible research artifact exists. `/loop` is better when the task should repeat while you wait. Used together, they create a simple but powerful research harness: one for completion, one for cadence.