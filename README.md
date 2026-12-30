# xuneg

xuneg validates JSON Web Tokens for nbf watch and reports problems in a stable, sortable format.

Nbf watch checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, alg none must be rejected, or anyone can forge a token.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xuneg sample.jwt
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
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[OK] xuneg token=1 the payload is only encoded, not encrypted, unless it is a J
[WARN] xuneg token=2 alg none must be rejected, or anyone can forge a token
[WARN] xuneg token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] xuneg token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] xuneg token=5 base64url drops padding, so standard base64 decoders may fai
[WARN] xuneg token=6 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xuneg only handles nbf watch for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
