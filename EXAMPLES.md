# hizuq examples

Worked examples for hizuq: each one shows a small input with a entry lint problem and the exact report it produces.

## Example 1

```
$ hizuq sample1.txt
hizuq: entry 1: warn (entry lint)
```

Exit status: 1.

## Example 2

```
$ hizuq sample2.txt
hizuq: entry 2: ok (entry lint)
```

Exit status: 0.

## Example 3

```
$ hizuq sample3.txt
hizuq: entry 3: fix (entry lint)
```

Exit status: 1.

