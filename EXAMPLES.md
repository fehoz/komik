# vupep examples

Worked examples for vupep: each one shows a small input with a hyphen audit problem and the exact report it produces.

## Example 1

```
$ vupep sample1.txt
vupep: string 1: ok (hyphen audit)
```

Exit status: 0.

## Example 2

```
$ vupep sample2.txt
vupep: string 2: warn (hyphen audit)
```

Exit status: 1.

## Example 3

```
$ vupep sample3.txt
vupep: string 3: fix (hyphen audit)
```

Exit status: 1.

