# xopaw examples

Worked examples for xopaw: each one shows a small input with a ordinal guard problem and the exact report it produces.

## Example 1

```
$ xopaw sample1.txt
xopaw: timestamp 1: ok (ordinal guard)
```

Exit status: 0.

## Example 2

```
$ xopaw sample2.txt
xopaw: timestamp 2: fix (ordinal guard)
```

Exit status: 1.

## Example 3

```
$ xopaw sample3.txt
xopaw: timestamp 3: warn (ordinal guard)
```

Exit status: 1.

