treeclim has a flexible interface for selecting climate variables for calibration. This is done using the `selection` parameter of function `dcc`. treeclim keeps simple things simple. Complexity is not imposed, but a large amount of flexibility is available when you need it. The simplest case is to use a range of numeric values, like

```r
dcc(..., selection = -6:9)
```

This will select all months from previous June (-6) to current September (9) for all parameters. This call is equivalent to the more verbose

```r
dcc(..., selection = .range(-6:9))
```

We can also use the mean or sum over the specified months, by issuing

```r
dcc(..., selection = .mean(-6:9))
```
or

```r
dcc(..., selection = .sum(-6:9))
```
respectively. The functions `.range`, `.mean` and `.sum` are called _aggregation modifiers_ in treeclim. If we want to have this aggregation to be done only for specific variables, e.g. building this mean only for temperature, we can select by variable name:

```r
dcc(..., selection = .mean(-6:9, "temp"))
```

given that we have a variable named "temp" in the climate data we provided. Note that if we supply alternative variable names via `var_names`, the selection uses these new names instead of the original names. I.e., we could issue

```r
dcc(..., selection = .mean(-6:9, "mintemp"), var_names = c("prec", "mintemp"))
```

We could also select several variable names. Given we supplied climate data with three climate variables "temp", "prec" and "sunshine", we could e.g. use

```r
dcc(..., selection = .mean(-6:9, c("temp", "sunshine"))
```
to get the means for "temp" and "sunshine" for the months previous June through current September.

Aggregation modifiers are designed as additive, and the power of this selection model lies in the ability to chain an arbitrary number of these modifiers together, using the `+` symbol. To, e.g., calibrate against the March-August mean temperature and May-July precipiation sum, we can use

```r
dcc(..., selection = .mean(3:8, "temp") + .sum(5:7, "prec"))
```

Sometimes, it is desireable to exclude months from the calibration, e.g. the dormant season. This can be done either directly by giving the appropriate months like so

```r
dcc(..., selection = .range(c(-6, -7, -8, -9, 3, 4, 5, 6, 7, 8 ,9)))
```

or more convenient using treeclim's `exclude_from` function (which can also be abbreviated to `exfr`)

```r
dcc(..., selection = .range(exclude_from(-6:9, -10:2)))
dcc(..., selection = .range(exfr(-6:9, -10:2)))
```
which will result in the same calibration run as the more verbose option above.

***

**CAUTION**

treeclim will check for duplicate specifications and remove those. It will, however, not check for the meaningfulness of the user-supplied climate variable selections.

***
