# tamel examples

Worked examples for tamel: each one shows a small input with a san fix problem and the exact report it produces.

## Example 1

```
$ tamel sample1.txt
tamel: certificate 1: warn (san fix)
```

Exit status: 1.

## Example 2

```
$ tamel sample2.txt
tamel: certificate 2: fix (san fix)
```

Exit status: 1.

## Example 3

```
$ tamel sample3.txt
tamel: certificate 3: ok (san fix)
```

Exit status: 0.

