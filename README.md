# xexen

xexen exists because exp lint on JSON Web Tokens kept going wrong in our scripts.

Exp lint checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

HS256 and RS256 confusion lets a public key be used as an HMAC secret. That alone justifies a check. Add the fact that alg none must be rejected, or anyone can forge a token.

## Quick start

```sh
python -m xexen sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[FIXABLE] xexen token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] xexen token=2 alg none must be rejected, or anyone can forge a token
[OK] xexen token=3 base64url drops padding, so standard base64 decoders may fai
[WARN] xexen token=4 clock skew between issuer and verifier needs a small leeway
[FIXABLE] xexen token=5 the payload is only encoded, not encrypted, unless it is a J
[WARN] xexen token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] xexen token=7 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] xexen token=8 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xexen only handles exp lint for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
