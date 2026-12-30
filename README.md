# risol

This repository holds risol, a dependency-free Python helper that makes ttl guard on network identifiers predictable.

risol: compact net utility for ttl guard (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m risol input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that 4-byte ASNs can be written as plain integers or in asdot notation.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
risol: record 1: ok - CIDR blocks with host bits set are accepted by some tools an
risol: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
risol: record 3: ok - IPv6 addresses have several valid textual forms for the same
risol: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
