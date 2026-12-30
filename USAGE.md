# Using bagoq

This usage guide shows how to run bagoq on archives, from a one-off central dir check to a step in a CI job.

```sh
npx bagoq sample.zip
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.zip"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
