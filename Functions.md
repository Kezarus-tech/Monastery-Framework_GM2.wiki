# Functions

**Table of Contents**

**Util**
* [alert](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#alert-string-real-)
* [bool_to_string](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#bool_to_string-value-)
* [chance](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#chance-percentage-)
* [draw_nineslice_streched](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#draw_nineslice_streched-sprite-x1-y1-x2-y2-color-) **DEPRECATED**
* [draw_set_font_ext](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#draw_set_font_ext-font-colour-halign-valign-alpha-)
* [draw_text_outline](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#draw_text_outline-x-y-text-separation-width-outline_color-scale-angle-alpha-)
* [map_get_default](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#map_get_default-map-key-mydefault-)
* [numbers_only](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#numbers_only-number-default-)
* [particles_create_above](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#particles_create_above-particle_type-x-y-amount-)
* [particles_create_below](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#particles_create_below-particle_type-x-y-amount-)
* [screen_shake](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#screen_shake-amount-frequency-duration-)
* [string_split](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#string_split-text-delimiter-)
* [teleport_to](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#teleport_to-distance-direction-)
* [to_string](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#to_string-value-)
* [wave](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#wave-from-to-duration-offset-)

**UI**
* [draw_nineslice_tiled](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#draw_nineslice_tiled-sprite-x1-y1-x2-y2-color-alpha-random-) **DEPRECATED**
* [gui_is_mouse_over](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_is_mouse_over)
* [gui_setup_collision](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_setup_collision-from-)
* [gui_create_label](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_create_label-text-x-y-fonttype-fontcolor-fontalign-fontscale-)
* [gui_create_button](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_create_button-x-y-width-height-text-function-function-arg0-function-arg1-function-arg2-function-arg3-function-arg4-function-arg5-)
* [gui_create_slider](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_create_slider-x-y-width-height-sliderwidth-sliderheight-valuemin-valuemax-valueupdate-)
* [gui_modal](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_modal-text-options-event_perform-type-event_perform-number-)
* [gui_mouse_x](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_mouse_x)
* [gui_mouse_y](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#gui_mouse_y)

**Rebindable Keys**
* [RebindKeysConfigs](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#rebindkeysconfigs)
* [rebind_keys_initialize](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions/_edit#rebind_keys_initialize)
* [key_code_to_string](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#key_code_to_string-code-)
* [check_key](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#check_key-playeractionenum-)
* [check_key_pressed](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#check_key_pressed-playeractionenum-)
* [check_key_released](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Functions#check_key_released-playeractionenum-)

***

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

### draw_nineslice_streched( sprite, x1, y1, x2, y2, color ) **DEPRECATED**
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

### map_get_default( map, key, myDefault )
* map: a created GM map
* key: a key for that map
* myDefault: a value to use in case the key doen't exists

Description: sometimes, specially when loading Jsons, you would want to retrieve default values when calling keys for a map. This allows you to avoid unecessary if/else blocks mid-code for each and every variable.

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
* particle_type: the particle created by the function part_type_create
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

### string_split( text, delimiter )
* text: the text to be proccessed
* delimiter: the 1 character to separete the array
Description: breaks a string in a multipart array.

Example: 

`array = string_split("123;456;798", ";");`
`Results in an array like below:`
`array[0] = "123";`
`array[1] = "456";`
`array[2] = "789";`

### teleport_to( distance, direction )
* distance
* direction
Description: teleports an object to a given distance and direction

### to_string( value )
* value: any value that you want to convert to string
Description: string() gives you 2 decimal places, this function will return all places if they exists. If the variable is a string, the function will detect it and return the string.

### wave( from, to, duration, offset )
* from: real number to start
* to: real number to finish
* duration: seconds from->to
* offset: where the duration starts
Credit: Shaun Spalding

Description: returns a value that will wave back and forth between [from-to] over [duration] seconds.


***


## UI

### draw_nineslice_tiled( sprite, x1, y1, x2, y2, color, alpha, random* ) **DEPRECATED**
* sprite: a sprite to be nine-sliced
* x1: the x coordinate of the top left corner
* y1: the y coordinate of the top left corner
* x2: the x coordinate of the bottom right corner
* y2: the y coordinate of the bottom right corner
* color: a color to be blended in the sprite
* alpha: a transparency to be blended in the sprite
* random(optional): the random seed to be used

Description: this function is used heavly in all GUI items in this framework. It draws a rectangle image using a sprite that is spliced in 9 parts. All parts dimensions are preserved and tiled to fill the rectangle. Use a sprite that is divisible by 3 on it’s width and height. Also, you can use a sprite that have more than one image to produce and unique results.

### gui_is_mouse_over()

* Description: returns if the mouse is over a gui element.

### gui_setup_collision( from )

* from: GUI_TOPLEFT, GUI_CENTER

Description: it’s an internal function that is called on gui elements on to setup the collision mask for the UI.

### gui_create_label( text, x, y, fontType*, fontColor*, fontAlign*, fontScale* )

* text: the text to be drawn
* x: the x coordinate of the top left corner
* y: the y coordinate of the top left corner
* fontType(optional): the font resource to be used in the text
* fontColor(optional): the colour code to be used in the text Ex.: c_white
* fontAlign(optional): the font alignment to be used in the text
* fontScale(optional): the scale of the font to be used in the text

Description: you can easily create a label on the screen using this function. It returns the object created if you need to do further customizations. Refer to the label object for more information.

### gui_create_button( x, y, width, height, text, function*, function arg0*, function arg1*, function arg2*, function arg3*, function arg4*, function arg5* )
* x: the x coordinate of the top left corner
* y: the y coordinate of the top left corner
* width: the width of the button in pixels
* height: the height of the button in pixels
* text: the text to be displayed in the button
* function(optional): the function that the button will call, this need to be a script created by the user
* function arg0(optional): the 1º parameter passed to the function
* function arg1(optional): the 2º parameter passed to the function
* function arg2(optional): the 3º parameter passed to the function
* function arg3(optional): the 4º parameter passed to the function
* function arg4(optional): the 5º parameter passed to the function
* function arg5(optional): the 6º parameter passed to the function

Description: you can easily create a gui button using this function. It returns the object created if you need to do further customizations. Refer to the button object for more information.

Example: 

`gui_create_button(10, 10, 200, 40, "Standard", alert, "Standard clicked");`

It creates a button at x=10, y=10, width=200, height=40. With a text "Standard" and, when clicked, will call the alert function and pass the parameter "Standard clicked" to it.

### gui_create_slider( x, y, width, height, sliderWidth*, sliderHeight*, valueMin*, valueMax*, valueUpdate* )
* x: the x coordinate of the top left corner
* y: the y coordinate of the top left corner
* width: the width of the button in pixels
* height: the height of the button in pixels
* sliderWidth(optional): the width of the slider in pixels
* sliderHeight(optional): the height of the slider in pixels
* valueMin(optional): the minimum value of the slider
* valueMax(optional): the maximum value of the slider
* valueUpdate(optional): the value set on the creation between min and max

Description: this function allows you to easily creates a gui slider. Use the valueFinal of the object to get a value between Min and Max based on the position of the slider. Refer to the slider object for more information.

### gui_modal( text, options, event_perform type, event_perform number )
* text: the text, usually a question, to be displayed
* options(optional): the options that will appear as text buttons separated by pipe "|". Ex.: "Ok|Undo|Cancel", default is Ok
* event_perform type(optional): an object event to call when a modal button is clicked
* event_perform number(optional): an object event number to call when a modal button is clicked

Description: this pauses the game, creates a panel with a question and some buttons. Everything is pause until a question is answered (a button click). When a button is clicked the game is unpaused, a variable modalAnswer is set with the string of the clicked button on the object that called the function and the event of that object is called.

Example: 

objQuestion calls the function

`gui_modal("A modal with two options.", "Ok|Cancel", ev_other, ev_user1);`

When Ok is clicked the game is unpaused

A modalAnswer is set to “Ok” on the objTest

The User Event 1 is called on the objTest

### gui_mouse_x()
### gui_mouse_y()
Description: those are internal functions to get the mouse pointer. Deep down, they use the functions device_mouse_x_to_gui(0) and device_mouse_y_to_gui(0). This is done to slightly enhance the performance, as those GM functions are called just one time per step and then stored.


***

## Rebindable Keys

### RebindKeysConfigs()
Description: this is where the enums are. You should define the `PlayerActionEnum` accordingly with the actions that your player will have in your game. Do not change the other enums here.

### rebind_keys_initialize()
Description: change the list with the player's actions and default commands.

Example:

Array follows the ControlsEnum:

PlayerAction, Name, DefaultInputType, DefaultValue, AlternativeInputType, AlternativeValue


`ds_list_add(controls, [PlayerActionEnum.Up,			"Up",				InputTypeEnum.Keyboard, ord("W"),	InputTypeEnum.Keyboard, vk_up ]);
ds_list_add(controls, [PlayerActionEnum.Left,		"Left",				InputTypeEnum.Keyboard, ord("A"),	InputTypeEnum.Keyboard, vk_left ]);
ds_list_add(controls, [PlayerActionEnum.Down,		"Down",				InputTypeEnum.Keyboard, ord("S"),	InputTypeEnum.Keyboard, vk_down ]);
ds_list_add(controls, [PlayerActionEnum.Right,		"Right",			InputTypeEnum.Keyboard, ord("D"),	InputTypeEnum.Keyboard, vk_right ]);
ds_list_add(controls, [PlayerActionEnum.Shoot,		"Shoot",			InputTypeEnum.Keyboard, vk_space,	InputTypeEnum.Mouse,	mb_left ]);
ds_list_add(controls, [PlayerActionEnum.Run,		"Run",				InputTypeEnum.Keyboard, vk_shift,	InputTypeEnum.Mouse,	mb_right ]);
ds_list_add(controls, [PlayerActionEnum.Weapon1,	"Weapon1",			InputTypeEnum.Nothing,  -1,			InputTypeEnum.Nothing,	-1 ]);
ds_list_add(controls, [PlayerActionEnum.Weapon2,	"Weapon2",			InputTypeEnum.Nothing,  -1,			InputTypeEnum.Nothing,	-1 ]);
ds_list_add(controls, [PlayerActionEnum.Weapon3,	"Weapon3",			InputTypeEnum.Nothing,  -1,			InputTypeEnum.Nothing,	-1 ]);
ds_list_add(controls, [PlayerActionEnum.WeaponNext, "Weapon Next",		InputTypeEnum.Nothing,  -1,			InputTypeEnum.Mouse,	MB_WHEEL_UP ]);
ds_list_add(controls, [PlayerActionEnum.WeaponPrev, "Weapon Previous",	InputTypeEnum.Nothing,  -1,			InputTypeEnum.Mouse,	MB_WHEEL_DOWN ]);`

### key_code_to_string( code )
* code : constants or keyboard strings
Description: convert a constant or a keyboard key to a string. Ex.: vk_space becomes Space 

### check_key( PlayerActionEnum.[] )
* PlayerActionEnum.[]: as enumerator option
Description: returns a true or false if the player action is being performed by a key command or not. Use it instead of the following keyboard_check or mouse_check_button or gamepad_button_check.

Example: 

` if( check_key( PlayerActionEnum.Shoot ) ){ //do something }`

### check_key_pressed( PlayerActionEnum.[] )
* PlayerActionEnum.[]: as enumerator option
Description: returns a true or false if the player action was just performed by a key command pressed or not. Use it instead of the following keyboard_check_pressed or mouse_check_button_pressed or gamepad_button_check_pressed.

Example: 

` if( check_key_pressed( PlayerActionEnum.Shoot ) ){ //do something }`


### check_key_released( PlayerActionEnum.[] )
* PlayerActionEnum.[]: as enumerator option
Description: returns a true or false if the player action was just performed by a key command released or not. Use it instead of the following keyboard_check_released or mouse_check_button_released or gamepad_button_check_released.

Example: 

` if( check_key_released( PlayerActionEnum.Shoot ) ){ //do something }`


