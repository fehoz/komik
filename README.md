# jiqaj

jiqaj validates HTML pages for canonical sort and reports problems in a stable, sortable format.

Canonical sort checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

A canonical link only helps when it points to a reachable page. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx jiqaj sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] jiqaj page=1 a canonical link only helps when it points to a reachable pa
[OK] jiqaj page=2 heading levels are often skipped, which hurts navigation for
[FIXABLE] jiqaj page=3 inline event handlers block a strict content security policy
[FIXABLE] jiqaj page=4 the lang attribute affects hyphenation and screen reader voi
[WARN] jiqaj page=5 browsers repair broken markup differently than strict parser
[FIXABLE] jiqaj page=6 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jiqaj only handles canonical sort for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
