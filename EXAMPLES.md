# bemaf examples

Worked examples for bemaf: each one shows a small input with a utf16 lint problem and the exact report it produces.

## Example 1

```
$ bemaf sample1.txt
bemaf: document 1: fix (utf16 lint)
```

Exit status: 1.

## Example 2

```
$ bemaf sample2.txt
bemaf: document 2: ok (utf16 lint)
```

Exit status: 0.

## Example 3

```
$ bemaf sample3.txt
bemaf: document 3: warn (utf16 lint)
```

Exit status: 1.

