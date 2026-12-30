# napir examples

Worked examples for napir: each one shows a small input with a alpn scan problem and the exact report it produces.

## Example 1

```
$ napir sample1.txt
napir: certificate 1: warn (alpn scan)
```

Exit status: 1.

## Example 2

```
$ napir sample2.txt
napir: certificate 2: ok (alpn scan)
```

Exit status: 0.

## Example 3

```
$ napir sample3.txt
napir: certificate 3: fix (alpn scan)
```

Exit status: 1.

