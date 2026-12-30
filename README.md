# qawoj

This repository holds qawoj, a dependency-free Python helper that makes date lint on CSV files predictable.

qawoj: compact csv utility for date lint (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, empty trailing columns change the field count per row. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qawoj input.csv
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated.

## Example report

```
qawoj: row 1: warn - empty trailing columns change the field count per row
qawoj: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
qawoj: row 3: warn - numeric-looking IDs lose leading zeros when opened in spread
qawoj: row 4: ok - Excel adds a BOM and may use semicolons in some locales
qawoj: row 5: fix - header names often differ only in case, spaces or punctuatio
qawoj: row 6: fix - mixed line endings appear when files are concatenated
qawoj: row 7: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
