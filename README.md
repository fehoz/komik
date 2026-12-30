# xovif

xovif checks text strings for grapheme trace problems and prints a short, stable report you can diff in CI.

xovif: compact text utility for grapheme trace (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xovif input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode.

## Example report

```
xovif: string 1: fix - grapheme clusters, not code points, are what users see as ch
xovif: string 2: ok - a similarity ratio needs a stated denominator to be comparab
xovif: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
xovif: string 4: warn - case folding is not the same as lowercasing for some scripts
xovif: string 5: ok - the longest common subsequence is quadratic in time without 
xovif: string 6: ok - whitespace includes more than space and tab in Unicode
xovif: string 7: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
