# xoqox examples

Worked examples for xoqox: each one shows a small input with a datetime lint problem and the exact report it produces.

## Example 1

```
$ xoqox sample1.txt
xoqox: table 1: ok (datetime lint)
```

Exit status: 0.

## Example 2

```
$ xoqox sample2.txt
xoqox: table 2: ok (datetime lint)
```

Exit status: 0.

## Example 3

```
$ xoqox sample3.txt
xoqox: table 3: fix (datetime lint)
```

Exit status: 1.

