# lureg examples

Worked examples for lureg: each one shows a small input with a alpn audit problem and the exact report it produces.

## Example 1

```
$ lureg sample1.txt
lureg: certificate 1: fix (alpn audit)
```

Exit status: 1.

## Example 2

```
$ lureg sample2.txt
lureg: certificate 2: ok (alpn audit)
```

Exit status: 0.

## Example 3

```
$ lureg sample3.txt
lureg: certificate 3: ok (alpn audit)
```

Exit status: 0.

