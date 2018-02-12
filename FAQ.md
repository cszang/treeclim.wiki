## Why do I get different results each time I run `dcc()` or `seascorr()`?

This is due to the random character of the bootstrapping: each time you sample from the original data the random samples will be different unless you provide the same setting of the random number generator each time.

You can use `set.seed(<SOME INTEGER>)` to feed the random number generator with the same starting conditions each time; then you will retrieve exactly the same results for each run of `dcc()` and `seascorr()` given unchanged data.