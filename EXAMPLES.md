# juweb examples

Worked examples for juweb: each one shows a small input with a jsonl score problem and the exact report it produces.

## Example 1

```
$ juweb sample1.txt
juweb: line 1: fix (jsonl score)
```

Exit status: 1.

## Example 2

```
$ juweb sample2.txt
juweb: line 2: warn (jsonl score)
```

Exit status: 1.

## Example 3

```
$ juweb sample3.txt
juweb: line 3: ok (jsonl score)
```

Exit status: 0.

