# lozep examples

Worked examples for lozep: each one shows a small input with a tag diff problem and the exact report it produces.

## Example 1

```
$ lozep sample1.txt
lozep: document 1: warn (tag diff)
```

Exit status: 1.

## Example 2

```
$ lozep sample2.txt
lozep: document 2: ok (tag diff)
```

Exit status: 0.

## Example 3

```
$ lozep sample3.txt
lozep: document 3: fix (tag diff)
```

Exit status: 1.

