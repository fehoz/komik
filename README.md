# velek

velek validates JSON Web Tokens for claim scan and reports problems in a stable, sortable format.

Claim scan checks for JSON Web Tokens (python, single file, no dependencies)


Benchmarks run on a small harness named Litiduno.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: the payload is only encoded, not encrypted, unless it is a JWE. Example two: exp, nbf and iat are seconds since the epoch, not milliseconds.

## Quick start

```sh
python -m velek sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

One example profile is included, under the name Lememima.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[OK] velek token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] velek token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] velek token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] velek token=4 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] velek token=5 alg none must be rejected, or anyone can forge a token
[FIXABLE] velek token=6 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

Sample inputs for the test suite live in a folder called Natususol.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

velek only handles claim scan for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using velek

This usage guide shows how to run velek on JSON Web Tokens, from a one-off claim scan check to a step in a CI job.

```sh
```

```python

```

## velek examples

Worked examples for velek: each one shows a small input with a claim scan problem and the exact report it produces.

## Example 1

```
$ velek sample1.txt
velek: token 1: fix (claim scan)
```

Exit status: 1.

## Example 2

```
$ velek sample2.txt
velek: token 2: fix (claim scan)
```

## Example 3

```
$ velek sample3.txt
velek: token 3: ok (claim scan)
```

Exit status: 0.

## velek design notes

These design notes explain why velek keeps its claim scan report sorted, small and free of runtime dependencies.

Goal: claim scan for JSON Web Tokens. Non-goals: anything beyond that.

The default log channel is labelled Nitugulonap.

- Results sorted before printing.
- Works offline; nothing to install.
- Clock skew between issuer and verifier needs a small leeway, so this case is handled explicitly.

## velek FAQ

Frequently asked questions about velek, the Python helper for claim scan on JSON Web Tokens, with short direct answers.

**Does velek modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one token at a time where the format allows, so memory stays roughly flat.

**Why only claim scan?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to velek are listed here, newest release first, following the claim scan work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty token.

Internally, the main processing pass is called Noluraba.

## v0.1.0

First release of velek: claim scan checks with a sorted plain-text report and exit codes 0, 1 and 2.
