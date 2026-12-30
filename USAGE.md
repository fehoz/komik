# Using wubub

This usage guide shows how to run wubub on INI and config files, from a one-off continuation check to a step in a CI job.

```sh
python -m wubub sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
