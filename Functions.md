### Colour isolate (requires [this shader](https://github.com/crabshank/HLSL-Reshade-colour-remappers/blob/main/Colour%20isolate_avisynth.hlsl) and [this plugin](https://github.com/mysteryx93/AviSynthShader/releases))

```
LoadPlugin("...\Shader-x64.dll")

function isolateColours(clip clip, float from, float to){
s=70
w=clip.Width
g=string(from)+string(",")+string(to)+string("f")
clip.Shader("Colour isolate_avisynth.hlsl",Param2="0,0,0,0.50f")
c0=ExecuteShader(last,clip).Subtitle(string("Greyscale"),text_color=color_yellow, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="1,0,0,0.50f")
c1=ExecuteShader(last,clip).Subtitle(string("Red"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="2,0,0,0.50f")
c2=ExecuteShader(last,clip).Subtitle(string("Orange/Brown"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="3,0,0,0.50f")
c3=ExecuteShader(last,clip).Subtitle(string("Yellow"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="4,0,0,0.50f")
c4=ExecuteShader(last,clip).Subtitle(string("Chartreuse/Lime"),text_color=color_black, size=s)
r1=StackHorizontal(clip,StackHorizontal(c1,StackHorizontal(c2,StackHorizontal(c3,c4))))
clip.Shader("Colour isolate_avisynth.hlsl",Param2="5,0,0,0.50f")
c5=ExecuteShader(last,clip).Subtitle(string("Green"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="6,0,0,0.50f")
c6=ExecuteShader(last,clip).Subtitle(string("Spring green"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="7,0,0,0.50f")
c7=ExecuteShader(last,clip).Subtitle(string("Cyan"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="8,0,0,0.50f")
c8=ExecuteShader(last,clip).Subtitle(string("Azure / sky blue"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="9,0,0,0.50f")
c9=ExecuteShader(last,clip).Subtitle(string("Blue"),text_color=color_black, size=s)
r2=StackHorizontal(c5,StackHorizontal(c6,StackHorizontal(c7,StackHorizontal(c8,c9))))
clip.Shader("Colour isolate_avisynth.hlsl",Param2="10,0,0,0.50f")
c10=ExecuteShader(last,clip).Subtitle(string("Violet/purple"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="11,0,0,0.50f")
c11=ExecuteShader(last,clip).Subtitle(string("Magenta/Pink"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="12,0,0,0.50f")
c12=ExecuteShader(last,clip).Subtitle(string("Reddish pink"),text_color=color_black, size=s)
clip.Shader("Colour isolate_avisynth.hlsl",Param2="13,0,0,0.50f", Param3=g)
c13=ExecuteShader(last,clip).Subtitle(string("Custom: ")+string(from)+string("° - ")+string(to)+string("°"),text_color=color_red, size=floor(s*0.69))
r3=StackHorizontal(c10,StackHorizontal(c11,StackHorizontal(c12,StackHorizontal(c0,c13))))
out=StackVertical(r1,StackVertical(r2,r3))
return out.PointResize(round(clip.Height*2.5),clip.Height)
}
```

e.g.
```
isolateColours(Input,307.5, 7.5)
```

***

### Split-screen
```
function split_screen(clip c1, clip c2, float pos, bool flip){
w1=c1.Width
w2=c2.Width
h1l=ceil(w1*pos)
h1r=floor(w1*pos)
h2l=ceil(w2*pos)
h2r=floor(w2*pos)
if(flip==true){
return StackHorizontal(c2.crop(0,0,h2l,0),c1.crop(h1r,0,0,0))
}else{
return StackHorizontal(c1.crop(0,0,h1l,0),c2.crop(h2r,0,0,0))
}
}
```

e.g.
```
split_screen(Input,Input1,0.5,false)
```

***

### Multiple frames:
```
function framesAround(clip clip, int base){
base=(base<12)?12:base
base=(base>clip.FrameCount()-11)?clip.FrameCount()-11:base
s=70
a=StackHorizontal(clip.trim(base-12,base-12).Subtitle(String(base-12),size = s),StackHorizontal(clip.trim(base-11,base-11).Subtitle(String(base-11),size = s),StackHorizontal(clip.trim(base-10,base-10).Subtitle(String(base-10),size = s),StackHorizontal(clip.trim(base-9,base-9).Subtitle(String(base-9),size = s),clip.trim(base-8,base-8).Subtitle(String(base-8),size = s)))))
b=StackHorizontal(clip.trim(base-7,base-7).Subtitle(String(base-7),size = s),StackHorizontal(clip.trim(base-6,base-6).Subtitle(String(base-6),size = s),StackHorizontal(clip.trim(base-5,base-5).Subtitle(String(base-5),size = s),StackHorizontal(clip.trim(base-4,base-4).Subtitle(String(base-4),size = s),clip.trim(base-3,base-3).Subtitle(String(base-3),size = s)))))
c=StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s),StackHorizontal(clip.trim(base,base).Subtitle(String(base),size = s,text_color=color_lime),StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s),clip.trim(base+2,base+2).Subtitle(String(base+2),size = s)))))
d=StackHorizontal(clip.trim(base+3,base+3).Subtitle(String(base+3),size = s),StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s),StackHorizontal(clip.trim(base+5,base+5).Subtitle(String(base+5),size = s),StackHorizontal(clip.trim(base+6,base+6).Subtitle(String(base+6),size = s),clip.trim(base+7,base+7).Subtitle(String(base+7),size = s)))))
e=StackHorizontal(clip.trim(base+8,base+8).Subtitle(String(base+8),size = s),StackHorizontal(clip.trim(base+9,base+9).Subtitle(String(base+9),size = s),StackHorizontal(clip.trim(base+10,base+10).Subtitle(String(base+10),size = s),StackHorizontal(clip.trim(base+11,base+11).Subtitle(String(base+11),size = s),clip.trim(base+12,base+12).Subtitle(String(base+12),size = s)))))
return StackVertical(a,StackVertical(b,StackVertical(c,StackVertical(d,e))))
}
```

```
function framesAroundTop(clip clip, int base){
s=70
a=StackHorizontal(clip.trim(base-4,base-4).Subtitle(String(base-4),size = s),StackHorizontal(clip.trim(base-3,base-3).Subtitle(String(base-3),size = s),StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s),clip.trim(base,base).Subtitle(String(base),text_color=color_lime,size = s)))))
b=StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s),StackHorizontal(clip.trim(base+2,base+2).Subtitle(String(base+2),size = s),StackHorizontal(clip.trim(base+3,base+3).Subtitle(String(base+3),size = s),StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s),clip.trim(base+5,base+5).Subtitle(String(base+5),size = s)))))
c=StackHorizontal(clip.trim(base+6,base+6).Subtitle(String(base+6),size = s),StackHorizontal(clip.trim(base+7,base+7).Subtitle(String(base+7),size = s),StackHorizontal(clip.trim(base+8,base+8).Subtitle(String(base+8),size = s),StackHorizontal(clip.trim(base+9,base+9).Subtitle(String(base+9),size = s),clip.trim(base+10,base+10).Subtitle(String(base+10),size = s)))))
d=StackHorizontal(clip.trim(base+11,base+11).Subtitle(String(base+11),size = s),StackHorizontal(clip.trim(base+12,base+12).Subtitle(String(base+12),size = s),StackHorizontal(clip.trim(base+13,base+13).Subtitle(String(base+13),size = s),StackHorizontal(clip.trim(base+14,base+14).Subtitle(String(base+14),size = s),clip.trim(base+15,base+15).Subtitle(String(base+15),size = s)))))
e=StackHorizontal(clip.trim(base+16,base+16).Subtitle(String(base+16),size = s),StackHorizontal(clip.trim(base+17,base+17).Subtitle(String(base+17),size = s),StackHorizontal(clip.trim(base+18,base+18).Subtitle(String(base+18),size = s),StackHorizontal(clip.trim(base+19,base+19).Subtitle(String(base+19),size = s),clip.trim(base+20,base+20).Subtitle(String(base+20),size = s)))))
return StackVertical(a,StackVertical(b,StackVertical(c,StackVertical(d,e))))
}
```

```
function twoXh_framesAroundTop(clip clip, int base){
s=270
w=round(s*0.19)
a=StackHorizontal(clip.trim(base-9,base-9).Subtitle(String(base-9),size = s,font_width=w),StackHorizontal(clip.trim(base-8,base-8).Subtitle(String(base-8),size = s,font_width=w),StackHorizontal(clip.trim(base-7,base-7).Subtitle(String(base-7),size = s,font_width=w),StackHorizontal(clip.trim(base-6,base-6).Subtitle(String(base-6),size = s,font_width=w),clip.trim(base-5,base-5).Subtitle(String(base-5),size = s,font_width=w)))))
b=StackHorizontal(clip.trim(base-4,base-4).Subtitle(String(base-4),size = s,font_width=w),StackHorizontal(clip.trim(base-3,base-3).Subtitle(String(base-3),size = s,font_width=w),StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s,font_width=w),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s,font_width=w),clip.trim(base,base).Subtitle(String(base),text_color=color_lime,size = s,font_width=w)))))
c=StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s,font_width=w),StackHorizontal(clip.trim(base+2,base+2).Subtitle(String(base+2),size = s,font_width=w),StackHorizontal(clip.trim(base+3,base+3).Subtitle(String(base+3),size = s,font_width=w),StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s,font_width=w),clip.trim(base+5,base+5).Subtitle(String(base+5),size = s,font_width=w)))))
d=StackHorizontal(clip.trim(base+6,base+6).Subtitle(String(base+6),size = s,font_width=w),StackHorizontal(clip.trim(base+7,base+7).Subtitle(String(base+7),size = s,font_width=w),StackHorizontal(clip.trim(base+8,base+8).Subtitle(String(base+8),size = s,font_width=w),StackHorizontal(clip.trim(base+9,base+9).Subtitle(String(base+9),size = s,font_width=w),clip.trim(base+10,base+10).Subtitle(String(base+10),size = s,font_width=w)))))
e=StackHorizontal(clip.trim(base+11,base+11).Subtitle(String(base+11),size = s,font_width=w),StackHorizontal(clip.trim(base+12,base+12).Subtitle(String(base+12),size = s,font_width=w),StackHorizontal(clip.trim(base+13,base+13).Subtitle(String(base+13),size = s,font_width=w),StackHorizontal(clip.trim(base+14,base+14).Subtitle(String(base+14),size = s,font_width=w),clip.trim(base+15,base+15).Subtitle(String(base+15),size = s,font_width=w)))))
f=StackHorizontal(clip.trim(base+16,base+16).Subtitle(String(base+16),size = s,font_width=w),StackHorizontal(clip.trim(base+17,base+17).Subtitle(String(base+17),size = s,font_width=w),StackHorizontal(clip.trim(base+18,base+18).Subtitle(String(base+18),size = s,font_width=w),StackHorizontal(clip.trim(base+19,base+19).Subtitle(String(base+19),size = s,font_width=w),clip.trim(base+20,base+20).Subtitle(String(base+20),size = s,font_width=w)))))
g=StackHorizontal(clip.trim(base+21,base+21).Subtitle(String(base+21),size = s,font_width=w),StackHorizontal(clip.trim(base+22,base+22).Subtitle(String(base+22),size = s,font_width=w),StackHorizontal(clip.trim(base+23,base+23).Subtitle(String(base+23),size = s,font_width=w),StackHorizontal(clip.trim(base+24,base+24).Subtitle(String(base+24),size = s,font_width=w),clip.trim(base+25,base+25).Subtitle(String(base+25),size = s,font_width=w)))))
h=StackHorizontal(clip.trim(base+26,base+26).Subtitle(String(base+26),size = s,font_width=w),StackHorizontal(clip.trim(base+27,base+27).Subtitle(String(base+27),size = s,font_width=w),StackHorizontal(clip.trim(base+28,base+28).Subtitle(String(base+28),size = s,font_width=w),StackHorizontal(clip.trim(base+29,base+29).Subtitle(String(base+29),size = s,font_width=w),clip.trim(base+30,base+30).Subtitle(String(base+30),size = s,font_width=w)))))
i=StackHorizontal(clip.trim(base+31,base+31).Subtitle(String(base+31),size = s,font_width=w),StackHorizontal(clip.trim(base+32,base+32).Subtitle(String(base+32),size = s,font_width=w),StackHorizontal(clip.trim(base+33,base+33).Subtitle(String(base+33),size = s,font_width=w),StackHorizontal(clip.trim(base+34,base+34).Subtitle(String(base+34),size = s,font_width=w),clip.trim(base+35,base+35).Subtitle(String(base+35),size = s,font_width=w)))))
j=StackHorizontal(clip.trim(base+36,base+36).Subtitle(String(base+36),size = s,font_width=w),StackHorizontal(clip.trim(base+37,base+37).Subtitle(String(base+37),size = s,font_width=w),StackHorizontal(clip.trim(base+38,base+38).Subtitle(String(base+38),size = s,font_width=w),StackHorizontal(clip.trim(base+39,base+39).Subtitle(String(base+39),size = s,font_width=w),clip.trim(base+40,base+20).Subtitle(String(base+40),size = s,font_width=w)))))
k=StackHorizontal(clip.trim(base+41,base+41).Subtitle(String(base+41),size = s,font_width=w),StackHorizontal(clip.trim(base+42,base+42).Subtitle(String(base+42),size = s,font_width=w),StackHorizontal(clip.trim(base+44,base+44).Subtitle(String(base+44),size = s,font_width=w),StackHorizontal(clip.trim(base+44,base+44).Subtitle(String(base+44),size = s,font_width=w),clip.trim(base+45,base+45).Subtitle(String(base+45),size = s,font_width=w)))))
return StackVertical(a,StackVertical(b,StackVertical(c,StackVertical(d,StackVertical(e,StackVertical(f,StackVertical(g,StackVertical(h,StackVertical(i,StackVertical(j,k))))))))))
}
```

```
function nineFramesAroundTop(clip clip, int base){
s=120
a=StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s),clip.trim(base,base).Subtitle(String(base),text_color=color_lime,size = s)))
b=StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s),StackHorizontal(clip.trim(base+2,base+2).Subtitle(String(base+2),size = s),clip.trim(base+3,base+3).Subtitle(String(base+3),size = s)))
c=StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s),StackHorizontal(clip.trim(base+5,base+5).Subtitle(String(base+5),size = s),clip.trim(base+6,base+6).Subtitle(String(base+6),size = s)))
return StackVertical(a,StackVertical(b,c))
}
```

e.g.
```
Input
global w0=Input.Width
global h0=Input.Height
out=Input.Scriptclip(function[](clip c) {
PointResize(framesAroundTop(current_frame),w0,h0) 
}, After_Frame=False)
out
```
or

```
Input
global w0=Input.Width
global h0=Input.Height
SSS="""
PointResize(framesAroundTop(current_frame),w0,h0) 
"""
out=Input.Scriptclip(SSS, After_Frame=True)
out
```

***

### Apply script to range of frames:
```
function scriptclipRange(clip clip, int start, int end, string script){
clip
s="""if((current_frame>="""+string(start)+""")&&((current_frame<="""+string(end)+"""))||"""+string(end)+"""==0){"""+script+"""}"""
return Scriptclip(s)
}
```
e.g. 
```
s="""Subtitle("Hi")"""

scriptclipRange(Input, 0, 500,  s)
```

***

### Focus on specified frame

```
function focusOnFrame(clip clip, int ff,int fc){
if(fc==0){
return clip
}else{
ff=(ff>framecount(clip))?framecount(clip):ff
ff=(ff<0)?0:ff
return clip.trim(ff,ff)
}
}

```

e.g.
```
Input=...

#focusser = 0/1 => off/on
global focusser = 0
global focus_frame = 20
#global last_bk = 19

out=focusOnFrame(Input,focus_frame,focusser)
out
```

N.B. You should use [(De)focus.py](https://github.com/crabshank/Avisynth-filters/tree/master/AvsPmod%20macros) and assign the macro(s) to keyboard shortcuts; then you can just press the key you assigned it to, and it will jump back to that frame in the full video or focus on the current frame.

***

### replaceWP (deprecated due to addition of "edits2" in Manual_WP)

```
global dbg=2
global dbgv=0.015
global mde=8
global lin=false

#Change the above as you like

function replaceWP(clip clip, clip clipWP,int baseF, string WPs,int stF, int edF, int ed_offst){
sbc=clip.trim(stF,edF)
sbc=sbc.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,linear=lin, edits=WPs, ed_off=ed_offst, ed_base=baseF)
return clipWP.trim(0,stF-1)++sbc++clipWP.trim(edF+1,0)
}
...

WP=Input.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,linear=lin,edits=c0)
WP=replaceWP(Input, WP, 6962, c0, 6962, 6963,-2)
WP=replaceWP(Input, WP, 6965, c0, 6965, 6980,-5)
...
StackHorizontal(WP,Input)
```

Arguments:

clip - Unadjusted input clip.

clipWP - Input clip adjusted with Manual_WP.

baseF - Use the white point specified in the edits braces for this frame number.

WPs - edits string.

stF - first frame of the range to have its white point replaced.

edF - last frame of the range to have its white point replaced.

ed_offst - e.g. -2 => use the brace before the previous one to the one specified for baseF in the edits string.

N.B. Do not allow overlapping frame ranges, e.g.:

```
WP=replaceWP(Input, WP, 6959, c0, 6959, 6963,-2)
WP=replaceWP(Input, WP, 6962, c0, 6962, 6980,-5)
```

6962 and 6963 are acted upon by 2 replaceWP functions, thus this is incorrect.

***

### nineFrameWPOffsets

```
global mde=8
global dbg=2
global dbgv=0.015
global lin=true

#Change the above as you like

function nineFrameWPOffsets(clip clip,int dir, int offst,string WPs){
clip=clip.PointResize(round(clip.Width/3),round(clip.Height/3))
s=21
base=-4+offst
if (dir ==1){
base=-2+offst
}else if(dir==-1){
base=-6-offst
}
base_s0=(base>0)?"+"+string(base):string(base)
base_s1=(base+1>0)?"+"+string(base+1):string(base+1)
base_s2=(base+2>0)?"+"+string(base+2):string(base+2)
base_s3=(base+3>0)?"+"+string(base+3):string(base+3)
base_s4=(base+4>0)?"+"+string(base+4):string(base+4)
base_s5=(base+5>0)?"+"+string(base+5):string(base+5)
base_s6=(base+6>0)?"+"+string(base+6):string(base+6)
base_s7=(base+7>0)?"+"+string(base+7):string(base+7)
base_s8=(base+8>0)?"+"+string(base+8):string(base+8)
a=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base).Subtitle(string(base),size=s)
b=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+1).Subtitle(string(base_s1),size=s)
c=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+2).Subtitle(string(base_s2),size=s)
d=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+3).Subtitle(string(base_s3),size=s)
e=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+4).Subtitle(string(base_s4),size=s)
f=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+5).Subtitle(string(base_s5),size=s)
g=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+6).Subtitle(string(base_s6),size=s)
h=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+7).Subtitle(string(base_s7),size=s)
i=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,linear=lin,ed_off=base+8).Subtitle(string(base_s8),size=s)
r1=StackHorizontal(a,StackHorizontal(b,c))
r2=StackHorizontal(d,StackHorizontal(e,f))
r3=StackHorizontal(g,StackHorizontal(h,i))
return StackVertical(r1,StackVertical(r2,r3))
}

...
nineFrameWPOffsets(Input,0,0,c0)
```

Arguments:

clip -> Unadjusted Input clip.

dir -> -1 - Shows more frames with a negative offset; 1 - Shows more frames with a positive offset; else - Balanced.

offst -> Shift the frames shown by amount

WPs -> edits string of Manual_WP to use 

***

### nineFrameBBOffsets

```
global mde=8
global dbg=8
global dbgv=0.1
global lin=true

#Change the above as you like

function nineFrameBBOffsets(clip clip,int dir, int offst,string WPs, string WPs2, string bbs){
clip=clip.PointResize(round(clip.Width/3),round(clip.Height/3))
s=21
base=-4+offst
if (dir ==1){
base=-2+offst
}else if(dir==-1){
base=-6-offst
}
base_s0=(base>0)?"+"+string(base):string(base)
base_s1=(base+1>0)?"+"+string(base+1):string(base+1)
base_s2=(base+2>0)?"+"+string(base+2):string(base+2)
base_s3=(base+3>0)?"+"+string(base+3):string(base+3)
base_s4=(base+4>0)?"+"+string(base+4):string(base+4)
base_s5=(base+5>0)?"+"+string(base+5):string(base+5)
base_s6=(base+6>0)?"+"+string(base+6):string(base+6)
base_s7=(base+7>0)?"+"+string(base+7):string(base+7)
base_s8=(base+8>0)?"+"+string(base+8):string(base+8)
a=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base).Subtitle(string(base),size=s)
b=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+1).Subtitle(string(base_s1),size=s)
c=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+2).Subtitle(string(base_s2),size=s)
d=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+3).Subtitle(string(base_s3),size=s)
e=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+4).Subtitle(string(base_s4),size=s)
f=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+5).Subtitle(string(base_s5),size=s)
g=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+6).Subtitle(string(base_s6),size=s)
h=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+7).Subtitle(string(base_s7),size=s)
i=clip.Manual_WP(mode=mde, debug=dbg, debug_val=dbgv,edits=WPs,edits2=WPs2,bb= bbs,linear=lin,bb_off=base+8).Subtitle(string(base_s8),size=s)
r1=StackHorizontal(a,StackHorizontal(b,c))
r2=StackHorizontal(d,StackHorizontal(e,f))
r3=StackHorizontal(g,StackHorizontal(h,i))
return StackVertical(r1,StackVertical(r2,r3))
}   

...
nineFrameBBOffsets(Input,0,0,c0, c2, bbs)
```

clip -> Unadjusted Input clip.

dir -> -1 - Shows more frames with a negative offset; 1 - Shows more frames with a positive offset; else - Balanced.

offst -> Shift the frames shown by amount

WPs -> edits string of Manual_WP to use 

WPs2 -> edits2 string of Manual_WP to use 

bbs -> bb string of Manual_WP to use 

***

### compareAreas

```
function compareAreas(clip raw, int lft, int rgt, int tp, int btm, clip filt, float mult, bool altRsz,bool subs){
rw=raw.Width
rh=raw.Height

croppd=raw.Crop(lft,tp,rw-rgt,btm-rh)
croppd_flt=filt.Crop(lft,tp,rw-rgt,btm-rh)

n_rw=croppd.Width
n_rh=croppd.Height

nw_w=round(float(n_rw)*mult)
nw_h=round(float(n_rh)*mult)

if(subs==true){
    s=10*mult
    
 if(mult!=1){
    if(altRsz==true){
    outp=StackHorizontal(raw.Spline36Resize(nw_w,nw_h).subtitle("Raw",size = s),filt.Spline36Resize(nw_w,nw_h).subtitle("Filtered",size = s))
    }else{
    outp=StackHorizontal(raw.PointResize(nw_w,nw_h).subtitle("Raw",size = s),filt.PointResize(nw_w,nw_h).subtitle("Filtered",size = s))
    }
 }else{
     if(altRsz==true){
    outp=StackHorizontal(raw.subtitle("Raw",size = s),filt.subtitle("Filtered",size = s))
    }else{
    outp=StackHorizontal(raw.subtitle("Raw",size = s),filt.subtitle("Filtered",size = s))
    }
 }
}else{
if(mult!=1){
if(altRsz==true){
    outp=StackHorizontal(raw.Spline36Resize(nw_w,nw_h),filt.Spline36Resize(nw_w,nw_h))
    }else{
    outp=StackHorizontal(raw.PointResize(nw_w,nw_h),filt.PointResize(nw_w,nw_h))
    }
}else{
    outp=StackHorizontal(raw,filt)
}
}
return outp
}
```

```
compareAreas(Input,0,Input.Width,0,Input.Height,Input_Filtered,1,false,true)
```

Arguments:

raw -> Unadjusted Input clip.

lft; rgt -> e.g. if lft=10 and rgt=50, crops the first 9 pixels from the left off the image and thus keeps pixels 10 to 50 (first pixels on the left is 0).

tp; btm -> e.g. if tp=10 and btm=50, crops the first 9 pixels from the top off the image and thus keeps pixels 10 to 50 (first pixels on the top is 0).

filt -> Filtered input clip

mult -> After cropping, scale each cropped clip by this factor.

altRsz -> 

false (default): Scale the cropped clips with PointResize (if mult!=1)

true: Scale the cropped clips with Spline36 (if mult!=1)

subs -> display subtitles on both the raw and filtered cropped clips to indicates which is which (raw will always be on left and filtered on right anyway)
