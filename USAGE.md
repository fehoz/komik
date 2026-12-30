# Using xakub

This usage guide shows how to run xakub on monetary amounts, from a one-off half even check to a step in a CI job.

```sh
python -m xakub sample.money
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
