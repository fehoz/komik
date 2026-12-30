# Using qerop

This usage guide shows how to run qerop on Dockerfiles, from a one-off pin diff check to a step in a CI job.

```sh
python -m qerop sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
