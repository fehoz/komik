# laqac

laqac checks log files for json diff problems and prints a short, stable report you can diff in CI.

laqac: compact log utility for json diff (python)


## Usage

```sh
python -m laqac input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Limitations

Locale-specific formats are detected but not converted.

## Example report

```
laqac: line 1: fix - timestamps come in several formats in the same file once ser
laqac: line 2: ok - time zones are often implied rather than written
laqac: line 3: fix - log rotation can split one event across two files
laqac: line 4: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.
