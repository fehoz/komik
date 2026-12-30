# hamut

hamut is a small TypeScript tool for dow map on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

hamut: compact cron utility for dow map (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hamut input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: @reboot and other macros are not portable across schedulers, and daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

@reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
hamut: expression 1: ok - @reboot and other macros are not portable across schedulers
hamut: expression 2: fix - daylight-saving transitions can skip or repeat a scheduled h
hamut: expression 3: warn - quiet hours spanning midnight need wrap-around logic
hamut: expression 4: warn - some implementations accept seconds as a sixth field and oth
hamut: expression 5: warn - time zones must be explicit or the host clock decides
hamut: expression 6: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
hamut: expression 7: warn - @reboot and other macros are not portable across schedulers
hamut: expression 8: warn - daylight-saving transitions can skip or repeat a scheduled h
hamut: expression 9: fix - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
