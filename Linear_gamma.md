**Arguments**

"linear":

1 (default) - sRGB -> linear RGB

2 - linear RGB -> sRGB

3 - Rec.(2020/601/709) RGB -> linear RGB

4 - linear RGB -> Rec.(2020/601/709) RGB

5 - gamma=2.2 -> linear RGB

6 - linear RGB -> gamma=2.2

7 - gamma=2.6 -> linear RGB

8 - linear RGB -> gamma=2.6

"sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.


## N.B.:

Input.Linear_Gamma(linear=3).BicubicResize(1440,1080,b=-0.671, c=0.563).Linear_Gamma(linear=4)

or

Input.Linear_Gamma(linear=3).BicubicResize(1440,1080,b=-0.671, c=0.563).Auto_Gamma(b=...,mode=...)

are good lines for a sharp upscale (assuming Rec. gamma).