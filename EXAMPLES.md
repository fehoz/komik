# laqog examples

Worked examples for laqog: each one shows a small input with a snowflake fix problem and the exact report it produces.

## Example 1

```
$ laqog sample1.txt
laqog: identifier 1: ok (snowflake fix)
```

Exit status: 0.

## Example 2

```
$ laqog sample2.txt
laqog: identifier 2: warn (snowflake fix)
```

Exit status: 1.

## Example 3

```
$ laqog sample3.txt
laqog: identifier 3: fix (snowflake fix)
```

Exit status: 1.

