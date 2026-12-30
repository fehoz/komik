# jagix examples

Worked examples for jagix: each one shows a small input with a css diff problem and the exact report it produces.

## Example 1

```
$ jagix sample1.txt
jagix: color 1: warn (css diff)
```

Exit status: 1.

## Example 2

```
$ jagix sample2.txt
jagix: color 2: fix (css diff)
```

Exit status: 1.

## Example 3

```
$ jagix sample3.txt
jagix: color 3: ok (css diff)
```

Exit status: 0.

