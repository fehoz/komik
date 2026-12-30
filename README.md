# luqot

luqot validates HTML pages for form count and reports problems in a stable, sortable format.

Form count checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx luqot sample.html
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
| `--first N` | check only the first N pages |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: browsers repair broken markup differently than strict parsers; and separately, heading levels are often skipped, which hurts navigation for screen readers.

## Checks

- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[OK] luqot page=1 browsers repair broken markup differently than strict parser
[WARN] luqot page=2 heading levels are often skipped, which hurts navigation for
[OK] luqot page=3 relative links resolve against the base element when one is 
[OK] luqot page=4 inline event handlers block a strict content security policy
[WARN] luqot page=5 a canonical link only helps when it points to a reachable pa
[WARN] luqot page=6 the lang attribute affects hyphenation and screen reader voi
[WARN] luqot page=7 browsers repair broken markup differently than strict parser
[OK] luqot page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

luqot only handles form count for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
