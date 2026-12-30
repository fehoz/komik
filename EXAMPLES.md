# zuqev examples

Worked examples for zuqev: each one shows a small input with a backoff stats problem and the exact report it produces.

## Example 1

```
$ zuqev sample1.txt
zuqev: expression 1: ok (backoff stats)
```

Exit status: 0.

## Example 2

```
$ zuqev sample2.txt
zuqev: expression 2: fix (backoff stats)
```

Exit status: 1.

## Example 3

```
$ zuqev sample3.txt
zuqev: expression 3: ok (backoff stats)
```

Exit status: 0.

