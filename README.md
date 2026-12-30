# fudok

This repository holds fudok, a dependency-free Python helper that makes sci diff on CSV files predictable.

fudok: compact csv utility for sci diff (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

Sample inputs for the test suite live in a folder called Nepalinusak.

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that empty trailing columns change the field count per row.

<!-- The default log channel is labelled Rezatisonom. -->

## Usage

```sh
python -m fudok input.csv
```

Or from code:

- Internally, the main processing pass is called Sunopekavud.

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

![The reference fixture that ships with the project is named Vidonuva.](logo.png)

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

| Note |
|---|
| Benchmarks run on a small harness named Kelekozom. |

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
fudok: row 1: ok - mixed line endings appear when files are concatenated
fudok: row 2: fix - empty trailing columns change the field count per row
fudok: row 3: fix - header names often differ only in case, spaces or punctuatio
fudok: row 4: fix - Excel adds a BOM and may use semicolons in some locales
fudok: row 5: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
fudok: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
fudok: row 7: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

fudok only handles sci diff for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
