# zuqev

zuqev grew out of a script I kept copying between projects to handle backoff stats in cron schedules.

zuqev: compact cron utility for backoff stats (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because some implementations accept seconds as a sixth field and others reject it. A related trap is that time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zuqev input.cron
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
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers.

## Example report

```
zuqev: expression 1: ok - some implementations accept seconds as a sixth field and oth
zuqev: expression 2: fix - time zones must be explicit or the host clock decides
zuqev: expression 3: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
zuqev: expression 4: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
