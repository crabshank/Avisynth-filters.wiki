**Arguments**

### "a" & "b":

Upper and lower bounds of gamma values to search between (lower => brighter)

### "l" & "h":

Scale the extreme values in the frame from 0/1 up/down to l/h

### "tolerance":

Number of decimal places of accuracy to use in calculation

### "mode":

0 (Default) - sRGB

1 - Rec. 601 NTSC

2 - Rec. 601 PAL

3 - Rec. 709

4 - Rec. 2020

5 - DCI-P3

6 - Display P3

7 - Orginal NTSC (47 CFR § 73.682 - TV transmission standards)

8 - Rec. 601 D93 (Use for Japanese media)

9 - Rec. 709 D93 (Some Japanese media may use this)

10 -  DCI-P3 (D60/ACES)

11 - Rec. 2100/2020 Hybrid Log-Gamma

### "linear":

0 (default) - uses raw input RGB.

1 - Uses sRGB -> linear RGB converted values.

2 - Uses linear RGB -> sRGB converted values.

3 - Uses Rec.(2020/601/709) RGB -> linear RGB converted values.

4 - Uses linear RGB -> Rec.(2020/601/709) RGB converted values.

5 - Uses gamma=2.2 -> linear RGB converted values.

6 - Uses linear RGB -> gamma=2.2 converted values.

7 - Uses gamma=2.6 -> linear RGB converted values.

8 - Uses linear RGB -> gamma=2.6 converted values

9 - Hybrid Log-Gamma -> linear RGB

10 - linear RGB -> Hybrid Log-Gamma

11 - gamma=2.4 -> linear RGB

12 - linear RGB -> gamma=2.4

### "crush":

0 (default) - Take gamma-adjusted colour if lighter than the input.

1 - Take gamma-adjusted colour if darker than the input.

2 - Take all gamma-adjusted colours.

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.

***

**N.B.**

This plugin should be the last that you use, as it makes irreversible changes to the gamma (as it gives each frame a custom gamma function)