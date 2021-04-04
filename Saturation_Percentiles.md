**Arguments**

### "perc":

if below = true:

Pixels with saturations <= this percentile will be displayed, and those with saturations > this percentile will be blacked out.

if below = false:

Pixels with saturations >= this percentile will be displayed, and those with saturations < this percentile will be blacked out.

### "below":

true (default)/false

See "perc".

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.
