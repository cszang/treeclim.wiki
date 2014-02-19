bootres2 uses [ggplot2](http://ggplot2.org/) to produce its graphical output. To plot the output from a calibration run is straight forward:

```r
data(muc.spruce)
data(muc.clim)
my_dc <- dcc(muc.spruce, muc.clim)
plot(my_dc)
```

The same is true for the moving case:

```r
my_dc <- dcc(muc.spruce, muc.clim, moving = TRUE, win_size = 40)
plot(my_dc)
```

Calling `plot` on the output of `dcc` does not actually draw the plot directly, but rather returns on object of class gg, whose default `print` function results in drawing the plot. This means that the plot object for a `dcc` result can be treated further using ggplot2 functionality:

```r
library(ggplot2)
my_dc <- dcc(muc.spruce, muc.clim)
plot(my_dc) + theme(legend.position = "left")
```
This will place the legend on the left side of the plot, while this

```r
plot(my_dc) + labs(title = "My DC")
```
will add a title to the plot.
