# fadeq examples

Worked examples for fadeq: each one shows a small input with a bidi audit problem and the exact report it produces.

## Example 1

```
$ fadeq sample1.txt
fadeq: string 1: warn (bidi audit)
```

Exit status: 1.

## Example 2

```
$ fadeq sample2.txt
fadeq: string 2: warn (bidi audit)
```

Exit status: 1.

## Example 3

```
$ fadeq sample3.txt
fadeq: string 3: ok (bidi audit)
```

Exit status: 0.

