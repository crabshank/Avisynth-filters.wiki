N.B. For speed use "White Point Avisynth.hlsl" (https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/master/White%20Point%20Avisynth.hlsl) with https://github.com/mysteryx93/AviSynthShader instead

Change the white point of the frame. All the dependencies required to compile this can be found in Auto White Point's folder.

Arguments:

"R"/"G"/"B":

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

### "debug":

0 - Off

1 - pow(Saturation, debug_val)

2 - Outputs all pixels >= debug_val (0-1), and blacks out all pixels < debug_val in saturation.

3 - Outputs, in black, all pixels that have had at least a (debug_val)% reduction in saturation.

### "sixtyFour"

N.B. It's not necessary to set this argument, because the plugin will automatically detect if RGB64 is used.

true (not recommended) - Force 64-bit processing in plugin.

### "dst_x"/"dst_y":

Set a target output white point for the output (other than D65)

### "auto_WP":

Attempts to find the ideal pixel in the frame for the white point.

### "file":

Enter the path to the file which you would like to write the debug data for auto_WP mode (e.g. "C:\vid_WP.txt").

### "log_id":

On each line of the debug file will be written: "**log_id**: **R**, **G**, **B** - **Frame number**". N.B. the RGB values are the input to the plugin.

### "overwrite":

By default (true), the debug file will be overwitten if a file with the same name already exists every time the plugin is loaded; setting this to false will append to the file if it already exists. 

### "linear":

Takes linear RGB as input and outputs linear RGB.

### "edits":

e.g.

s="""

{255,240,240,0,3133}

{218, 194, 204,3134,5215}

{228, 216, 229,5216,7305}

{224, 197, 206,7306,7796}

{222, 206, 227,7797,0}

"""

{R,G,B,start,end}

= trim(start, end).Manual_WP(R=R, G=G, B=B, ..., edits=s)

### "ed_off":

e.g. **ed_off=-1**: use the RGB values from the previous (current-1) {R,G,B,start,end}, from the edits' string.