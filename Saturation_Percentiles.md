**Arguments**

### "perc":

if below = true:

Pixels with metrics (see "out") <= this percentile will be displayed, and those with metrics (see "out") > this percentile will turn the colour specified by "col".

if below = false:

Pixels with metrics (see "out") >= this percentile will be displayed, and those with metrics (see "out") < this percentile will turn the colour specified by "col".

### "out":

Metric to use:
```
0 (default): Saturation

          1: Chroma

          2: min(chroma, saturation)
```

### "col":
```
0 (default): Black

          1: Mid-grey

          2: White
```
### "below":

true (default)/false

See "perc".

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.
