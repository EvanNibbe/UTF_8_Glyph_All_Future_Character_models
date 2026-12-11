## UTF_8_Glyph_All_Future_Character_models
# Update
This system starts with the initial UTF-8 code 11111110, and then the rest of the codes are 10xxxxxx, where those "xxxxxx" are the bits of data that allow the floating point values to be calculated.
<br>
Once the bytes starting with "10" run out, no further curves need be drawn in the square meant for that glyph on the page.
<br>
The curves are written using the "Parametric" method because that allows for the most unique symbols imaginable while not taking up that much space.
Each glyph takes up, at most, 137780 bytes, though, after the first few fancy characters are written (which can be internally animated by using the w&gt; and w&lt; parametric equations (I still call them equations despite them being inequalities), where "w" is the variable representing the time (in seconds) where a given part of a curve is allowed to exist (the part of the curve defined as being within the area bound on the x-axis between x&gt; (expression using t) and x&lt; (expression using t), bound on the y-axis between y&gt; (expression using t) and y&lt; (expression using t), and bound on the z-axis between z&gt; (expression using t) and z&lt; (expression using t)), those characters can be reused (as long as their name (the initial 4 bytes) doesn't get overwritten by a later properly defined General Glyph (properly defined as in it takes up more than 408 bits) by a character that copies just the first 4 bytes of a properly defined General Glyph.
<br>
The color and transparency of a given curve can be set to change over the course of the curve through space, however the color change can't be internally "animated", other than to just have a separate curve with the "new" colors that is defined to exist in the same position in space, but set to exist only after the previous curve stops existing (using the w parametric equations on each).
