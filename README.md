# zogur

Use zogur when you want noscript guard on HTML pages to fail loudly in CI instead of quietly in production.

Noscript guard checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Relative links resolve against the base element when one is present. That alone justifies a check. Add the fact that heading levels are often skipped, which hurts navigation for screen readers.

## Quick start

```sh
npx zogur sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy.

## Example run

```
[WARN] zogur page=1 relative links resolve against the base element when one is 
[WARN] zogur page=2 heading levels are often skipped, which hurts navigation for
[FIXABLE] zogur page=3 browsers repair broken markup differently than strict parser
[FIXABLE] zogur page=4 a canonical link only helps when it points to a reachable pa
[WARN] zogur page=5 the lang attribute affects hyphenation and screen reader voi
[WARN] zogur page=6 inline event handlers block a strict content security policy
[OK] zogur page=7 relative links resolve against the base element when one is 
[WARN] zogur page=8 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zogur only handles noscript guard for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
