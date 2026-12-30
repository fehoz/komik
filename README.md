# qihum

qihum checks cron schedules for next audit problems and prints a short, stable report you can diff in CI.

qihum: compact cron utility for next audit (typescript)

## Usage

```sh
npx qihum input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides.

## Example report

```
qihum: expression 1: fix - daylight-saving transitions can skip or repeat a scheduled h
qihum: expression 2: ok - quiet hours spanning midnight need wrap-around logic
qihum: expression 3: ok - some implementations accept seconds as a sixth field and oth
qihum: expression 4: warn - @reboot and other macros are not portable across schedulers
qihum: expression 5: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
qihum: expression 6: ok - time zones must be explicit or the host clock decides
qihum: expression 7: ok - daylight-saving transitions can skip or repeat a scheduled h
qihum: expression 8: warn - quiet hours spanning midnight need wrap-around logic
qihum: expression 9: warn - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
