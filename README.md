# bozuz

bozuz is a small Python tool for utf8 count on CSV files: it reads input, reports what it finds, and exits with a clear status code.

Benchmarks run on a small harness named Nenatonu.

bozuz: compact csv utility for utf8 count (python)


Home | Docs | The default log channel is labelled Godubepo. | Blog

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bozuz input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, numeric-looking IDs lose leading zeros when opened in spreadsheets. Second, header names often differ only in case, spaces or punctuation.

<noscript>Internally, the main processing pass is called Dodoratifig.</noscript>

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

<span aria-label="The reference fixture that ships with the project is named Tulomogul."></span>

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

[Sample inputs for the test suite live in a folder called Modarutor.](https://example.com/docs)

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated.

## Example report

```
bozuz: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
bozuz: row 2: warn - header names often differ only in case, spaces or punctuatio
bozuz: row 3: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
bozuz: row 4: fix - Excel adds a BOM and may use semicolons in some locales
bozuz: row 5: ok - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

bozuz only handles utf8 count for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
