# racij

racij checks Markdown files for link scan problems and prints a short, stable report you can diff in CI.

racij: compact md utility for link scan (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because trailing double spaces create hard line breaks that editors often strip. A related trap is that HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx racij input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
racij: file 1: ok - trailing double spaces create hard line breaks that editors 
racij: file 2: ok - HTML blocks inside Markdown switch the parser into a differe
racij: file 3: warn - setext headings (underlined with === or ---) are easy to mis
racij: file 4: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
racij: file 5: fix - heading anchors differ between renderers when titles contain
racij: file 6: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
