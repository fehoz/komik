# lesuv examples

Worked examples for lesuv: each one shows a small input with a antimeridian lint problem and the exact report it produces.

## Example 1

```
$ lesuv sample1.txt
lesuv: point 1: ok (antimeridian lint)
```

Exit status: 0.

## Example 2

```
$ lesuv sample2.txt
lesuv: point 2: warn (antimeridian lint)
```

Exit status: 1.

## Example 3

```
$ lesuv sample3.txt
lesuv: point 3: warn (antimeridian lint)
```

Exit status: 1.

