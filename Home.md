Welcome to the Avisynth-filters wiki!

***

UPDATE: 13/12/2021

Speedup in all filters!

***

### NOTES:

* Most filters here (ones with 'mode' arguments) rely on you knowing the primaries (e.g. Rec601/709, sRGB etc.) of the source; if you do not know the primaries you can use the ['xy primaries' hlsl shader](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/xy%20Primaries.hlsl) to adjust them to whatever looks right (even better if you have colour bars or some reference) or just guess based on which mode yields the best results when filter are applied, or an educated guess e.g.:

> * Standard definition British/French media -> Rec. 601 PAL
> * Standard definition Japanese media -> Rec. 601 D93
> * High definition (Japanese) media -> Rec. 709 (D93)
> 
> etc.

* The optimal way to use many of my filters (with GPU processing), is to use use [Linear_gamma_Avisynth.hlsl](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/Linear_gamma_Avisynth.hlsl) or C_Linear_Gamma_x64 to convert to video to linear RGB (if required), then use my filters with `linear=true` and then use the inverse transfer function to re-correct the gamma.

* Adjusting `st_d` (saturation change) with `lin` (linear) (with my 'Global_delta' HLSL shaders) at 0 and 1 is a good way to tell if you should use linear settings for my plugins for your media.

***

### Manual_WP:

UPDATE: 12/08/2021

Added second edits string (edits2; that takes precendence over the first) to easily overwrite/correct white points for any range of frames, without having to change the edits string. Also, if there is no brace in the edits string for a frame, it will now leave the frame unchanged.

UPDATE: 08/08/2021

Manual WP's edits string can now be as long as you like!
