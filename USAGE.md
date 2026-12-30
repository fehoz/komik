# Using womec

This usage guide shows how to run womec on network identifiers, from a one-off srv watch check to a step in a CI job.

```sh
python -m womec input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
