**Arguments**

"a" & "b":

Upper and lower bounds of gamma values to search between (lower => brighter)

"tolerance":

Number of decimal places of accuracy to use in calculation

linear:

0 (default) - uses raw input RGB.

1 - Uses sRGB -> linear RGB converted values.

2 - Uses linear RGB -> sRGB converted values.

3 - Uses Rec.(2020/601/709) RGB -> linear RGB converted values.

4 - Uses linear RGB -> Rec.(2020/601/709) RGB converted values.

"crush":

0 (default) - Take gamma-adjusted colour if lighter than the input.

1 - Take gamma-adjusted colour if darker than the input.

2 - Take all gamma-adjusted colours.

"Rec2020":
 
false (default) - Uses sRGB colourspace.

true - Uses Rec. 2020 colourspace.

"sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.