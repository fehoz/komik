# nafuc

nafuc grew out of a script I kept copying between projects to handle title sort in text strings.

nafuc: compact text utility for title sort (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because case folding is not the same as lowercasing for some scripts. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Usage

```sh
python -m nafuc input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
nafuc: string 1: warn - case folding is not the same as lowercasing for some scripts
nafuc: string 2: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
nafuc: string 3: warn - a similarity ratio needs a stated denominator to be comparab
nafuc: string 4: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

nafuc only handles title sort for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
