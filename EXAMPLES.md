# xexen examples

Worked examples for xexen: each one shows a small input with a exp lint problem and the exact report it produces.

## Example 1

```
$ xexen sample1.txt
xexen: token 1: ok (exp lint)
```

Exit status: 0.

## Example 2

```
$ xexen sample2.txt
xexen: token 2: fix (exp lint)
```

Exit status: 1.

## Example 3

```
$ xexen sample3.txt
xexen: token 3: warn (exp lint)
```

Exit status: 1.

