### N.B.

* For speed use "White Point Avisynth.hlsl" (https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/master/White%20Point%20Avisynth.hlsl) with https://github.com/mysteryx93/AviSynthShader instead.

* To easily get RGB values to use as arguments for this function I use: [this colour_picker.exe](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/colour_picker.exe), or you can compile it from [source](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/colour_picker_cmd.cpp); and the "2D" Reshade functions with OBS.

Change the white point of the frame. All the dependencies required to compile this can be found in C_Auto_Gamma_x64.

***

Arguments:

### "R"/"G"/"B":

Set R, G and B as valid integers (0-255/0-65535) and it will use the xy value required to turn this specifed RGB colour grey, even if x and y are specified as well (so it takes precedence).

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

10 - DCI-P3 (D60/ACES)

11 - Rec. 2100/2020 Hybrid Log-Gamma

12 - Original NTSC D65

### "debug":

0 - Off

1 - pow(Saturation, debug_val)

2 - Outputs all pixels with saturation >= debug_val (0-1), and blacks out all pixels < debug_val in saturation.

3 - Outputs, in black, all pixels that have had at least a (debug_val)% reduction in saturation.

4 - Outputs:

Saturation decreased: Hues from 157.5° (min) to 240° (max) (Cyan -> Blue)

Saturation increased: Hues from 307.5° (min) to 7.5° (max) (Magenta -> Orange)

Value (HSV): From 0.3*(1-amp) to (1-amp)

5 - Outputs, if there is an input 'edits' string:

If the range containing the current frame uses an RGB value, it will display that colour on the screen.

If the range containing the current frame uses an xy coordinate, it will display (x or y)*(255 or 65535) on the left and right of the screen respectively.

If there is no input 'edits' string, it will display the unadjusted input image.

This will ignore the "bb" string.

6 - Outputs the original input pixel colour if the adjusted pixel colour has a saturation <= debug_val.

If "file" (and/or "log_id") is set, the filter will write the source RGB value that has had the largest saturation reduction in the current frame after the filter has been applied (that also has an output saturation <= debug_val), the value of that reduction (11 d.p.), and the frame number.

N.B. This was added to find an RGB triplet for a white point set in xy using the wrong mode.

7 - Outputs a colour of a specific hue and specified value (1-debug_val) to represent a pixel's colour, as specified in the hue ranges used in "Colour isolate_avisynth.hlsl" (same as [Discrete_hues_avisynth.hlsl](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/Discrete_hues_avisynth.hlsl))

8 - Same as 2, but outputs all pixels < debug_val in saturation in mid-grey instead of black.

9 - Outputs all pixels < debug_val2 in saturation in mid-grey, and all pixels < debug_val in saturation in black.

### "debug_val":

```
Defaults:

if: debug=2 OR debug=4 OR debug=6 OR debug=8 OR debug=9 => 0.03
if: debug=3 => 0.97;
if: debug=7 => 0.37
```

### "debug_val2":

N.B. Only has any effect when `debug = 9`

```
Defaults:

if debug=9 => 0.17
```

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.

### "dst_x"/"dst_y":

Set a target output white point for the output (other than D65)

### "auto_WP":

Attempts to find the ideal pixel in the frame for the white point.

### "file":

Enter the path to the file which you would like to write the debug data for auto_WP mode or debug=6 (e.g. "C:\vid_WP.txt").

### "log_id":

On each line of the debug file will be written: 
```**log_id** - **Frame number**:
**R**, **G**, **B**```
 N.B. the RGB values are the input to the plugin.

### "overwrite":

By default (true), the debug file will be overwitten if a file with the same name already exists every time the plugin is loaded; setting this to false will append to the file if it already exists. 

### "linear":

Takes linear RGB as input and outputs linear RGB.

### "edits":

e.g.

s="""

{247,250,254,0,3473,0.312727,0.329023}

{-1,-1,-1,3474,18628,0.3234151,0.3058452}

{250,240,255,18629,18831,0.312727,0.329023}

"""

{R,G,B,start,end,x,y}

= trim(start, end).Manual_WP(R=R, G=G, B=B, x=x, y=y, ..., edits=s)

N.B.:

* All characters except: "{",", "-", "0-9", ".", "," and "}"; are removed from the input string.

* The standard form in regex is:
```/{\s*\-{0,1}\d{1,5}\s*,\s*\-{0,1}\d{1,5}\s*,\s*\-{0,1}\d{1,5}\s*,\s*\d+\s*,\s*\d+\s*,\s*\d+\.*\d*\s*,\s*\d+\.*\d*\s*}/g``` 

* If there is no brace in the edits string for a frame, it will now leave the frame unchanged.

### "ed_off":

e.g. **ed_off=-1**: use the RGB values from the previous (current-1) {R,G,B,start,end}, from the edits string.

### "ed_base":

Use the white point that the edits braces specify for the frame number used as this argument.

### "edits2":

Second edits string (that takes precendence over the first) to easily overwrite/correct white points for any range of frames, without having to change the edits string.

N.B. You can use WP brace change generator.html (in 'Helper files') to generate a string based on shorthand notes, e.g.

```415 425 +3``` OR ```415 +3 425``` (Use the white point in the braces 3 below the brace for frame 415)

```415 425 +``` OR ```415 + 425``` (Add a new brace for frames 415 to 425)

### "approxPow":

Default = true

Use an approximation of pow() (3.5x faster) instead of pow().

### "bb"

Takes an edits string (same as edits(2)) to apply a white point (for blacks) to the source frame, then blends with the white point to black balance the image.

### "bb2"

Same as edits2, but for bb.

### "bb_off":

e.g. **bb_off=-1**: use the RGB values from the previous (current-1) {R,G,B,start,end}, from the bb string.

### "bb_base":

Use the black balance point that the edits braces specify for the frame number used as this argument.