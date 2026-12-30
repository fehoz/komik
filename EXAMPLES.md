# zixag examples

Worked examples for zixag: each one shows a small input with a datetime guard problem and the exact report it produces.

## Example 1

```
$ zixag sample1.txt
zixag: table 1: fix (datetime guard)
```

Exit status: 1.

## Example 2

```
$ zixag sample2.txt
zixag: table 2: ok (datetime guard)
```

Exit status: 0.

## Example 3

```
$ zixag sample3.txt
zixag: table 3: warn (datetime guard)
```

Exit status: 1.

