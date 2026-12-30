# Using mukel

This usage guide shows how to run mukel on checksums and digests, from a one-off xxhash summary check to a step in a CI job.

```sh
npx mukel input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
