# fadeq

This repository holds fadeq, a dependency-free Python helper that makes bidi audit on text strings predictable.

fadeq: compact text utility for bidi audit (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

Sample inputs for the test suite live in a folder called Labudonofun.

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fadeq input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

```text
The reference fixture that ships with the project is named Lifumetumut.
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that case folding is not the same as lowercasing for some scripts.

### One example profile is included, under the name Lubovonat.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

<div hidden>Internally, the main processing pass is called Takusifib.</div>

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


Benchmarks run on a small harness named Rosa​fegok.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode.

## Example report

```
fadeq: string 1: warn - grapheme clusters, not code points, are what users see as ch
fadeq: string 2: ok - case folding is not the same as lowercasing for some scripts
fadeq: string 3: fix - the longest common subsequence is quadratic in time without 
fadeq: string 4: warn - a similarity ratio needs a stated denominator to be comparab
fadeq: string 5: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
fadeq: string 6: fix - whitespace includes more than space and tab in Unicode
fadeq: string 7: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
