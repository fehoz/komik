# Using mepes

This usage guide shows how to run mepes on cron schedules, from a one-off text check check to a step in a CI job.

```sh
python -m mepes input.cron
```

Or from code:

```python
from main import run

status = run(["--strict", "data.cron"])
print(status)
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
