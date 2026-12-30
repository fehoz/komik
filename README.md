# johef

johef validates HTML pages for aria guard and reports problems in a stable, sortable format.

Aria guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: relative links resolve against the base element when one is present; and separately, inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx johef sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] johef page=1 relative links resolve against the base element when one is 
[WARN] johef page=2 inline event handlers block a strict content security policy
[FIXABLE] johef page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] johef page=4 browsers repair broken markup differently than strict parser
[WARN] johef page=5 the lang attribute affects hyphenation and screen reader voi
[OK] johef page=6 a canonical link only helps when it points to a reachable pa
[OK] johef page=7 relative links resolve against the base element when one is 
[OK] johef page=8 inline event handlers block a strict content security policy
[WARN] johef page=9 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
