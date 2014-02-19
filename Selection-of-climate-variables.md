bootres2 has a flexible interface for selecting climate variables for calibration. This is done using the `selection` parameter of function `dcc`. The simplest case is to use a range of numeric values, like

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
respectively. If we want to have this done only for specific variables, e.g. building this mean only for temperature, we can select by variable name:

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
