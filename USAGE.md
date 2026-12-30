# Using xunis

This usage guide shows how to run xunis on JSON Web Tokens, from a one-off alg none check to a step in a CI job.

```sh
python -m xunis sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
