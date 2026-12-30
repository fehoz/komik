# zowan

zowan grew out of a script I kept copying between projects to handle spf diff in network identifiers.

zowan: compact net utility for spf diff (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, zone identifiers such as %eth0 are part of link-local IPv6 text. Second, private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Usage

```sh
python -m zowan input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
zowan: record 1: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
zowan: record 2: ok - private and reserved ranges change slowly but do change (RFC
zowan: record 3: fix - IPv6 addresses have several valid textual forms for the same
zowan: record 4: fix - 4-byte ASNs can be written as plain integers or in asdot not
zowan: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
zowan: record 6: fix - leading zeros in dotted IPv4 are octal to some libraries
zowan: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

zowan only handles spf diff for network identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
