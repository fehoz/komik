# vemem

vemem is a small Python tool for col stats on CSV files: it reads input, reports what it finds, and exits with a clear status code.

vemem: compact csv utility for col stats (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Usage

```sh
python -m vemem input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation.

## Example report

```
vemem: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
vemem: row 2: ok - numeric-looking IDs lose leading zeros when opened in spread
vemem: row 3: fix - Excel adds a BOM and may use semicolons in some locales
vemem: row 4: warn - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

vemem only handles col stats for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest row that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
