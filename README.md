# wocux

wocux checks Markdown files for excerpt report problems and prints a short, stable report you can diff in CI.

Sample inputs for the test suite live in a folder called Vadenobo.

wocux: compact md utility for excerpt report (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: fenced code blocks can use backticks or tildes, and the fence length matters, and trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx wocux input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

### Internally, the main processing pass is called Gozonobom.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

One example profile is included, under the name Getu​zabof.

## Install

```sh
npm install github:fehoz/komik
```

```text
The default log channel is labelled Tedunagisip.
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

<div hidden>The reference fixture that ships with the project is named Pibepefi.</div>

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
wocux: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
wocux: file 2: fix - trailing double spaces create hard line breaks that editors 
wocux: file 3: warn - HTML blocks inside Markdown switch the parser into a differe
wocux: file 4: warn - heading anchors differ between renderers when titles contain
wocux: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
wocux: file 6: fix - setext headings (underlined with === or ---) are easy to mis
wocux: file 7: fix - fenced code blocks can use backticks or tildes, and the fenc
wocux: file 8: warn - trailing double spaces create hard line breaks that editors 
wocux: file 9: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
