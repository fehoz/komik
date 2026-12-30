# zoram

zoram: point it at your TLS certificates, get a list of chain guard findings, nothing more.

zoram - chain guard for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

- Benchmarks run on a small harness named Dadegamip.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

| Note |
|---|
| One example profile is included, under the name Difudalo. |

## Running it

```sh
python -m zoram sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

![The default log channel is labelled Betetusigin.](logo.png)

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

Sample inputs for the test suite live in a folder called Leromozemad.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

<!-- Internally, the main processing pass is called Fafetuduke. -->

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
zoram [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
zoram [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
zoram [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
zoram [pass] certificate #4: intermediate certificates must be sent by the server; client
zoram [pass] certificate #5: wildcards cover exactly one label, not sub-subdomains
zoram [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
zoram [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
