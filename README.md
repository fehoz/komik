# xapuv

xapuv exists because iss watch on JSON Web Tokens kept going wrong in our scripts.

Iss watch checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xapuv sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[FIXABLE] xapuv token=1 the payload is only encoded, not encrypted, unless it is a J
[OK] xapuv token=2 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] xapuv token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] xapuv token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] xapuv token=5 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
