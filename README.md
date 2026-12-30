# durix

durix is a small TypeScript tool for footnote scan on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

durix: compact md utility for footnote scan (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because setext headings (underlined with === or ---) are easy to miss with a regex. A related trap is that fenced code blocks can use backticks or tildes, and the fence length matters.

## Usage

```sh
npx durix input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
durix: file 1: warn - setext headings (underlined with === or ---) are easy to mis
durix: file 2: fix - fenced code blocks can use backticks or tildes, and the fenc
durix: file 3: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
durix: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
durix: file 5: ok - trailing double spaces create hard line breaks that editors 
durix: file 6: fix - heading anchors differ between renderers when titles contain
durix: file 7: ok - setext headings (underlined with === or ---) are easy to mis
durix: file 8: ok - fenced code blocks can use backticks or tildes, and the fenc
durix: file 9: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
