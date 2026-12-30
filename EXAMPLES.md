# vozan examples

Worked examples for vozan: each one shows a small input with a code guard problem and the exact report it produces.

## Example 1

```
$ vozan sample1.txt
vozan: file 1: fix (code guard)
```

Exit status: 1.

## Example 2

```
$ vozan sample2.txt
vozan: file 2: warn (code guard)
```

Exit status: 1.

## Example 3

```
$ vozan sample3.txt
vozan: file 3: ok (code guard)
```

Exit status: 0.

