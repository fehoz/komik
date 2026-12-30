# Using soqap

This usage guide shows how to run soqap on measured quantities, from a one-off dim fix check to a step in a CI job.

```sh
npx soqap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
