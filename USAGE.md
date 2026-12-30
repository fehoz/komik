# Using jujet

This usage guide shows how to run jujet on YAML documents, from a one-off norway diff check to a step in a CI job.

```sh
npx jujet sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
