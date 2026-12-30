# Using ridoh

This usage guide shows how to run ridoh on JSON Web Tokens, from a one-off jwe trace check to a step in a CI job.

```sh
python -m ridoh sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
