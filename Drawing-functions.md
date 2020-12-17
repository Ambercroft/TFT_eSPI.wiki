# Primitives
### drawPixel(X,Y,COLOUR);
### drawLine(X0,Y0,X1,Y1,COLOUR);
### drawFastVLine(X0,Y0,H,COLOUR);
### drawFastHLine(X0,Y0,W,COLOUR);

# Shapes
## Outline
### drawRect(X,Y,H,W,COLOUR);
### drawRoundRect()	KEYWORD2
### drawEllipse(X,Y,rX,rY,COLOUR);?
### drawCircle(X,Y,R,COLOUR);
### drawCircleHelper()	KEYWORD2
### drawTriangle(X0,Y0,X1,Y2,X2,Y3,COLOUR);
* X0,Y0 >> Peak
* X1,Y1 >> Bottom left
* X2,Y2 >> Bottom right

## Fill
### fillRect(X,Y,H,W,COLOUR);
* X,Y >> centre point
* R >> radius
* COLOUR >> optional?
### fillCircle(X,Y,R,COLOUR);
* X,Y >> centre point
* R >> radius
* COLOUR >> optional?
### fillScreen(COLOUR);
* COLOUR >> See colours for acceptable formats

### fillRoundRect()	KEYWORD2
### fillCircleHelper()	KEYWORD2
### fillEllipse()	KEYWORD2
### fillTriangle(X0,Y0,X1,Y2,X2,Y3,COLOUR);
***

## SORT ME