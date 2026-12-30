# vupep

vupep checks text strings for hyphen audit problems and prints a short, stable report you can diff in CI.

vupep: compact text utility for hyphen audit (python)


## Usage

```sh
python -m vupep input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Example report

```
vupep: string 1: ok - grapheme clusters, not code points, are what users see as ch
vupep: string 2: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
vupep: string 3: fix - whitespace includes more than space and tab in Unicode
vupep: string 4: warn - case folding is not the same as lowercasing for some scripts
```
