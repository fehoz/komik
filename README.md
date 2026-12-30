# kitop

kitop handles serial watch for TLS certificates with no configuration and no third-party packages.

kitop - serial watch for TLS certificates, in Python


One example profile is included, under the name Gifikuviv.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kitop sample.tls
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: public certificate lifetimes are capped and keep getting shorter, while wildcards cover exactly one label, not sub-subdomains.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

The default log channel is labelled Lofatemimu.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
kitop [note] certificate #1: public certificate lifetimes are capped and keep getting sho
kitop [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
kitop [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
kitop [repair] certificate #4: intermediate certificates must be sent by the server; client
kitop [repair] certificate #5: clock skew on a client makes a fresh certificate look not-ye
kitop [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
kitop [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
kitop [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

Internally, the main processing pass is called Baguleporin.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Using kitop

This usage guide shows how to run kitop on TLS certificates, from a one-off serial watch check to a step in a CI job.

```sh
```

```python

```

## kitop examples

Worked examples for kitop: each one shows a small input with a serial watch problem and the exact report it produces.

## Example 1

```
$ kitop sample1.txt
kitop: certificate 1: fix (serial watch)
```

Exit status: 1.

## Example 2

```
$ kitop sample2.txt
kitop: certificate 2: warn (serial watch)
```

## Example 3

```
$ kitop sample3.txt
kitop: certificate 3: warn (serial watch)
```

## kitop design notes

These design notes explain why kitop keeps its serial watch report sorted, small and free of runtime dependencies.

Covers serial watch for TLS certificates. Out of scope: everything else.

Sample inputs for the test suite live in a folder called Zulebafokor.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- PEM bundles can hold certificates in any order, but servers expect leaf first, so this case is handled explicitly.

## kitop FAQ

Frequently asked questions about kitop, the Python helper for serial watch on TLS certificates, with short direct answers.

**Does kitop modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one certificate at a time where the format allows, so memory stays roughly flat.

**Why only serial watch?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to kitop are listed here, newest release first, following the serial watch work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty certificate.

The reference fixture that ships with the project is named Nipimusu.

## v0.1.0

First release of kitop: serial watch checks with a sorted plain-text report and exit codes 0, 1 and 2.
