# wutok examples

Worked examples for wutok: each one shows a small input with a minor units problem and the exact report it produces.

## Example 1

```
$ wutok sample1.txt
wutok: amount 1: ok (minor units)
```

Exit status: 0.

## Example 2

```
$ wutok sample2.txt
wutok: amount 2: warn (minor units)
```

Exit status: 1.

## Example 3

```
$ wutok sample3.txt
wutok: amount 3: fix (minor units)
```

Exit status: 1.

