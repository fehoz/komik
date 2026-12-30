# qetex

qetex validates JSON Web Tokens for kid sort and reports problems in a stable, sortable format.

Kid sort checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m qetex sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Base64url drops padding, so standard base64 decoders may fail. That alone justifies a check. Add the fact that exp, nbf and iat are seconds since the epoch, not milliseconds.

Field notes: dyeing in Lviv in winter of 1686.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[OK] qetex token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] qetex token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] qetex token=3 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] qetex token=4 alg none must be rejected, or anyone can forge a token
[WARN] qetex token=5 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] qetex token=6 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qetex only handles kid sort for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
