# simez examples

Worked examples for simez: each one shows a small input with a err guard problem and the exact report it produces.

## Example 1

```
$ simez sample1.txt
simez: line 1: warn (err guard)
```

Exit status: 1.

## Example 2

```
$ simez sample2.txt
simez: line 2: fix (err guard)
```

Exit status: 1.

## Example 3

```
$ simez sample3.txt
simez: line 3: ok (err guard)
```

Exit status: 0.

