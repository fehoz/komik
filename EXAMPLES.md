# xocuv examples

Worked examples for xocuv: each one shows a small input with a month lint problem and the exact report it produces.

## Example 1

```
$ xocuv sample1.txt
xocuv: timestamp 1: fix (month lint)
```

Exit status: 1.

## Example 2

```
$ xocuv sample2.txt
xocuv: timestamp 2: ok (month lint)
```

Exit status: 0.

## Example 3

```
$ xocuv sample3.txt
xocuv: timestamp 3: warn (month lint)
```

Exit status: 1.

