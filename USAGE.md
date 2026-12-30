# Using vitaw

This usage guide shows how to run vitaw on XML documents, from a one-off text check check to a step in a CI job.

```sh
npx vitaw sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
