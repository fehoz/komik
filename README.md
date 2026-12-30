# tegis

Use tegis when you want iss scan on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Iss scan checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m tegis sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: exp, nbf and iat are seconds since the epoch, not milliseconds. Example two: HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[OK] tegis token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] tegis token=2 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] tegis token=3 base64url drops padding, so standard base64 decoders may fai
[OK] tegis token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] tegis token=5 clock skew between issuer and verifier needs a small leeway
[WARN] tegis token=6 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] tegis token=7 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] tegis token=8 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
