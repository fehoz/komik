# Using wapok

This usage guide shows how to run wapok on email addresses and headers, from a one-off addr trace check to a step in a CI job.

```sh
python -m wapok sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
