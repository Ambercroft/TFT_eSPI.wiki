# Text functions
### drawNumber(NUM,X,Y,H); ?
* H >> optional
### drawChar(CHAR,X,Y,H); ?
* H >> optional
### drawFloat(NUM,X,Y,H,F); ?
* H >> Height optional?
* F >> font optional ?
* Return value ?
### drawString(STRING,X,Y,FONT);
* STRING >> variable or "" 
* X,Y >> position
* FONT >> Optional ?
### drawCentreString(STRING,X,Y,FONT);
* Is it FONT or H?
* DECPRECATED ?
### drawRightString(STRING,X,Y,FONT);
* DECPRECATED ?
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
