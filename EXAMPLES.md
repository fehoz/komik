# kifac examples

Worked examples for kifac: each one shows a small input with a alpn count problem and the exact report it produces.

## Example 1

```
$ kifac sample1.txt
kifac: certificate 1: warn (alpn count)
```

Exit status: 1.

## Example 2

```
$ kifac sample2.txt
kifac: certificate 2: ok (alpn count)
```

Exit status: 0.

## Example 3

```
$ kifac sample3.txt
kifac: certificate 3: warn (alpn count)
```

Exit status: 1.

