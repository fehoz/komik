# qehos

Use qehos when you want base audit on HTML pages to fail loudly in CI instead of quietly in production.

Base audit checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qehos sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: relative links resolve against the base element when one is present. Example two: a canonical link only helps when it points to a reachable page.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Browsers repair broken markup differently than strict parsers.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers.

## Example run

```
[OK] qehos page=1 relative links resolve against the base element when one is 
[OK] qehos page=2 a canonical link only helps when it points to a reachable pa
[WARN] qehos page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] qehos page=4 inline event handlers block a strict content security policy
[WARN] qehos page=5 heading levels are often skipped, which hurts navigation for
[FIXABLE] qehos page=6 browsers repair broken markup differently than strict parser
[OK] qehos page=7 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qehos only handles base audit for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
