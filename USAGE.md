# Using masir

This usage guide shows how to run masir on calendar files, from a one-off peer sort check to a step in a CI job.

```sh
npx masir sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
