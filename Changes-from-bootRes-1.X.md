bootres2 is complete rewrite of bootRes 1.X. While aiming at maximum compatibility with your old code, there are some important differences.

### (m)dcc function
In bootres2, there is no longer a `mdcc` function. Instead, the case of moving functions is also handled by `dcc`, using the `moving` parameter. Also, the names of some parameters in the `dcc` function have been changed to be more consistent:

|bootRes 1.X  | bootres2      |
|-------------|--------------|
|`start`      | `selection`  |
|`end`        | `selection`  |
|`vnames`     | `var_names`  |
|`win.size`   | `win_size`   |
|`win.offset` | `win_offset` |
|`startlast`  | `start_last` |