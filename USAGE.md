# Using cejud

This usage guide shows how to run cejud on monetary amounts, from a one-off invoice guard check to a step in a CI job.

```sh
python -m cejud sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
