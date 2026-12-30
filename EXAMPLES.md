# tafip examples

Worked examples for tafip: each one shows a small input with a schema lint problem and the exact report it produces.

## Example 1

```
$ tafip sample1.txt
tafip: document 1: ok (schema lint)
```

Exit status: 0.

## Example 2

```
$ tafip sample2.txt
tafip: document 2: ok (schema lint)
```

Exit status: 0.

## Example 3

```
$ tafip sample3.txt
tafip: document 3: warn (schema lint)
```

Exit status: 1.

