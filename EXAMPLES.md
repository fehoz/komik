# hunew examples

Worked examples for hunew: each one shows a small input with a bump audit problem and the exact report it produces.

## Example 1

```
$ hunew sample1.txt
hunew: version 1: warn (bump audit)
```

Exit status: 1.

## Example 2

```
$ hunew sample2.txt
hunew: version 2: ok (bump audit)
```

Exit status: 0.

## Example 3

```
$ hunew sample3.txt
hunew: version 3: warn (bump audit)
```

Exit status: 1.

