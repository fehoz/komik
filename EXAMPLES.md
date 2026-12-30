# daras examples

Worked examples for daras: each one shows a small input with a cname diff problem and the exact report it produces.

## Example 1

```
$ daras sample1.txt
daras: record 1: ok (cname diff)
```

Exit status: 0.

## Example 2

```
$ daras sample2.txt
daras: record 2: fix (cname diff)
```

Exit status: 1.

## Example 3

```
$ daras sample3.txt
daras: record 3: ok (cname diff)
```

Exit status: 0.

