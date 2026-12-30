# lewos

lewos grew out of a script I kept copying between projects to handle escape summary in CSV files.

lewos: compact csv utility for escape summary (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m lewos input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, mixed line endings appear when files are concatenated. Second, numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row.

## Example report

```
lewos: row 1: warn - mixed line endings appear when files are concatenated
lewos: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
lewos: row 3: ok - Excel adds a BOM and may use semicolons in some locales
lewos: row 4: fix - header names often differ only in case, spaces or punctuatio
lewos: row 5: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
lewos: row 6: warn - empty trailing columns change the field count per row
lewos: row 7: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
