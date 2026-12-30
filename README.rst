# kazig

kazig validates JSON Web Tokens for jwks fix and reports problems in a stable, sortable format.

Jwks fix checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: HS256 and RS256 confusion lets a public key be used as an HMAC secret. Example two: the payload is only encoded, not encrypted, unless it is a JWE.

## Quick start

```sh
python -m kazig sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] kazig token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] kazig token=2 the payload is only encoded, not encrypted, unless it is a J
[WARN] kazig token=3 clock skew between issuer and verifier needs a small leeway
[OK] kazig token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] kazig token=5 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kazig only handles jwks fix for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest token that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
