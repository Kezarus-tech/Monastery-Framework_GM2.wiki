# Functions

## Util

### alert( string, real* )
* string: a string that you want to print in debug
* real(optional): a real that you want to print in debug

Description: a shorthand version of show_debug_message("Value: " + string(value)).

### bool_to_string( value )
* value: a true or false value

Description: return the string “true” or “false” given a boolean argument.

### chance( percentage )
* percentage: a number between 0 and 1

Description: returns true if random roll is below the percentage.

### draw_nineslice_streched( sprite, x1, y1, x2, y2, color )
* sprite: a sprite to be nine-sliced
* x1: the x coordinate of the top left corner
* y1: the y coordinate of the top left corner
* x2: the x coordinate of the bottom right corner
* y2: the y coordinate of the bottom right corner
* color: a color to be blended in the sprite

Credit: HeartBeast

Description: draws a rectangle image using a sprite that is spliced in 9 parts. Corner parts are preserved, but the middle bit are streched to fill the rectangle. Use a sprite that is divisible by 3 on it’s width and height.

### draw_set_font_ext( font, colour*, halign*, valign*, alpha* )
* font: the font resource to use
* colour(optional): the color of the would be drawn text
* halign(optional): horizontal alignment (fa_left, fa_center, fa_right)
* valign(optional): vertical alignment (fa_top, fa_middle, fa_bottom)
* alpha(optional): the alpha to set (between 0 and 1)

Description: it’s a shorthand version of a paragraph of code below.

`draw_set_font(wFont);
draw_set_colour(wColour);
draw_set_halign(wHalign);
draw_set_valign(wValign);
draw_set_alpha(wAlpha);`

### draw_text_outline( x, y, text, separation*, width*, outline_color*, scale*, angle*, alpha* )
* x: the x coordinate of the drawn string
* y: the y coordinate of the drawn string
* text: the text that will be drawn
* separation(optional): the distance in pixels between lines of text as if the string was being drawn
* width(optional): the maximum width (in pixels) of the string before a line break as if the string was bring drawn
* outline_color(optional): the color of the outline
* scale(optional): the scale of the text that will be drawn
* angle(optional): the angle of the text that will be drawn
* alpha(optional): the alpha of the text that will be drawn

Description: draw a text on the screen according to the parameters given. The text will have a outline on it. The default outline color is black.

### numbers_only( number, default )
* number: a string containing numbers or not
* default: if no number is found returns this

Description: check a string for numbers and return it. If doesn’t find any number, return the default value.

### particles_create_above( particle_type, x, y, amount )
particle_type: the particle created by the function part_type_create
* x: x position in the room
* y: y position in the room
* amount: amount of particles spawned at once

Description: Create n particles on layer particle_Above.

### particles_create_below( particle_type, x, y, amount )
*particle_type: the particle created by the function part_type_create
* x: x position in the room
* y: y position in the room
* amount: amount of particles spawned at once

Description: Create n particles on layer particle_Below.

### screen_shake( amount, frequency, duration )
* amount: displacement in pixels
* frequency: in steps, how frequent the screen will shake
* duration: in steps, for how many steps it will shake

Description: shakes the screen/camera and returns it to the original position. Can be called multiple times and the values will be added, increasing the sensation of motion. 

Don't forget in the rooms that you want to shake:
1. On Views snipet
2. Enable use of views
3. Set visible when room starts

![How to screen shake](https://drive.google.com/file/d/1DBuRCshnGBezOKY4VSrt0kkq8z40lhUk/view?usp=sharing)

