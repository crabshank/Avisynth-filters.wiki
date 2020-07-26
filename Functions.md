### Side by side (split-screen)

function side_by_side(clip c1, clip c2, bool flip){

w1=c1.Width

w2=c2.Width

h1l=(w1 % 2 == 0)?round(0.5*w1):ceil(w1*0.5)

h1r=(w1 % 2 == 0)?round(0.5*w1):floor(w1*0.5)

h2l=(w2 % 2 == 0)?round(0.5*w2):ceil(w2*0.5)

h2r=(w2 % 2 == 0)?round(0.5*w2):floor(w2*0.5)

    if(flip==true){

    return StackHorizontal(c2.crop(0,0,h2l,0),c1.crop(h1r,0,0,0))

    }else{

    return StackHorizontal(c1.crop(0,0,h1l,0),c2.crop(h2r,0,0,0))

    }

}

e.g.

side_by_side(Input,Input1,false)