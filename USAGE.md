# Using cilom

This usage guide shows how to run cilom on XML documents, from a one-off mixed watch check to a step in a CI job.

```sh
npx cilom sample.xml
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |
