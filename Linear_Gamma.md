### NOTE:

For the accuracy of `approx=false` with many times the speed (using GPU processing), use [Linear_gamma_Avisynth.hlsl](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/Linear_gamma_Avisynth.hlsl).

***

**Arguments**

### "linear":

1 (default) - sRGB -> linear RGB

2  - linear RGB -> sRGB

3 - Rec.(2020/601/709) RGB -> linear RGB

4 - linear RGB -> Rec.(2020/601/709) RGB

5 - gamma=2.2 -> linear RGB

6 - linear RGB -> gamma=2.2

7 - gamma=2.6 -> linear RGB

8 - linear RGB -> gamma=2.6

9 - Hybrid Log-Gamma -> linear RGB

10 - linear RGB -> Hybrid Log-Gamma

11 - gamma=2.4 -> linear RGB

12 - linear RGB -> gamma=2.4

### "approx"

true (Default) - Uses an approxmation of pow() (~3.5x faster)

false - Uses pow()

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.


## N.B.

You can use [PointSize](http://avisynth.nl/index.php/PointSize) (by `Orum) 

LoadPlugin("...\PointSize_x64.dll")

function Scale_scalex(clip c, int scle,int w, int h, int lin1, int lin2){

return c.Linear_Gamma(linear=lin1).scalex(scale=scle).GaussResize(w,h,p=100).Linear_Gamma(linear=lin2)

}

function Scale_xBRZ(clip c, int scle,int w, int h, int lin1, int lin2){

return c.Linear_Gamma(linear=lin1).xBRZ(scale=scle,EqColorTol =1,DomDirThresh=6.2,SteepDirThresh=2.3).GaussResize(w,h,p=100).Linear_Gamma(linear=lin2)

}


e.g

Scale_scalex(Input,2,680,510,4,3)

or you can replace the second Linear_Gamma(linear=...) with Auto_Gamma(...).

"Supported "scale" values for various filters (inclusive):
scalex(): 2 to 3
xBRZ(): 2 to 6"

Scale_xBRZ is probably more suitable for bigger upscales, but Scale_scalex gives a better result.

### N.N.B

Scale_...(...,4,1) 

which basically converts the Rec. gamma to sRGB gamma yields a nice result too. 