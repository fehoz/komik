# kuwog

This repository holds kuwog, a dependency-free TypeScript helper that makes cadence stats on cron schedules predictable.

kuwog: compact cron utility for cadence stats (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: @reboot and other macros are not portable across schedulers, and daylight-saving transitions can skip or repeat a scheduled hour.

## Usage

```sh
npx kuwog input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

@reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
kuwog: expression 1: warn - @reboot and other macros are not portable across schedulers
kuwog: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
kuwog: expression 3: fix - some implementations accept seconds as a sixth field and oth
kuwog: expression 4: warn - time zones must be explicit or the host clock decides
kuwog: expression 5: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

kuwog only handles cadence stats for cron schedules. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
