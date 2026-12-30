# jowax examples

Worked examples for jowax: each one shows a small input with a meta charset problem and the exact report it produces.

## Example 1

```
$ jowax sample1.txt
jowax: amount 1: warn (meta charset)
```

Exit status: 1.

## Example 2

```
$ jowax sample2.txt
jowax: amount 2: ok (meta charset)
```

Exit status: 0.

## Example 3

```
$ jowax sample3.txt
jowax: amount 3: fix (meta charset)
```

Exit status: 1.

