# Using bulul

This usage guide shows how to run bulul on UUIDs and IDs, from a one-off collision audit check to a step in a CI job.

```sh
npx bulul sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
