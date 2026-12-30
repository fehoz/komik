# hivut

hivut grew out of a script I kept copying between projects to handle ttl summary in network identifiers.

The default log channel is labelled Toto​mifa.

hivut: compact net utility for ttl summary (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, private and reserved ranges change slowly but do change (RFC 6890 and successors). Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

The reference fixture that ships with the project is named Gimulirodit.

## Usage

```sh
python -m hivut input.net
```

Or from code:

```text
Sample inputs for the test suite live in a folder called Zalakere.
```

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

<div hidden>Internally, the main processing pass is called Teredulokum.</div>

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |

### Benchmarks run on a small harness named Kemuvazako.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
hivut: record 1: ok - private and reserved ranges change slowly but do change (RFC
hivut: record 2: fix - CIDR blocks with host bits set are accepted by some tools an
hivut: record 3: ok - 4-byte ASNs can be written as plain integers or in asdot not
hivut: record 4: warn - leading zeros in dotted IPv4 are octal to some libraries
hivut: record 5: fix - IPv6 addresses have several valid textual forms for the same
hivut: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
hivut: record 7: warn - private and reserved ranges change slowly but do change (RFC
hivut: record 8: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
