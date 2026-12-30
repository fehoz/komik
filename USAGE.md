# Using visufum-s67

This usage guide shows how to run visufum-s67 on cron schedules, from a one-off text check check to a step in a CI job.

```sh
python -m visufum-s67 input.cron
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
