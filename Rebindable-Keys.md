# Rebindable Keys

An easy to use and fast way to make your game able to Rebind Keys. You can set it to keyboard, mouse and gamepad without worring which function to call. It saves all inputs at CONFIG.INI. Just follow these steps and you are good to go.

## Step by Step
1. The root of changes occour at Scripts->Framework->Essentials->RebindKeys
2. At RebindKeysConfigs->PlayerActionEnum, change this enum to accommodate all player's inputs
3. At rebind_keys_initialize, change this list to have all inputs with Names and Values (follow  the example)

## Functions to Use
And you are set! Whenever you need to call the following functions just use the subistitute as follows:
* keyboard_check / mouse_check_button / gamepad_button_check 
    * Use -> check_key( PlayerActionEnum.[] )
* keyboard_check_pressed / mouse_check_button_pressed / gamepad_button_check_pressed
    * Use -> check_key_pressed( PlayerActionEnum.[] )
* keyboard_check_released / mouse_check_button_released / gamepad_button_check_released
    * Use -> check_key_released( PlayerActionEnum.[] )

## The Architecture

### Overview
Most of the heavy lifting is done by the check_key() functions and the maps. The gamepad is detected at anytime by the object objGamepadDetector that sets the global.connected_gamepad variable. The Rebind Keys Screen saves and detects changes in the input commands and saves them to CONFIG.INI archive. Those configurations are read by the function rebind_keys_load().

### Global Variables
These variables shoud NEVER be changed outside of the Framework. Don't do it.
You can, and should, use the connected_gamepad to get the gamepad for your axis controls.

* global.lstControls: stores the full list of commands and default key values for easy of use;
* global.key_mapping: stores the map with all the current key values to be checked;
* global.key_mapping_alt: stores the map with all the current alternate key values to be checked;
* global.connected_gamepad: the gamepad connected; whenever you need to call the gamepad with functions like gamepad_axis_value() use the global.connected_gamepad where it expects the "device" variable;

### The Rebind Keys Screen
You can (and should!!!) modify this screen for your game. You can safely remove the "Test Room" button but I advise you to surround with a "if( dev_version )" in case you need to check and debug if everything is alright.