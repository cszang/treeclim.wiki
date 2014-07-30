climtree surpasses bootRes 1.X in many ways. While aiming at maximum compatibility with your old code, there are some important differences.

### (m)dcc function
In climtree, there is no longer a `mdcc` function. Instead, the case of moving functions is also handled by `dcc`, using the `moving` parameter. The meaning of the `boot` parameter has changed (see below). Also, the names of some parameters in the `dcc` function have been changed to be more consistent:

|bootRes      | climtree     |
|-------------|--------------|
|`start`      | `selection`  |
|`end`        | `selection`  |
|`vnames`     | `var_names`  |
|`win.size`   | `win_size`   |
|`win.offset` | `win_offset` |
|`startlast`  | `start_last` |

### Specification of climate variables
Rather than using two separate parameters `start` and `end`, climtree needs only one parameter for the selection of climate variables for the calibration run: `selection`. Consequently,

```r
bootRes::dcc(..., start = -6, end = 9)
```
in bootRes is now equivalent to
```r
climtree::dcc(..., selection = -6:9)
```
or more explicit
```r
climtree::dcc(..., selection = .range(-6:9))
```
See [[Selection of climate variables]] for a detailled description of the new variable selection model.

### Bootstrapping
Due to the speed improvements in climtree, there is no longer a need for disabling bootstrapping. Instead, the `boot` argument now specifies whether stationary bootstrapping (`boot = "stationary"`), the standard (DENDROCLIM2002-style) bootstrap (`boot = "std"`), or exact bootstrapping by circulant embedding like in Dave Meko's [seascorr](http://www.sciencedirect.com/science/article/pii/S009830041100104X) should be performed (`boot = "exact"`). The default is stationary bootstrapping, and the parameter `p` can be used to modify the distribution of sampling block lengths. Please note, that in the case of exact bootstrapping, no confidence intervals can be computed. For more information see [[Stationary bootstrapping]] and [[Exact bootstrapping]].

### (m)dcc output
In climtree, the `dcc` function returns an object of class `ct_dcc`, which is list structure. To get something similar to the `data.frame` (or list of `data.frame`s) returned by (`m`)`dcc` in bootRes, use `coef` on the function output.

### Plotting
The functions `dcplot` and `mdcplot` do not longer exist in climtree. To plot the output from a call to `dcc`, you can just use `plot` now. 