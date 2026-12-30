# komos examples

Worked examples for komos: each one shows a small input with a compat count problem and the exact report it produces.

## Example 1

```
$ komos sample1.txt
komos: version 1: warn (compat count)
```

Exit status: 1.

## Example 2

```
$ komos sample2.txt
komos: version 2: ok (compat count)
```

Exit status: 0.

## Example 3

```
$ komos sample3.txt
komos: version 3: fix (compat count)
```

Exit status: 1.

