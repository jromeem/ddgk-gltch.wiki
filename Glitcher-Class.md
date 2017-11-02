## Shifting
Shifting a segment of an image horizontally

`glitch.shiftSegment(a, b, c);`

`a` - upper y-cordinate of the segment

`b` - lower y-cordinate of the segment

`c` - amount to shift the segment

```
PImage img1;
Glitcher glitch;

void setup()
{
  // set the canvas size
  size(400, 400);
  
  // load an image
  img1 = loadImage("images/apples.jpg");
  
  // create a new glitcher object using img1
  glitch = new Glitcher(img1);

  // shift the segment
  glitch.shiftSegment(150, 250, 200);
  
  // display the resulting glitched image
  image(glitch, 0, 0);
}
```
---
Shifting a segment of an image vertically

`glitch.vshiftSegment(a, b, c);`

`a` - upper x-cordinate of the segment

`b` - lower x-cordinate of the segment

`c` - amount to shift the segment

```
PImage img1;
Glitcher glitch;

void setup()
{
  // set the canvas size
  size(400, 400);
  
  // load an image
  img1 = loadImage("images/apples.jpg");
  
  // create a new glitcher object using img1
  glitch = new Glitcher(img1);

  // shift the segment
  glitch.vshiftSegment(150, 250, 200);
  
  // display the resulting glitched image
  image(glitch, 0, 0);
}
```
## Pixelating


## Offsetting

## Channel Shifting
