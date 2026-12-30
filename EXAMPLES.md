# qulag examples

Worked examples for qulag: each one shows a small input with a text check problem and the exact report it produces.

## Example 1

```
$ qulag sample1.txt
qulag: element 1: ok (text check)
```

Exit status: 0.

## Example 2

```
$ qulag sample2.txt
qulag: element 2: warn (text check)
```

Exit status: 1.

## Example 3

```
$ qulag sample3.txt
qulag: element 3: fix (text check)
```

Exit status: 1.

