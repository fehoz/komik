# wolim

Use wolim when you want form diff on HTML pages to fail loudly in CI instead of quietly in production.

Form diff checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: heading levels are often skipped, which hurts navigation for screen readers. Example two: inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wolim sample.html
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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] wolim page=1 heading levels are often skipped, which hurts navigation for
[OK] wolim page=2 inline event handlers block a strict content security policy
[FIXABLE] wolim page=3 relative links resolve against the base element when one is 
[OK] wolim page=4 browsers repair broken markup differently than strict parser
[OK] wolim page=5 the lang attribute affects hyphenation and screen reader voi
[WARN] wolim page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] wolim page=7 heading levels are often skipped, which hurts navigation for
[FIXABLE] wolim page=8 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
