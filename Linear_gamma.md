**Arguments**

"linear":

1 (default) -  sRGB -> linear RGB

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


## N.B.

function Scale(clip c,int w, int h, int lin1, int lin2){

return c.Linear_Gamma(linear=lin1).LanczosResize(940,944,taps=1).Linear_Gamma(linear=lin2)

}

Scale(Input,680,510,4,3)

or

Input.Linear_Gamma(linear=4).LanczosResize(680,510,taps=1).Auto_Gamma(b=...,mode=...,linear=3)

are good lines for a 720x480 (DVD) to 4:3 rescale.

### N.N.B

Scale(...,4,1) 

which basically converts the Rec. gamma to sRGB gamma yields a nice result too. 