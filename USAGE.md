# Using jepom

This usage guide shows how to run jepom on Markdown files, from a one-off link count check to a step in a CI job.

```sh
npx jepom input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
