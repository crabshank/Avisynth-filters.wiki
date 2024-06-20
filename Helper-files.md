### Iframe list gen.html

Choose a parsed .d2v file from DGIndex (Tools > Parse D2V), and the page will generate a list of I-frames.

Double-click anywhere to the right of the numbers to select all.

Save the numbers to a file, then you can use "Macros > Import bookmarks from file" in AvsPmod to get all the I-frames as bookmarks.

### WP_edits fix.html

Paste the braces from the 'edits' inputs string of Manual_WP and it should check for and fix errors in the frame numbers.

### WP frames list gen.html

Enter Manual_WP braces ("edits" string) in the textbox, and it will return a list of the start frames for all braces,

Double-click anywhere to the right of the numbers to select all.

Save the numbers to a file, then you can use "Macros > Import bookmarks from file" in AvsPmod to get all the I-frames as bookmarks.

### WP brace change generator.html

You can use WP brace change generator.html (in 'Helper files') to generate a string based on shorthand notes, e.g.

`415 425 +3` OR `415 +3 425` (Use the white point in the braces 3 below the brace for frame 415 [ed_offset=3])

`415 425 +` OR `415 + 425` (Add a new brace for frames 415 to 425) (N.B. new braces created will have an RGB value of 255, 0, 0 and thus will be completely blue-tinted).

`415 +0 425` OR `415 425 +0` OR `415 -0 425` OR `415 425 -0`, will output a copy of the brace for frame 415.

Choose the syntax used (do not mix syntaxes!) in the select menu and if there are no overlaps or discrepancy between the number of lines of changes processed and the number of lines of changes in the text (to which you will be alerted), then paste your edits string into the second text box and it will generate new braces for edits2 in Manual_WP.

Double-click anywhere to the right of the generated braces select all.

If you change text in the brace change textbox, add and then delete a new line in the braces textbox to ensure that the output updates.

### backup_style.dat

My AvsPmod "Fonts and colors", stored in "C:\Program Files\AvsPmod"

### WP_brace_RGB_gamma_conv.html

Run the RGB values in Manual_WP edits braces through a gamma transfer function.

N.B.

Converting xy values like this is not possible.