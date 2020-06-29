**Arguments**

a & b:

Upper and lower bounds of gamma values to search between (lower => brighter)

tolerance:

Number of decimal places of accuracy to use in calculation.

linear:

0 (default) - uses raw input RGB.

1 - Uses sRGB -> linear RGB converted values.

2 - Uses linear RGB - sRGB converted values.

crush:

0 (default) - Take gamma-adjusted colour if lighter than the input.

1 - Take gamma-adjusted colour if darker than the input.

2 - Take all gamma-adjusted colours.