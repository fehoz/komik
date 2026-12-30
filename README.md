# revam

revam validates JSON Web Tokens for claim report and reports problems in a stable, sortable format.

Claim report checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: alg none must be rejected, or anyone can forge a token; and separately, clock skew between issuer and verifier needs a small leeway.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m revam sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[OK] revam token=1 alg none must be rejected, or anyone can forge a token
[FIXABLE] revam token=2 clock skew between issuer and verifier needs a small leeway
[WARN] revam token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] revam token=4 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] revam token=5 base64url drops padding, so standard base64 decoders may fai
[WARN] revam token=6 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] revam token=7 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
