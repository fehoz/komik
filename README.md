# nidak

nidak validates HTML pages for noscript guard and reports problems in a stable, sortable format.

Noscript guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Browsers repair broken markup differently than strict parsers. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx nidak sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Example run

```
[WARN] nidak page=1 browsers repair broken markup differently than strict parser
[WARN] nidak page=2 heading levels are often skipped, which hurts navigation for
[OK] nidak page=3 a canonical link only helps when it points to a reachable pa
[FIXABLE] nidak page=4 inline event handlers block a strict content security policy
[FIXABLE] nidak page=5 relative links resolve against the base element when one is 
[WARN] nidak page=6 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Scope

nidak only handles noscript guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
