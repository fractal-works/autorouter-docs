# Coding agent benchmark scorecard

An open template for benchmarking coding agents and models on your own
codebase. Fill it from your team's merged pull requests, run every task at
least three times per setup, and compare setups on pass rate with a 95% Wilson
interval, cost per solved task, median time and flakiness.

The guide that explains each part, with a worked example:
[An open scorecard for benchmarking coding agents on your own codebase](https://autorouter.com/blog/coding-agent-benchmark-scorecard).
The same files are served at `https://autorouter.com/scorecard/`.

**Every number in the example files is made up** to show the arithmetic. Each
example task and row carries `illustrative: true`; none of it is a
measurement, and `model-a`, `model-b` and `model-c` are placeholders.

## Files

| File                                             | What it holds                                                    |
| ------------------------------------------------ | ---------------------------------------------------------------- |
| [`task-spec.yaml`](task-spec.yaml)               | Task spec: a commented template and one illustrative task        |
| [`task-spec.schema.json`](task-spec.schema.json) | JSON Schema (draft 2020-12) for `task-spec.yaml`                 |
| [`runs.csv`](runs.csv)                           | Run log: one row per task × setup × run, 108 illustrative rows   |
| [`summary.csv`](summary.csv)                     | Summary: one row per setup, computed from `runs.csv`             |
| [`scorecard.md`](scorecard.md)                   | Every field, column, formula and checklist item on one page      |
| [`check.py`](check.py)                           | Validates the files against the schema and writes `summary.csv`  |

## Use it

1. Copy this folder into your benchmark repository.
2. Replace the illustrative task in `task-spec.yaml` with your own tasks, one
   per merged pull request, and set `illustrative: false`.
3. Run each task at least three times on each setup (one harness, harness
   version, model and effort setting) and log every run in `runs.csv`.
4. Check the files and write the summary:

   ```sh
   uv run check.py          # validate, and compare summary.csv with runs.csv
   uv run check.py --write  # rewrite summary.csv after new runs
   ```

   `check.py` declares its dependencies (PyYAML and jsonschema) inline, so
   [uv](https://docs.astral.sh/uv/guides/scripts/) installs them when it runs.

## Summary formulas

With n tasks and k runs per task:

- **Pass rate** = passed runs ÷ (n × k)
- **95% interval** = Wilson score interval for the pass rate, with n = tasks
  (repeated runs of one task are not independent samples). With z = 1.96 and
  p = pass rate: center = (p + z²/2n) ÷ (1 + z²/n), half-width =
  z × √(p(1 − p)/n + z²/4n²) ÷ (1 + z²/n)
- **Solved tasks** = tasks that passed in more than half their runs
- **Cost per solved task** = total cost of all runs ÷ passed runs
- **Median time** = median wall time over all runs
- **Flakiness rate** = tasks with both passing and failing runs ÷ n

## Validation checklist

- [ ] Each task's grader fails before the fix and passes after it.
- [ ] No gold-patch leakage: the agent can't see later commits, branches,
      tags, the pull request text or the final tests.
- [ ] Every setup uses the same harness, version and settings; only what's
      under test changes.
- [ ] At least 3 runs per task per setup.
- [ ] Every run records its date.

## Help building and running it

AutoRouter, the Mac app for all your coding agents, builds a
[free company benchmark](https://autorouter.com/benchmarks) from a team's
merged pull requests and agent traces.
