# Colour functions
### setTextColor(FOREGROUND,BACKGROUND);
* FOREGROUND >> required
* BACKGROUND >> optional
Adding background colour overwrites existing text automatically 
### pushColor() KEYWORD2
### pushColors() KEYWORD2
### writeColor()	KEYWORD2
### color565(R,G,B); ?
* 5 bits for Red from #FF
* 6 bits for Green from #FF
* 5 bits for Blue from #FF
### color8to16()	KEYWORD2
### color16to8()	KEYWORD2
### color16to24()	KEYWORD2
### color24to16()	KEYWORD2
### alphaBlend()	KEYWORD2
### alphaBlend24()	KEYWORD2
# Colours
## Predefined  <Insert in Alphabetical order> 
* TFT_BLACK
* TFT_BLUE
* TFT_BROWN
* TFT_CYAN
* TFT_GREEN
* TFT_GREY ?
* TFT_MAGENTA
* TFT_ORANGE ?
* TFT_WHITE
* TFT_YELLOW

* TFT_RED
## User defined  < From code : Verify before use >
* #define NAME 0x0000
* 0x0000 >> BLACK
* 0x1F00 >> BLUE
* 0x38E0 >> BROWN
* 0x79E0 >> BROWN ish?
* 0x7FF0 >> CYAN
* 0x5AEB >> GRAY
* 0x7BEF >> GRAY DARK
* 0xBDF7 >> GRAY LIGHT
* 0x7E00 >> GREEN
* 0xFBE0 >> ORANGE
* 0xF81F >> PINK
* 0xF800 >> RED
* 0xFFFF >> WHITE
* 0xFFE0 >> YELLOW

***

## SORT ME
Put function here if uncertain the position to be placed on page.