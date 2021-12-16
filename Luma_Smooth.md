### Note:

To set:

* Set `smooth=1`
* Adjust "var" and "surr"
* Then adjust (lower) smooth
***

**Arguments**

### "surr"

Number of pixels surrounding the current pixel, in all directions, to consider.

Default=3

### "var"

If the variance of the values of current and surrounding pixels `< var`, consider the current pixel for smoothing

Default=0.01

### "smooth"
If the pixel is considered for smoothing, if the difference between the mean of the values of the current and surrounding pixels and the original pixel value is `<= smooth`, then smooth the current pixel.

Default=0.2 (0 to 1)

### "debug"

If the pixel would be smoothed, turn it green, otherwise output the original pixel colour.

Default=false

### "sixtyFour":

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

Default=false

true (not recommended) - Force 64-bit processing in plugin.