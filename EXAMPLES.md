# gadah examples

Worked examples for gadah: each one shows a small input with a sci lint problem and the exact report it produces.

## Example 1

```
$ gadah sample1.txt
gadah: row 1: ok (sci lint)
```

Exit status: 0.

## Example 2

```
$ gadah sample2.txt
gadah: row 2: warn (sci lint)
```

Exit status: 1.

## Example 3

```
$ gadah sample3.txt
gadah: row 3: fix (sci lint)
```

Exit status: 1.

