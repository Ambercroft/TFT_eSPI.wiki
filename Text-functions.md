# Text functions
### drawNumber(long NUM, int32_t X0, int32_t Y0, uint8_t H); == conficting ==
Draw a long integer with height?? font??
* NUM >> Value to draw.  
* X0,Y0 >> Origin point.  
* H >> Optional. 
?? is this font or height ??
* Return a uint16_t ?? 

### drawChar(uint16_t CHAR, uint32_t X0, uint32_t Y0, uint8_t H); ??
Draw a unicode character onto the screen. Use font/height.  
* CHAR >> Character to draw.  
* X0,Y0 >> Origin point.  
* H >> Optional.  Is this font or height?
Ref : See setting fonts before use.     

### drawFloat(float NUM, int32_t X0, int32_t Y0, uint8_t H, FONT); == conficting ==
Draw a float number with height?? font?? Prints seven non zero digits maximum.  
* NUM >> Value to draw.  
* X0,Y0 >> Origin point.  
* H >> Optional. 
* H >> Height optional??  
* F >> font optional ??  
* Return a uint16_t ??  
* Colour predefined in Text colour??

### drawString(STRING, uint32_t X0,uint32_t Y0, uint8_t FONT);
Draw string with padding if defined.
* STRING >> variable (const String&) or "" (const char*) to draw.
* X0,Y0 >> position
* FONT >> Optional ?
* Colour predefined in Text Colour??

### drawCentreString(STRING, uint32_t X0,uint32_t Y0, uint8_t FONT);
Draw string centred on X0.  
* STRING >> variable (const String&) or "" (const char*) to draw.  
* X0,Y0 >> position  
* FONT >> Optional ?  
* Colour predefined in Text Colour??  
* Is it FONT or H?  
* DEPRECATED ?  
Note: Left justified is drawString().  

### drawRightString(STRING, uint32_t X0,uint32_t Y0, uint8_t FONT);
Draw string right justified to X0.  
* STRING >> variable (const String&) or "" (const char*) to draw.  
* X0,Y0 >> position  
* FONT >> Optional ?  
* Colour predefined in Text Colour??  
* DEPRECATED ? 
Note: Left justified is drawString(). 

### setCursor(x,y,?);
* x,y >> Set the cursor position to x,y
* ? >> Another parm optional ?
### getCursorX();
* Returns X int?
### getCursorY();
* Returns Y int?
### setTextColor(FOREGROUND,BACKGROUND);
* FOREGROUND >> required colour number
* BACKGROUND >> optional colour number
### setTextSize(M);
* M >> multiplier of font size?
### setTextWrap(TRUE/FALSE);
### setTextDatum()	KEYWORD2
### getTextDatum()	KEYWORD2
### setTextPadding()	KEYWORD2
### getTextPadding()	KEYWORD2
# Print functions
### print(TEXT,TYPE);
* TEXT >> "", *pointer, NUM
* TYPE >> CHR, HEX, DEC, OCT = Optional, DEFAULT CHR
### println(TEXT,TYPE);
* TEXT >> "", *pointer, NUM
* TYPE >> CHR, HEX, DEC, OCT = Optional, DEFAULT CHR
* print(); with the addition of lf & cr
# Font functions
### setFreeFont()	KEYWORD2
### setTextFont(FONT);
### textWidth()	KEYWORD2
### fontHeight()	KEYWORD2
