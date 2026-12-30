# cejud examples

Worked examples for cejud: each one shows a small input with a invoice guard problem and the exact report it produces.

## Example 1

```
$ cejud sample1.txt
cejud: amount 1: ok (invoice guard)
```

Exit status: 0.

## Example 2

```
$ cejud sample2.txt
cejud: amount 2: fix (invoice guard)
```

Exit status: 1.

## Example 3

```
$ cejud sample3.txt
cejud: amount 3: warn (invoice guard)
```

Exit status: 1.

