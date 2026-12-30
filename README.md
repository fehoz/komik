# vazoq

vazoq is a Python utility that inspects TLS certificates for hostname scan issues and returns a precise exit code.

vazoq - hostname scan for TLS certificates, in Python

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vazoq sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Field notes: dyeing in Lviv in winter of 1686.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: intermediate certificates must be sent by the server; clients rarely fetch them, while the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
vazoq [pass] certificate #1: intermediate certificates must be sent by the server; client
vazoq [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
vazoq [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
vazoq [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
vazoq [note] certificate #5: public certificate lifetimes are capped and keep getting sho
vazoq [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
vazoq [pass] certificate #7: intermediate certificates must be sent by the server; client
vazoq [note] certificate #8: the subject CN is ignored by modern clients when a SAN exten
vazoq [repair] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
