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