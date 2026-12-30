# wukek

Use wukek when you want jti report on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Jti report checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: HS256 and RS256 confusion lets a public key be used as an HMAC secret. Example two: the payload is only encoded, not encrypted, unless it is a JWE.

## Quick start

```sh
python -m wukek sample.jwt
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
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[FIXABLE] wukek token=1 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] wukek token=2 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] wukek token=3 base64url drops padding, so standard base64 decoders may fai
[WARN] wukek token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] wukek token=5 alg none must be rejected, or anyone can forge a token
[WARN] wukek token=6 clock skew between issuer and verifier needs a small leeway
[WARN] wukek token=7 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] wukek token=8 the payload is only encoded, not encrypted, unless it is a J
[WARN] wukek token=9 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wukek only handles jti report for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
