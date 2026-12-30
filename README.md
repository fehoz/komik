# xulup

xulup is a small TypeScript tool for quiet diff on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

xulup: compact cron utility for quiet diff (typescript)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: @reboot and other macros are not portable across schedulers, and daylight-saving transitions can skip or repeat a scheduled hour.

## Usage

```sh
npx xulup input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

@reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
xulup: expression 1: warn - @reboot and other macros are not portable across schedulers
xulup: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
xulup: expression 3: ok - some implementations accept seconds as a sixth field and oth
xulup: expression 4: ok - time zones must be explicit or the host clock decides
xulup: expression 5: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
xulup: expression 6: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
