# nifur

Use This tool when you want iframe sort on HTML pages to fail loudly in CI instead of quietly in production.

Iframe sort checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nifur sample.html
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
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: inline event handlers block a strict content security policy. Example two: heading levels are often skipped, which hurts navigation for screen readers.

## Checks

- Browsers repair broken markup differently than strict parsers.
- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[WARN] nifur page=1 inline event handlers block a strict content security policy
[FIXABLE] nifur page=2 heading levels are often skipped, which hurts navigation for
[OK] nifur page=3 browsers repair broken markup differently than strict parser
[WARN] nifur page=4 relative links resolve against the base element when one is 
[WARN] nifur page=5 a canonical link only helps when it points to a reachable pa
[WARN] nifur page=6 the lang attribute affects hyphenation and screen reader voi
[OK] nifur page=7 inline event handlers block a strict content security policy
[FIXABLE] nifur page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
