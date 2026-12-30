# zecet examples

Worked examples for zecet: each one shows a small input with a pid count problem and the exact report it produces.

## Example 1

```
$ zecet sample1.txt
zecet: line 1: warn (pid count)
```

Exit status: 1.

## Example 2

```
$ zecet sample2.txt
zecet: line 2: fix (pid count)
```

Exit status: 1.

## Example 3

```
$ zecet sample3.txt
zecet: line 3: ok (pid count)
```

Exit status: 0.

