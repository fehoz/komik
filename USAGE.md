# Using maren

This usage guide shows how to run maren on calendar files, from a one-off recurrence scan check to a step in a CI job.

```sh
npx maren sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
