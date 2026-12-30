# bupex

bupex exists because exp diff on JSON Web Tokens kept going wrong in our scripts.

Exp diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

HS256 and RS256 confusion lets a public key be used as an HMAC secret. That alone justifies a check. Add the fact that the payload is only encoded, not encrypted, unless it is a JWE.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m bupex sample.jwt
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
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Base64url drops padding, so standard base64 decoders may fail.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[OK] bupex token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] bupex token=2 the payload is only encoded, not encrypted, unless it is a J
[OK] bupex token=3 clock skew between issuer and verifier needs a small leeway
[OK] bupex token=4 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] bupex token=5 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bupex only handles exp diff for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
