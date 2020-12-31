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
### Default colour definitions
* TFT_BLACK       0x0000      /*   0,   0,   0 */
* TFT_NAVY        0x000F      /*   0,   0, 128 */
#define TFT_DARKGREEN   0x03E0      /*   0, 128,   0 */
#define TFT_DARKCYAN    0x03EF      /*   0, 128, 128 */
#define TFT_MAROON      0x7800      /* 128,   0,   0 */
#define TFT_PURPLE      0x780F      /* 128,   0, 128 */
#define TFT_OLIVE       0x7BE0      /* 128, 128,   0 */
#define TFT_LIGHTGREY   0xD69A      /* 211, 211, 211 */
#define TFT_DARKGREY    0x7BEF      /* 128, 128, 128 */
#define TFT_BLUE        0x001F      /*   0,   0, 255 */
#define TFT_GREEN       0x07E0      /*   0, 255,   0 */
#define TFT_CYAN        0x07FF      /*   0, 255, 255 */
#define TFT_RED         0xF800      /* 255,   0,   0 */
#define TFT_MAGENTA     0xF81F      /* 255,   0, 255 */
#define TFT_YELLOW      0xFFE0      /* 255, 255,   0 */
#define TFT_WHITE       0xFFFF      /* 255, 255, 255 */
#define TFT_ORANGE      0xFDA0      /* 255, 180,   0 */
#define TFT_GREENYELLOW 0xB7E0      /* 180, 255,   0 */
#define TFT_PINK        0xFE19      /* 255, 192, 203 */ //Lighter pink, was 0xFC9F      
#define TFT_BROWN       0x9A60      /* 150,  75,   0 */
#define TFT_GOLD        0xFEA0      /* 255, 215,   0 */
#define TFT_SILVER      0xC618      /* 192, 192, 192 */
#define TFT_SKYBLUE     0x867D      /* 135, 206, 235 */
#define TFT_VIOLET      0x915C      /* 180,  46, 226 */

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



// Next is a special 16 bit colour value that encodes to 8 bits
// and will then decode back to the same 16 bit value.
// Convenient for 8 bit and 16 bit transparent sprites.
#define TFT_TRANSPARENT 0x0120 // This is actually a dark green

// Default palette for 4 bit colour sprites
static const uint16_t default_4bit_palette[] PROGMEM = {
  TFT_BLACK,    //  0  ^
  TFT_BROWN,    //  1  |
  TFT_RED,      //  2  |
  TFT_ORANGE,   //  3  |
  TFT_YELLOW,   //  4  Colours 0-9 follow the resistor colour code!
  TFT_GREEN,    //  5  |
  TFT_BLUE,     //  6  |
  TFT_PURPLE,   //  7  |
  TFT_DARKGREY, //  8  |
  TFT_WHITE,    //  9  v
  TFT_CYAN,     // 10  Blue+green mix
  TFT_MAGENTA,  // 11  Blue+red mix
  TFT_MAROON,   // 12  Darker red colour
  TFT_DARKGREEN,// 13  Darker green colour
  TFT_NAVY,     // 14  Darker blue colour
  TFT_PINK      // 15