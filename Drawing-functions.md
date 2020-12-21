# Primitives
### drawPixel(X,Y,COLOUR); =NO REF=
Set a pixel to COLOUR
* X0,Y0 >> point

### readPixel(int32_t X0, int32_t Y0);
Read 565 format pixel colours from a pixel.
* X0,Y0 >> point
Returns uint16_t ( 565pixel format );

### drawLine(uint32_t X0, uint32_t Y0, uint32_t X1, uint32_t Y1, uint32_t COLOUR);
Draw a line between two points with COLOUR.  
* X0,Y0 >> Origin  
* X1,Y1 >> End point  
* COLOUR : See standard colour types  

### drawFastVLine(uint32_t X0, uint32_t Y0, uint32_t H, uint32_t COLOUR);
Draw a line between two points, vertical offset with COLOUR.  
* X0,Y0 >> Origin  
* H >> End point offset  
* COLOUR : See standard colour types  

### drawFastHLine(uint32_t X0, uint32_t Y0, uint32_t W, uint32_t COLOUR);
Draw a line between two points, horizontal offset with COLOUR.  
* X0,Y0 >> Origin  
* W >> End point offset  
* COLOUR : See standard colour types.  

# Shapes
## Outline
### drawRect(X,Y,H,W,COLOUR);
### drawRoundRect(X,Y,H,W,COLOUR);
### drawEllipse(uint32_t 32 X0, uint32_t Y0, uint32_t RX, uint32_t RY, uint32_t COLOUR);
Draw an ellispe with COLOUR.  
* X0,Y0 >> Centre point  
* RX >> X Radius  
* RY >> Y Radius    
* COLOUR : See standard colour types. 

### drawCircle(uint32_t 32 X0, uint32_t Y0, uint32_t R, uint32_t COLOUR);
Draw a circle with COLOUR.  
* X0,Y0 >> Centre point  
* R >> Radius  
* COLOUR : See standard colour types.  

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
* COLOUR >> optional ?

### fillRoundRect(X,Y,H,W,COLOUR);
### fillCircleHelper()	KEYWORD2
### fillEllipse(X,Y,rX,rY,COLOUR);
### fillTriangle(X0,Y0,X1,Y2,X2,Y3,COLOUR);
***

## SORT ME