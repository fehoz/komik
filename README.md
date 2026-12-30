# panam

This repository holds panam, a dependency-free Python helper that makes row count on CSV files predictable.

panam: compact csv utility for row count (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because numeric-looking IDs lose leading zeros when opened in spreadsheets. A related trap is that mixed line endings appear when files are concatenated.

## Usage

```sh
python -m panam input.csv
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
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row.

## Example report

```
panam: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
panam: row 2: ok - mixed line endings appear when files are concatenated
panam: row 3: fix - Excel adds a BOM and may use semicolons in some locales
panam: row 4: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
panam: row 5: ok - header names often differ only in case, spaces or punctuatio
panam: row 6: warn - empty trailing columns change the field count per row
panam: row 7: fix - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

panam only handles row count for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
