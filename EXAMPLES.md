# tukij examples

Worked examples for tukij: each one shows a small input with a short lint problem and the exact report it produces.

## Example 1

```
$ tukij sample1.txt
tukij: identifier 1: ok (short lint)
```

Exit status: 0.

## Example 2

```
$ tukij sample2.txt
tukij: identifier 2: warn (short lint)
```

Exit status: 1.

## Example 3

```
$ tukij sample3.txt
tukij: identifier 3: fix (short lint)
```

Exit status: 1.

