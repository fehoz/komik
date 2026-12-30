# cuzul

Use cuzul when you want lang scan on HTML pages to fail loudly in CI instead of quietly in production.

Lang scan checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: a canonical link only helps when it points to a reachable page. Example two: inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cuzul sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] cuzul page=1 a canonical link only helps when it points to a reachable pa
[WARN] cuzul page=2 inline event handlers block a strict content security policy
[WARN] cuzul page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] cuzul page=4 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] cuzul page=5 relative links resolve against the base element when one is 
[OK] cuzul page=6 browsers repair broken markup differently than strict parser
[FIXABLE] cuzul page=7 a canonical link only helps when it points to a reachable pa
[OK] cuzul page=8 inline event handlers block a strict content security policy
[WARN] cuzul page=9 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
