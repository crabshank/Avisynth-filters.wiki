### Split-screen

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

e.g.

split_screen(Input,Input1,0.5,false)

### function framesAround(clip clip, int base){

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

### function framesAroundTop(clip clip, int base){

s=70

a=StackHorizontal(clip.trim(base-4,base-4).Subtitle(String(base-4),size = s),StackHorizontal(clip.trim(base-3,base-3).Subtitle(String(base-3),size = s),StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s),clip.trim(base,base).Subtitle(String(base),text_color=color_lime,size = s)))))

b=StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s),StackHorizontal(clip.trim(base+2,base+2).Subtitle(String(base+2),size = s),StackHorizontal(clip.trim(base+3,base+3).Subtitle(String(base+3),size = s),StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s),clip.trim(base+5,base+5).Subtitle(String(base+5),size = s)))))

c=StackHorizontal(clip.trim(base+6,base+6).Subtitle(String(base+6),size = s),StackHorizontal(clip.trim(base+7,base+7).Subtitle(String(base+7),size = s),StackHorizontal(clip.trim(base+8,base+8).Subtitle(String(base+8),size = s),StackHorizontal(clip.trim(base+9,base+9).Subtitle(String(base+9),size = s),clip.trim(base+10,base+10).Subtitle(String(base+10),size = s)))))

d=StackHorizontal(clip.trim(base+11,base+11).Subtitle(String(base+11),size = s),StackHorizontal(clip.trim(base+12,base+12).Subtitle(String(base+12),size = s),StackHorizontal(clip.trim(base+13,base+13).Subtitle(String(base+13),size = s),StackHorizontal(clip.trim(base+14,base+14).Subtitle(String(base+14),size = s),clip.trim(base+15,base+15).Subtitle(String(base+15),size = s)))))

e=StackHorizontal(clip.trim(base+16,base+16).Subtitle(String(base+16),size = s),StackHorizontal(clip.trim(base+17,base+17).Subtitle(String(base+17),size = s),StackHorizontal(clip.trim(base+18,base+18).Subtitle(String(base+18),size = s),StackHorizontal(clip.trim(base+19,base+19).Subtitle(String(base+19),size = s),clip.trim(base+20,base+20).Subtitle(String(base+20),size = s)))))

return StackVertical(a,StackVertical(b,StackVertical(c,StackVertical(d,e))))

}

### function nineFramesAroundTop(clip clip, int base){

s=120

a=StackHorizontal(clip.trim(base-2,base-2).Subtitle(String(base-2),size = s),StackHorizontal(clip.trim(base-1,base-1).Subtitle(String(base-1),size = s),clip.trim(base,base).Subtitle(String(base),text_color=color_lime,size = s)))

b=StackHorizontal(clip.trim(base+1,base+1).Subtitle(String(base+1),size = s),StackHorizontal(clip.trim(base+2,base+2).Subtitle(String(base+2),size = s),clip.trim(base+3,base+3).Subtitle(String(base+3),size = s)))

c=StackHorizontal(clip.trim(base+4,base+4).Subtitle(String(base+4),size = s),StackHorizontal(clip.trim(base+5,base+5).Subtitle(String(base+5),size = s),clip.trim(base+6,base+6).Subtitle(String(base+6),size = s)))

return StackVertical(a,StackVertical(b,c))

}

### function scriptclipRange(clip clip, int start, int end, string script){

clip

s="""if((current_frame>="""+string(start)+""")&&((current_frame<="""+string(end)+"""))||"""+string(end)+"""==0){"""+script+"""}"""

return Scriptclip(s)

}


e.g. 

s="""Subtitle("Hi")"""

scriptclipRange(Input, 0, 500,  s)