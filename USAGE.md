# Using libon

This usage guide shows how to run libon on locale identifiers, from a one-off plural scan check to a step in a CI job.

```sh
python -m libon sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
