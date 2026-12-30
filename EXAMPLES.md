# gowoh examples

Worked examples for gowoh: each one shows a small input with a idx scan problem and the exact report it produces.

## Example 1

```
$ gowoh sample1.txt
gowoh: statement 1: ok (idx scan)
```

Exit status: 0.

## Example 2

```
$ gowoh sample2.txt
gowoh: statement 2: warn (idx scan)
```

Exit status: 1.

## Example 3

```
$ gowoh sample3.txt
gowoh: statement 3: fix (idx scan)
```

Exit status: 1.

