## Basics
### Setting up your canvas:  
`PImage img1 = size(a, b);`  
`a` - width of your canvas  
`b` - height of you canvas  

example:
```
void setup()
{
  size(900, 600);
}
```
### Loading an image:  
`PImage img1 = loadImage(a);`  
`a` - the path of the image file  

example:
```
void setup()
{
  size(900, 600);
  PImage apples = loadImage('images/apples.jpg');
}
```
### Displaying an image onto the canvas:  
`image(a, b, c);`  
`a` - PImage variable  
`b` - the x coordinate anchor of the top left corner  
`c` - the y coordinate anchor of the top left corner  

example:
```
void setup()
{
  size(900, 600);
  PImage apples = loadImage('images/apples.jpg');
  image(apples, 0, 0);
}
```

## Draw Loop + Animation

## Shifting

## Pixelating

## Offsetting

## Channel Shifting

## 



