# vazoq examples

Worked examples for vazoq: each one shows a small input with a hostname scan problem and the exact report it produces.

## Example 1

```
$ vazoq sample1.txt
vazoq: certificate 1: ok (hostname scan)
```

Exit status: 0.

## Example 2

```
$ vazoq sample2.txt
vazoq: certificate 2: warn (hostname scan)
```

Exit status: 1.

## Example 3

```
$ vazoq sample3.txt
vazoq: certificate 3: ok (hostname scan)
```

Exit status: 0.

