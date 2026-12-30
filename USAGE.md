# Using jocaj

This usage guide shows how to run jocaj on text strings, from a one-off line ending check to a step in a CI job.

```sh
npx jocaj input.txt
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.text"]);
console.log(status);
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
