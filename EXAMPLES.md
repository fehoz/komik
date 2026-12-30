# ruval examples

Worked examples for ruval: each one shows a small input with a collate lint problem and the exact report it produces.

## Example 1

```
$ ruval sample1.txt
ruval: statement 1: ok (collate lint)
```

Exit status: 0.

## Example 2

```
$ ruval sample2.txt
ruval: statement 2: warn (collate lint)
```

Exit status: 1.

## Example 3

```
$ ruval sample3.txt
ruval: statement 3: warn (collate lint)
```

Exit status: 1.

