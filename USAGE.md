# Using biqif

This usage guide shows how to run biqif on locale identifiers, from a one-off first score check to a step in a CI job.

```sh
npx biqif sample.locale
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.locale"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
