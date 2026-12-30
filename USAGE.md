# Using livud

This usage guide shows how to run livud on monetary amounts, from a one-off minor units check to a step in a CI job.

```sh
npx livud sample.money
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.money"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
