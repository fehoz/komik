# Using laqog

This usage guide shows how to run laqog on UUIDs and IDs, from a one-off snowflake fix check to a step in a CI job.

```sh
npx laqog sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |
