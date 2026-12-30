# Using jociz

This usage guide shows how to run jociz on network identifiers, from a one-off ipv4 watch check to a step in a CI job.

```sh
python -m jociz input.net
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
