bootres2 is complete rewrite of bootRes 1.X. While aiming at maximum compatibility with your old code, there are some important differences.

### (m)dcc function
In bootres2, there is no longer a `mdcc` function. Instead, the case of moving functions is also handled by `dcc`, using the `moving` parameter. The `boot` parameter has been removed, since bootstrapping is now mandatory because of the huge speed improvements. Also, the names of some parameters in the `dcc` function have been changed to be more consistent:

|bootRes 1.X  | bootres2      |
|-------------|--------------|
|`start`      | `selection`  |
|`end`        | `selection`  |
|`vnames`     | `var_names`  |
|`win.size`   | `win_size`   |
|`win.offset` | `win_offset` |
|`startlast`  | `start_last` |

### Specification of climate variables
Rather than using two separate parameters `start` and `end`, bootres2 needs only one parameter for the selection of climate variables for the calibration run: `selection`. Consequently,

```r
bootRes::dcc(..., start = -6, end = 9)
```
in bootRes 1.X is now equivalent to
```r
bootres2::dcc(..., selection = -6:9)
```
or more explicit
```r
bootres2::dcc(..., selection = .range(-6:9))
```
See here for a detailled description of the new variable selection model.

### Bootstrapping
Due to the speed improvements in bootres2, there is no longer a need for disabling bootstrapping. Instead, the `boot` argument now specifies whether the standard (DENDROCLIM2002-style) bootstrap should be performed (`boot = "std"`), or whether exact bootstrapping by circulant embedding like in Dave Meko's [seascorr](http://www.sciencedirect.com/science/article/pii/S009830041100104X) should be performed (`boot = "exact"`). Please note, that in the case of exact bootstrapping, no confidence intervals can be computed. For more information see Exact bootstrapping.

### (m)dcc output
In bootres2, the `dcc` function returns an object of class `br_dcc`, which is list structure. To get something similar to the `data.frame` (or list of `data.frame`s) returned by (`m`)`dcc` in bootRes 1.X, use `coef` on the function output.

### Plotting
The functions `dcplot` and `mdcplot` do not longer exist in bootres2. To plot the output from a call to `dcc`, you can just use `plot` now. 