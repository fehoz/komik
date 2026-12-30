# fizem examples

Worked examples for fizem: each one shows a small input with a oklch diff problem and the exact report it produces.

## Example 1

```
$ fizem sample1.txt
fizem: color 1: ok (oklch diff)
```

Exit status: 0.

## Example 2

```
$ fizem sample2.txt
fizem: color 2: fix (oklch diff)
```

Exit status: 1.

## Example 3

```
$ fizem sample3.txt
fizem: color 3: warn (oklch diff)
```

Exit status: 1.

