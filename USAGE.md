# Using hiluz

This usage guide shows how to run hiluz on locale identifiers, from a one-off fallback sort check to a step in a CI job.

```sh
npx hiluz sample.locale
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.locale"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
