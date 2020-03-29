# Objects

**Table of Contents**

**GUI**
* [objGUI](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objgui)
* [objGUILabel](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguilabel)
* [objGUIPanel](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguipanel)
* [objGUIButton](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguibutton)
* [objGUICheckbox](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguicheckbox)
* [objGUIRadiobutton](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguiradiobutton)
* [objGUIInputText](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguiinputtext)
* [objGUISlider](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguislider)
* [objGUIDialogBox](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguidialogbox)
* [objGUIContentPanelText](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguicontentpaneltext)
* [objGUIContentPanelObject](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objguicontentpanelobject)

**Objects**
* [objInitializer](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objinitializer)
* [objPause](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objpause)
* [objModal](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objmodal)
* [objModalButton](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objmodalbutton)
* [objMusicBox](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objmusicbox)
* [objParticleEngine](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objparticleengine)
* [objShake](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objshake)
* [objMouseGui](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objmousegui)
* [objGamepadDetector](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#objgamepaddetector)

**Options Menu**
* [pnlOptions](https://github.com/Kezarus-tech/Monastery-Framework_GM2/wiki/Objects#pnloptions)

## GUI
Most of objects here can and should be inherited to create more customized controls.

### objGUI
It’s the parent of all other gui objects.

### objGUILabel
Just an easy way to place some static text on the screen.
* text: the text to be drawn.
* fontType: the font resource to be used in the text
* fontScale: the scale of the font to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* fontAlign: the font alignment to be used in the text

### objGUIPanel
You set positions and size and a panel is drawn on the screen. It detects when the mouse is over it.
* width: the width of the panel
* height: the height of the panel
* guiSprite: the sprite index to be used by the 9-slices algorithm
* origin: the point of origin of the panel. Use the constants GUI_TOPLEFT or GUI_CENTER

### objGUIButton
It’s the object created by the function gui_create_button(). You can create it directly too.
* width: the width of the panel
* height: the height of the panel
* guiSprite: the sprite index to be used by the 9-slices algorithm
* guiSpritePressed: the sprite index to be used by the 9-slices algorithm when the button is pressed
* origin: the point of origin of the button. Use the constants GUI_TOPLEFT or GUI_CENTER
* text: the text to be drawn on the button. Leave "" for no text.
* icon: the sprite index of an icon to be displayed. Leave -1 for no icon.
* iconIndex: subimage of the sprite icon to be presented
* enabled: a boolean to indicate if the button is inactive or not. If false the event click will not be triggered and the button sprite will be blended with c_gray.
* stayPressed: a boolean to indicate a behavior stay pressed of the button. If the button is pressed it will trigger his click event and will remain with the guiSpritePressed locked and can not be clicked again.
* toggled: a boolean to indicate if the button is toggled. When pressed it will remain clicked. If clicked again it will go back to the original state.
* fontType: the font resource to be used in the text
* fontScale: the scale of the font to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* fontAlign: the font alignment to be used in the text. Use only fa_center or fa_left.
* pressedOffset: the amount, in pixels, of the text or icon y axis displacement when the button is pressed.
* soundClick: the sound resource to be played when the button is clicked
* targetScript: the script resource taht will be called when the button is clicked. Must be a user created script.
* targetScriptArgs[0]: the arguments that will be sent to the script when the button is clicked. The maximum size of this array that will be passed to the function is 6 arguments.

### objGUICheckbox
It’s a checkbox that have an icon inside it to show it it’s marked or not. It inherits the button object and still have the same sounds and trigger events as the button.
* text: the text to be showed on the right of the checkbox
* textOnLeft: place text on left when true
* icon: the sprite resource to be drawn on top of the checkbox to show that it’s marked
* guiSprite: the sprite resource of the checkbox (will not be 9-sliced)
* enabled: a boolean to indicate if the checkbox is inactive or not. If false the event click will not be triggered and the checkbox sprite will be blended with c_gray.
* textOffset: the x displacement in pixels of the text in relation to the checkbox

### objGUIRadiobutton
It’s a radio button that will unclick all other radio buttons of the same group. It inherits the checkbox object and still have the same sounds and trigger events as the button.
* text: the text to be showed on the right of the radio button
* icon: the sprite resource to be drawn on top of the radio button to show that it’s marked
* guiSprite: the sprite resource of the radio button (will not be 9-sliced)
* enabled: a boolean to indicate if the radio button is inactive or not. If false the event click will not be triggered and the radio button sprite will be blended with c_gray.
* textOffset: the x displacement in pixels of the text in relation to the radio button
* group: the group of the radio button

### objGUIInputText
It’s an input text where the user can type things on the keyboard an it is displayed here. The text width is limited by the width of the object.

Features:
* Select text: It’s possible to hold shift and select text with the arrow keys and the Home and End keys. 
* Delete text: Backspace and Delete keys works as well. 
* Copy, Paste, Cut: Ctrl+C, Ctrl+X, Ctrl+V work as expected

Variables:
* width: the width of the input
* height: the height of the input
* enabled: a boolean to indicate if the checkbox is inactive or not. If false it will not be possible to type text in the input and the sprite will be blended with c_gray.
* text: the text to be displayed on the input and also the string value of the current text
* label: the label put on the left of the input text
* labelOffset: the amount in pixels that the label get offset from the input text
* textMaxCharacters: limit the amout of characters that can be typed. Remember that the text size is limited by the input width too.
* guiSprite: the sprite index to be used by the 9-slices algorithm
* guiSpriteFocus: the sprite index to be used by the 9-slices algorithm when the input is selected
* fontType: the font resource to be used in the text
* fontScale: the scale of the font to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* textOffset: the x-axis displacement of the text in relation to the input
* selectionOffset: the y-axis displacement of the selection rectangle from the top and bottom border
* selectAllOnClick: when you click, it auto-selects all text

### objGUISlider
It’s a bar with a slider that can be used to select a range of values between a maximum and a minimum.
* width: the width of the slider bar
* height: the height of the slider bar
* guiSprite: the sprite index to be used by the 9-slices algorithm to draw the slider bar
* widthSlider: the width of the slider button inside the bar
* heightSlider: the height of the slider button inside the bar
* guiSpriteSlider: the sprite index to be used by the 9-slices algorithm to draw the slider bar
* valueDrawPosition: indicates where and if a text will be drawn on the sprite. Use "" to do not draw any text and these constants to show where you want a text to be drawn: TOP, BOTTOM, LEFT, RIGHT
* valuePrefixText: a text that appear before the value.
* valuePosfixText: a text that appear after the value.
* valueMin: the minimum value that the slider will hold.
* valueMax: the maximum value that the slider will hold.
* fontType: the font resource to be used in the text
* fontScale: the scale of the font to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* valueUpdate: if you change this value the slider will auto detect it and will change the position of the button accordingly. This value must be between minimum and maximum.
* valueUpdatePercentual: if you change this value the slider will auto detect it and will change the position of the button accordingly. This value must be between 0 and 100.
* valueFinal: this value should no be set, only consumed. It is the actual value calculated using valueMin, valueMax and the position of the slider button.

### objGUIDialogBox
It draws a panel, draws a given text character by character and play a sound. When the string have more height that the box, an arrow is shown and a user click is needed to continue displaing the text. If the user click and the text is in the proccess of being drawn the timer between each letter will be decreased.
* width: the width of the box
* height: the height of the box
* guiSprite: the sprite index to be used by the 9-slices algorithm
* origin: the point of origin of the box. Use the constants GUI_TOPLEFT or GUI_CENTER
* fontType: the font resource to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* textOffset: the border offset in pixels that the text will be drawn in the box.
* text: the text that will be displayed
* textTimer: how many steps will be waited between each letter to appear.
* dontNeedToBeOnFocus: if set true, will capture any click on the screen and any keystroke
* sound: the sound resource that will play each time a character appear.

### objGUIContentPanelText
It draws a box where you can put a big text and it’s scrollable. Text is clipped to the next line by the box width. The scroll bar and mouse wheel are fully functional.
* text: the text that will be displayed
* width: the width of the box
* height: the height of the box
* fontType: the font resource to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* textOffset: the border offset in pixels that the text will be drawn in the box.
* scrollWidth: the width of the scroll that will be positioned on the left of the box.

### objGUIContentPanelObject
It draws a box where you can put GUI components that can be scrolled up and down. Place your components and layout them inside it. Add each component to the lstContent with ds_list_add(). The "buttons and labels" will be activated and deactivated if they are inside or outside the box. The scroll bar and mouse wheel are fully functional.
* width: the width of the box
* height: the height of the box
* heightIncrement: the "line height", an amount in pixels that get scrolled up and down.
* scrollWidth: the width of the scroll that will be positioned on the left of the box.
* lstContent: the list of objects that is inside the box. You need to provide this value.

## Objects

### objInitializer
This object is placed on the first room of the game. It will initializes and create every object that needs to be created at the start of the game. Think of it as a hub for initialization.

What id does:
* Hold a place for your enums and global variables
* Load the Always On sounds
* Read the Ini file and setup the game sound
* Create essential objects
* At the end, it goes to your main room

### objPause
When you create this object it will instantly pauses the game. There is a step by step proccess to it.
1. Creates a screenshot of the screen and save it as a sprite. This is the best way that I found to get all things and the GUI.
2. Creates and setup a list of what it deactivates and the exceptions that should not be deactivated. This way, when the game is unpaused, it only reactivates whats was activated before.
3. It deactivates all things that are activated and are not exceptions and put them on a list.
4. It prints the screen shot and a message that can be suppressed if the variable ‘suppress’ is set to true.
5. When destroyed or the space bar is pressed (if not supressed) it reactivates all instances that are listed and cleans up the sprite and the lists.

### objModal
This object is created by the function gui_modal. You can change the general appearence and position of the modal here.
* fontType: the font resource to be used in the text
* fontColor: the colour code to be used in the text Ex.: c_white
* textOffset: the border offset in pixels that the text will be drawn in the box.
* width: the width of the box
* height*: it’s internal and dictaded by the text and the amount of options inside the box.

### objModalButton
It’s created by the objModal and should not be created separately.

### objMouseGui
This object is created at the game start and is persistent. It’s sole purpose is to improve performance and hold the mouse_x_to_gui and mouse_y_to_gui variables instead of been called by the GUI objects in every Step event.

### objMusicBox
This object is persistent and created at the start of the game on the objInitializer. It controls what musics are playing and in which rooms. It keep them playing and randomise the next.
* playlistA: the array that contains the music resources that needs to be played on the standard rooms (Rooms A).
* playlistB: the array that contains the music resources that needs to be played on the alternative rooms (Rooms B).
* lstAltRooms: the list that have the room resources to the B Rooms.

### objParticleEngine
This object is persistent and created at the start of the game on the objInitializer. It creates the Particle System to spawn particles above and below. Here you can centralize the creation of all you particles.

### objShake
This object is created by the function screen_shake() and should only be called there.

### objGamepadDetector
This object is persistent and created at the start of the game on the objInitializer. It detects if a controller is connected and sets the global.connected_gamepad. If no gamepad is connected it sets the variable to -1. Otherwise it sets the port that the gamepad is connected.

As this object uses the Async event to detect the gamepad, it's pretty safe to plug and unplug a gamepad mid-game. All check_key() functions are prepared to handle this.

## OptionsMenu

### pnlOptions
This object is placed at the roomOptions and should be changed to better fit your game. It creates the sliders for sound and music and save the Ini file when the player exits the room.
