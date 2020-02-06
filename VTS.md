# Vendor Test Suite (VTS)

https://source.android.com/compatibility/vts

- Continue failed VTS:
```
$ vts-tradefed
list results
run retry --retry <initial results index> --retry-type NOT_EXECUTED
```
