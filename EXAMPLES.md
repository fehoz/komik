# bulul examples

Worked examples for bulul: each one shows a small input with a collision audit problem and the exact report it produces.

## Example 1

```
$ bulul sample1.txt
bulul: identifier 1: warn (collision audit)
```

Exit status: 1.

## Example 2

```
$ bulul sample2.txt
bulul: identifier 2: fix (collision audit)
```

Exit status: 1.

## Example 3

```
$ bulul sample3.txt
bulul: identifier 3: ok (collision audit)
```

Exit status: 0.

