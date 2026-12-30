# Using pulus

This usage guide shows how to run pulus on JSON Web Tokens, from a one-off alg count check to a step in a CI job.

```sh
python -m pulus sample.jwt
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
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
