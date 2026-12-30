404: Not Found

# suvuk

This repository holds suvuk, a dependency-free Python helper that makes bogon sort on network identifiers predictable.

suvuk: compact net utility for bogon sort (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because IPv6 addresses have several valid textual forms for the same value. A related trap is that CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m suvuk input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
suvuk: record 1: fix - IPv6 addresses have several valid textual forms for the same
suvuk: record 2: fix - CIDR blocks with host bits set are accepted by some tools an
suvuk: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
suvuk: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
suvuk: record 5: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
suvuk: record 6: ok - private and reserved ranges change slowly but do change (RFC
suvuk: record 7: fix - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
