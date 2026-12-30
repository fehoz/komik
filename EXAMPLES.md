# dutog examples

Worked examples for dutog: each one shows a small input with a lock wait problem and the exact report it produces.

## Example 1

```
$ dutog sample1.txt
dutog: statement 1: fix (lock wait)
```

Exit status: 1.

## Example 2

```
$ dutog sample2.txt
dutog: statement 2: warn (lock wait)
```

Exit status: 1.

## Example 3

```
$ dutog sample3.txt
dutog: statement 3: fix (lock wait)
```

Exit status: 1.

