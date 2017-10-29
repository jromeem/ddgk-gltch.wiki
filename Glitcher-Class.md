## Basics
### Setting up your canvas
`PImage img1 = size(a, b);`  

`a` - width of your canvas

`b` - height of you canvas

```
void setup()
{
  size(400, 400);
}
```
---
### Loading and displaying an image
`PImage img1 = loadImage(a);`

`a` - the path of the image file

```
void setup()
{
  size(400, 400);
  PImage apples = loadImage("images/apples.jpg");
}
```
---
`image(a, b, c);`

`a` - PImage variable

`b` - the x coordinate anchor of the top left corner of the image

`c` - the y coordinate anchor of the top left corner of the image

```
void setup()
{
  size(400, 400);
  PImage apples = loadImage("images/apples.jpg");
  image(apples, 0, 0);
}
```
---
### Using `ImageMode`  
`imageMode(a);`

`a` - The desired image mode 

```
void setup()
{
  size(400, 400);
  PImage apples = loadImage("images/apples.jpg");
  imageMode(CORNERS);
  image(apples, 100, 100, 300, 300);
}
```
---
### Resizing an image  
`img.resize(a, b);`

`a` - the new width of the image

`b` - the new height of the image

```
void setup()
{
  size(400, 400);
  PImage apples = loadImage("images/apples.jpg");
  apples.resize(100, 100);
  image(apples, 250, 250);
}
```
---
## Draw Loop + Animation
Everything within `setup()` is run once. And everything within `draw()` is run multiple times. You can achieve the illusion of animation by changing the values within the `draw()` loop. The commands in `setup()` always run before `draw()` starts running.

```
// set the initial position as 2
int positonX = 2;

// everything within setup is run once
void setup()
{
  // the canvas is built once
  size(400, 400); 
}

// everything in draw runs repeatedly
void draw()
{
  // draw a white background
  background(255, 255, 255);
  
  // draw a circle at the location
  ellipse(100, positonX, 50, 50);
  
  // increase the position but one
  positonX = positonX + 1;
}
```
## Shifting

## Pixelating

## Offsetting

## Channel Shifting