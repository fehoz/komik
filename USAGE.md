# Using kefam

This usage guide shows how to run kefam on UUIDs and IDs, from a one-off nanoid fix check to a step in a CI job.

```sh
npx kefam sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
