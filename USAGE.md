# Using jomix

This usage guide shows how to run jomix on Dockerfiles, from a one-off signal stats check to a step in a CI job.

```sh
python -m jomix sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
