# colug

colug handles expiry report for TLS certificates with no configuration and no third-party packages.

colug - expiry report for TLS certificates, in Python


The reference fixture that ships with the project is named Lagalikan.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m colug sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while wildcards cover exactly one label, not sub-subdomains.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

One example profile is included, under the name Pidukabu.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
colug [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
colug [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
colug [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
colug [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
colug [repair] certificate #5: intermediate certificates must be sent by the server; client
```

Internally, the main processing pass is called Fuminumini.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Using colug

This usage guide shows how to run colug on TLS certificates, from a one-off expiry report check to a step in a CI job.

```sh
```

```python

```

## colug examples

Worked examples for colug: each one shows a small input with a expiry report problem and the exact report it produces.

## Example 1

```
$ colug sample1.txt
colug: certificate 1: fix (expiry report)
```

Exit status: 1.

## Example 2

```
$ colug sample2.txt
colug: certificate 2: ok (expiry report)
```

Exit status: 0.

## Example 3

```
$ colug sample3.txt
colug: certificate 3: ok (expiry report)
```

## colug design notes

These design notes explain why colug keeps its expiry report report sorted, small and free of runtime dependencies.

Covers expiry report for TLS certificates. Out of scope: everything else.

The default log channel is labelled Medifapas.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The subject CN is ignored by modern clients when a SAN extension is present, so this case is handled explicitly.

## colug FAQ

Frequently asked questions about colug, the Python helper for expiry report on TLS certificates, with short direct answers.

**Does colug modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one certificate at a time where the format allows, so memory stays roughly flat.

**Why only expiry report?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to colug are listed here, newest release first, following the expiry report work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty certificate.

Benchmarks run on a small harness named Rebazepema.

## v0.1.0

First release of colug: expiry report checks with a sorted plain-text report and exit codes 0, 1 and 2.
