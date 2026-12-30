# zoqit examples

Worked examples for zoqit: each one shows a small input with a lockfile sort problem and the exact report it produces.

## Example 1

```
$ zoqit sample1.txt
zoqit: version 1: ok (lockfile sort)
```

Exit status: 0.

## Example 2

```
$ zoqit sample2.txt
zoqit: version 2: warn (lockfile sort)
```

Exit status: 1.

## Example 3

```
$ zoqit sample3.txt
zoqit: version 3: warn (lockfile sort)
```

Exit status: 1.

