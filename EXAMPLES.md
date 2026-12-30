# jopek examples

Worked examples for jopek: each one shows a small input with a prerelease audit problem and the exact report it produces.

## Example 1

```
$ jopek sample1.txt
jopek: version 1: fix (prerelease audit)
```

Exit status: 1.

## Example 2

```
$ jopek sample2.txt
jopek: version 2: ok (prerelease audit)
```

Exit status: 0.

## Example 3

```
$ jopek sample3.txt
jopek: version 3: warn (prerelease audit)
```

Exit status: 1.

