# Using firal

This usage guide shows how to run firal on file paths, from a one-off long summary check to a step in a CI job.

```sh
python -m firal sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
