# TFT_eSPI  CLASS

## Display Settings
### int32_t h=height(void); ?? int32 or int16
Return the pixel height of the display.  
Ref: _setRotation(); getRotation();_   

### int32_t w=width(void); ?? int32 or int16
Return the pixel width of the display.  
Ref: _setRotation(); getRotation();_  

# Functions
### setRotation(uint8_t n);
Rotate the screen orentation 
* n >> 0 - 3 Clockwise rotation 90 degree steps
* n >> 4 - 7 BMP drawing ?? separate for BMP  
### getRotation(void);
Returns rotation value 
* return uint_8   
Ref: _setRotation()_

### invertDisplay(bool i);
Inverts the display colours.
* i >> 0 normal, 1 invert ( can use TRUE / FALSE )

### setAddrWindow(int32_t X0,int32_t Y0, int32_t W, int32_t H);
Define an area to receive a a stream of pixels
* X0,Y0 >> origin
* W, H >> Width, Height in pixels

### setWindow(int32_t X0,int32_t Y0, int32_t X1, int32_t Y1);
Define an area to receive a a stream of pixels
* X0,Y0 >> origin
* X1,Y1 >> end point

### setViewport() KEYWORD2 =NO MATCH=
### resetViewport() KEYWORD2 =NO MATCH=
### getViewportX()	KEYWORD2 =NO MATCH=
### getViewportY() KEYWORD2 =NO MATCH=
### getViewportWidth()	KEYWORD2 =NO MATCH=
### getViewportHeight()	KEYWORD2 =NO MATCH=
### getViewportDatum()	KEYWORD2 =NO MATCH=
### frameViewport() KEYWORD2 =NO MATCH=

***

## SORT ME
Put function here if uncertain the position to be placed on page.

### pushBlock() KEYWORD2 =NO MATCH=
### pushPixels() KEYWORD2 =NO MATCH=

### tft_Read_8() KEYWORD2
### begin_SDA_Read()	KEYWORD2
### end_SDA_Read()	KEYWORD2

### setSwapBytes()	KEYWORD2
### getSwapBytes()	KEYWORD2
### drawBitmap()	KEYWORD2
### drawXBitmap()	KEYWORD2
### setPivot	KEYWORD2
### getPivotX	KEYWORD2
### getPivotY	KEYWORD2
### readRect	KEYWORD2
### pushRect(X,Y,W,H,IMG);
### pushImage	KEYWORD2
### readRectRGB	KEYWORD2

### decodeUTF8	KEYWORD2
### write	KEYWORD2
### setCallback	KEYWORD2
### fontsLoaded	KEYWORD2
### spiwrite	KEYWORD2
### writecommand	KEYWORD2
### writedata	KEYWORD2
### commandList	KEYWORD2
### readcommand8	KEYWORD2
### readcommand16	KEYWORD2
### readcommand32	KEYWORD2

### initDMA	KEYWORD2
### deInitDMA	KEYWORD2
### pushImageDMA	KEYWORD2
### pushPixelsDMA	KEYWORD2
### dmaBusy	KEYWORD2
### dmaWait	KEYWORD2
### startWrite	KEYWORD2

### endWrite	KEYWORD2
### setAttribute	KEYWORD2
### getAttribute	KEYWORD2
### getSetup	KEYWORD2
### getSPIinstance	KEYWORD2

