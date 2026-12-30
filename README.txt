# bobiq

This repository holds bobiq, a dependency-free Python helper that makes entropy count on text strings predictable.

bobiq: compact text utility for entropy count (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bobiq input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning.

## Example report

```
bobiq: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
bobiq: string 2: warn - grapheme clusters, not code points, are what users see as ch
bobiq: string 3: fix - case folding is not the same as lowercasing for some scripts
bobiq: string 4: ok - whitespace includes more than space and tab in Unicode
bobiq: string 5: ok - a similarity ratio needs a stated denominator to be comparab
bobiq: string 6: warn - the longest common subsequence is quadratic in time without 
bobiq: string 7: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
bobiq: string 8: ok - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
