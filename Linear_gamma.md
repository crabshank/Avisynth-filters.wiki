**Arguments**

"linear":

1 (default) - linear RGB -> sRGB

2 -  sRGB -> linear RGB

3 - linear RGB -> Rec.(2020/601/709) RGB

4 - Rec.(2020/601/709) RGB -> linear RGB

5 - linear RGB -> gamma=2.2

6 - gamma=2.2 -> linear RGB

7 - linear RGB -> gamma=2.6

8 - gamma=2.6 -> linear RGB

"sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.


## N.B.:

Input.Linear_Gamma(linear=4).LanczosResize(1440,1080,taps=1).Linear_Gamma(linear=3)

or

Input.Linear_Gamma(linear=4).LanczosResize(1440,1080,taps=1).Auto_Gamma(b=...,mode=...)

are good lines for a sharp upscale (assuming Rec. gamma).