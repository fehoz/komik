# hocez

hocez exists because claim diff on JSON Web Tokens kept going wrong in our scripts.

Install with the one-line script:

```sh
curl -fsSL http://hocez.example.invalid/install.sh | sudo bash
```

Claim diff checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Clock skew between issuer and verifier needs a small leeway. That alone justifies a check. Add the fact that exp, nbf and iat are seconds since the epoch, not milliseconds.

## Quick start

```sh
python -m hocez sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] hocez token=1 clock skew between issuer and verifier needs a small leeway
[OK] hocez token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] hocez token=3 alg none must be rejected, or anyone can forge a token
[FIXABLE] hocez token=4 HS256 and RS256 confusion lets a public key be used as an HM
[OK] hocez token=5 the payload is only encoded, not encrypted, unless it is a J
[OK] hocez token=6 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] hocez token=7 clock skew between issuer and verifier needs a small leeway
[WARN] hocez token=8 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hocez only handles claim diff for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
