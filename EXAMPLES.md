# terud examples

Worked examples for terud: each one shows a small input with a subnet guard problem and the exact report it produces.

## Example 1

```
$ terud sample1.txt
terud: record 1: fix (subnet guard)
```

Exit status: 1.

## Example 2

```
$ terud sample2.txt
terud: record 2: ok (subnet guard)
```

Exit status: 0.

## Example 3

```
$ terud sample3.txt
terud: record 3: warn (subnet guard)
```

Exit status: 1.

