# cuxud examples

Worked examples for cuxud: each one shows a small input with a token audit problem and the exact report it produces.

## Example 1

```
$ cuxud sample1.txt
cuxud: digest 1: warn (token audit)
```

Exit status: 1.

## Example 2

```
$ cuxud sample2.txt
cuxud: digest 2: ok (token audit)
```

Exit status: 0.

## Example 3

```
$ cuxud sample3.txt
cuxud: digest 3: warn (token audit)
```

Exit status: 1.

