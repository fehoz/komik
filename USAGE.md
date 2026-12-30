# Using woxub

This usage guide shows how to run woxub on image metadata, from a one-off thumb diff check to a step in a CI job.

```sh
python -m woxub sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
