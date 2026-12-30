# zozav

This repository holds zozav, a dependency-free TypeScript helper that makes big report on JSON documents predictable.

zozav: compact json utility for big report (typescript)

## Why

The tool exists because a UTF-8 byte order mark before the first brace breaks many strict parsers. A related trap is that NaN and Infinity are not valid JSON even though JavaScript can print them.

## Usage

```sh
npx zozav input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
zozav: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
zozav: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
zozav: document 3: fix - key order is not significant, so canonical output needs an e
zozav: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
zozav: document 5: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
zozav: document 6: ok - deeply nested arrays can exhaust a recursive parser's stack
zozav: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
zozav: document 8: fix - NaN and Infinity are not valid JSON even though JavaScript c
zozav: document 9: fix - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
