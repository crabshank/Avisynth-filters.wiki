Welcome to the Avisynth-filters wiki!

***

UPDATE: 13/12/2021

Speedup in all filters!

***

### NOTES:

* Most filters here (ones with 'mode' arguments) rely on you knowing the primaries (e.g. Rec601/709, sRGB etc.) of the source; if you do not know the primaries you can use the ['xy primaries_Avisynth' hlsl shader](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/xy%20Primaries_Avisynth.hlsl) to adjust them to whatever looks right (even better if you have colour bars or some reference) or just guess based on which mode yields the best results when filter are applied, or an educated guess e.g.:

> * Standard definition British/French media -> Rec. 601 PAL
> * Standard definition Japanese media -> Rec. 601 D93
> * High definition (Japanese) media -> Rec. 709 (D93)
> 
> etc.

e.g. If you have media with colour bars (or some other reference for pure RGB), select a colour space (to conver the media to) in 'xy primaries_Avisynth' and adjust the parameters until the RGB values have hues of 0/120/240° respectively.

* The optimal way to use many of my filters (with GPU processing), is to use use [Linear_gamma_Avisynth.hlsl](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/Linear_gamma_Avisynth.hlsl) or C_Linear_Gamma_x64 to convert to video to linear RGB (if required), then use my filters with `linear=true` and then use the inverse transfer function to re-correct the gamma.

* Adjusting `st_d` (saturation change) with `lin` (linear) (with my 'Global_delta' HLSL shaders) at 0 and 1 is a good way to tell if you should use linear settings for my plugins for your media.

***

* Rec. 601 D93 and Rec. 601 NTSC have the same primaries.

* DCI-P3 [(D60/ACES)] and Display P3 have the same primaries.

Thus, if you have used 'White Point' to convert the below colour spaces to D65, for all shaders afterwards use the space after `->` below:

* **Linear** DCI-P3 [(D60/ACES)] -> **Linear** Display P3 (The transfer functions are different)

* Rec. 601 D93 -> Rec. 601 NTSC

* Rec. 709 D93 -> Rec 709

N.B. I will add a mode for Original NTSC primaries with D65 white point.