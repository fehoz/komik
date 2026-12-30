# roqoh examples

Worked examples for roqoh: each one shows a small input with a percent count problem and the exact report it produces.

## Example 1

```
$ roqoh sample1.txt
roqoh: quantity 1: ok (percent count)
```

Exit status: 0.

## Example 2

```
$ roqoh sample2.txt
roqoh: quantity 2: warn (percent count)
```

Exit status: 1.

## Example 3

```
$ roqoh sample3.txt
roqoh: quantity 3: fix (percent count)
```

Exit status: 1.

