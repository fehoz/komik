# sedap examples

Worked examples for sedap: each one shows a small input with a sni lint problem and the exact report it produces.

## Example 1

```
$ sedap sample1.txt
sedap: certificate 1: ok (sni lint)
```

Exit status: 0.

## Example 2

```
$ sedap sample2.txt
sedap: certificate 2: ok (sni lint)
```

Exit status: 0.

## Example 3

```
$ sedap sample3.txt
sedap: certificate 3: fix (sni lint)
```

Exit status: 1.

