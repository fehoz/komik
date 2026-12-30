# Using xazar

This usage guide shows how to run xazar on DNS records, from a one-off glue sort check to a step in a CI job.

```sh
npx xazar sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
