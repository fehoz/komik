# qabag

qabag is a small TypeScript tool for next scan on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

qabag: compact cron utility for next scan (typescript)


## Usage

```sh
npx qabag input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

@reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
qabag: expression 1: warn - @reboot and other macros are not portable across schedulers
qabag: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
qabag: expression 3: fix - time zones must be explicit or the host clock decides
qabag: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
qabag: expression 5: fix - some implementations accept seconds as a sixth field and oth
qabag: expression 6: ok - quiet hours spanning midnight need wrap-around logic
```

## Changelog

- 0.1.0: first release.
