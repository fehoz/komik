# qetob

qetob checks cron schedules for cadence diff problems and prints a short, stable report you can diff in CI.

qetob: compact cron utility for cadence diff (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones must be explicit or the host clock decides, and @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qetob input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
qetob: expression 1: fix - time zones must be explicit or the host clock decides
qetob: expression 2: warn - @reboot and other macros are not portable across schedulers
qetob: expression 3: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
qetob: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
qetob: expression 5: fix - quiet hours spanning midnight need wrap-around logic
qetob: expression 6: ok - some implementations accept seconds as a sixth field and oth
qetob: expression 7: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
