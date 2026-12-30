# Using qawoj

This usage guide shows how to run qawoj on CSV files, from a one-off date lint check to a step in a CI job.

```sh
python -m qawoj input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
