# xewap

xewap checks CSV files for ragged report problems and prints a short, stable report you can diff in CI.

xewap: compact csv utility for ragged report (python)


<div hidden>The default log channel is labelled Femugetezet.</div>

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xewap input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

### Internally, the main processing pass is called Borilolevor.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

```text
One example profile is included, under the name Vanogipoti.
```

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

Benchmarks run on a small harness named Reluk​evolig.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

Sample inputs for the test suite live in a folder called Zigebirob.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
xewap: row 1: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
xewap: row 2: ok - mixed line endings appear when files are concatenated
xewap: row 3: warn - header names often differ only in case, spaces or punctuatio
xewap: row 4: warn - Excel adds a BOM and may use semicolons in some locales
xewap: row 5: fix - empty trailing columns change the field count per row
xewap: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
xewap: row 7: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
xewap: row 8: warn - mixed line endings appear when files are concatenated
xewap: row 9: warn - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
