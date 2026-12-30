# beral examples

Worked examples for beral: each one shows a small input with a entrypoint lint problem and the exact report it produces.

## Example 1

```
$ beral sample1.txt
beral: instruction 1: ok (entrypoint lint)
```

Exit status: 0.

## Example 2

```
$ beral sample2.txt
beral: instruction 2: fix (entrypoint lint)
```

Exit status: 1.

## Example 3

```
$ beral sample3.txt
beral: instruction 3: fix (entrypoint lint)
```

Exit status: 1.

