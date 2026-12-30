# Using sihev

This usage guide shows how to run sihev on cron schedules, from a one-off text check check to a step in a CI job.

```sh
python -m sihev input.cron
```

Or from code:

```python
from main import run

status = run(["--report", "data.cron"])
print(status)
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
