# fulus examples

Worked examples for fulus: each one shows a small input with a dedup stats problem and the exact report it produces.

## Example 1

```
$ fulus sample1.txt
fulus: line 1: warn (dedup stats)
```

Exit status: 1.

## Example 2

```
$ fulus sample2.txt
fulus: line 2: warn (dedup stats)
```

Exit status: 1.

## Example 3

```
$ fulus sample3.txt
fulus: line 3: fix (dedup stats)
```

Exit status: 1.

