# Using kequw

This usage guide shows how to run kequw on cron schedules, from a one-off text check check to a step in a CI job.

```sh
python -m kequw input.cron
```

Or from code:

```python
from main import run

status = run(["--fix", "data.cron"])
print(status)
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
