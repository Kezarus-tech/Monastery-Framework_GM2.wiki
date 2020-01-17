# Language Support

When you create your game with Language Support from the start it's easier than to put it in the end of your game development and have to change a bunch of things. Even if you don't use other languages, the Language Support gives you a nice archive system for you to put all the user readable text. So it eases your life when you have to get the text through a proof reader.

The Language Support are prepared for Latin characters and also for Cyrillic, Japanese and Chinese. And it's easy to add another language for the ride.

## Step by Step
1. On the Game Maker Studio, add your language archive (English.txt) at Included Files-> Framework-> Languages
2. This name should also be in the languages array on pnlLanguage->Create
3. At the begining of the archive put the font-family that it should use. Like so: <FONT-FAMILY>|LATIN
4. Add your font family at Included Files-> Framework-> Languages-> Fonts
5. This font family is setup by lang_font_load. So be sure that they are correct
6. The language archive is a key/value pair separeted by "|"(pipe). So if you want a text in portuguese to apear saying "Goodbye", you shoud use: Goodbye|Até mais. This makes easier for you when coding some text instead of adding a cryptic key like: 556|Até mais. It works but will drive you crazy in the long run. So put a key text that makes sense!
7. Whenever you want a text to show it many translations setup by the Language Support just use the lang() function. And give it the key that you want. your code should be like this at the end:
`var text = lang("Goodbye");`


## The Architecture

### Global Variables
These variables shoud NEVER be changes outside of the Framework. Don't do it.

* global.language: stores the language that is stored at the CONFIG.INI of your game and is loaded from there by the function lang_initialize()
* global.language_map: this stores all key/value pairs and is set by the function lang_load() whenever you change the language on the Language Support Screen
* global.language_font_family: this have the strings LATIN, CYRILLIC, JAPANESE and CHINESE and is set by the function lang_load()

### The Language Support Screen
You can (and should!!!) modify this screen for your game. The only important things is that you need to call `lang_load()` passing the archive name without the extension.