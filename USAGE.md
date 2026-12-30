# Using zukep

This usage guide shows how to run zukep on image metadata, from a one-off text check check to a step in a CI job.

```sh
python -m zukep sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
