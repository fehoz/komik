# Using gejez

This usage guide shows how to run gejez on archives, from a one-off slip lint check to a step in a CI job.

```sh
npx gejez sample.zip
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.zip"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
