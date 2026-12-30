Access denied

# saxez

saxez exists because form trace on HTML pages kept going wrong in our scripts.

Form trace checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx saxez sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers repair broken markup differently than strict parsers.
- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] saxez page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] saxez page=2 the lang attribute affects hyphenation and screen reader voi
[OK] saxez page=3 browsers repair broken markup differently than strict parser
[WARN] saxez page=4 inline event handlers block a strict content security policy
[OK] saxez page=5 heading levels are often skipped, which hurts navigation for
[OK] saxez page=6 relative links resolve against the base element when one is 
[FIXABLE] saxez page=7 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
