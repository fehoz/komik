# Using simez

This usage guide shows how to run simez on log files, from a one-off err guard check to a step in a CI job.

```sh
python -m simez input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
