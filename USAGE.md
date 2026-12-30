# Using tutib

This usage guide shows how to run tutib on monetary amounts, from a one-off minor units check to a step in a CI job.

```sh
python -m tutib sample.money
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
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
