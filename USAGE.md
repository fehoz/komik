# Using vijup

This usage guide shows how to run vijup on XML documents, from a one-off c14n watch check to a step in a CI job.

```sh
npx vijup sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
