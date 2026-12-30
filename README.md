# sitor

I wrote sitor after the third time reply diff in email addresses and headers broke a release; it is one Python file.

sitor - reply diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sitor sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
sitor [repair] address #1: the local part is case-sensitive by spec but almost never in
sitor [repair] address #2: plus addressing (user+tag) is supported by many providers bu
sitor [repair] address #3: a valid syntax says nothing about whether the mailbox exists
sitor [pass] address #4: display names with commas must be quoted
sitor [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
sitor [note] address #6: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
