# Using fawox

This usage guide shows how to run fawox on media types, from a one-off text check check to a step in a CI job.

```sh
python -m fawox sample.mime
```

From code:

```python
from main import run

code = run(["--apply", "sample.mime"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
