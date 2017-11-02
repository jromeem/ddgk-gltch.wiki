## About / Setup
Instantiating an object of the `Glitcher` class uses a `PImage` type.

```
PImage img = loadImage("images/apples.jpg");
Glitcher glitch = new Glitcher(img); 
```

From there you can use the instance to glitch the image with the following glitching methods: shifting, pixelating, offseting, pixel sorting, channel shifting.

```
glitch.shiftSegment(10, 20, 30);
```

The `image` method is also overloaded to take in a `Glitcher` instance to display it to the canvas:

```
image(glitch, 0, 0);
``` 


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
`glitch.pixelate(a);`

`a` - amount to pixelate the image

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

  // pixelate the image
  glitch.pixelate(50);
  
  // display the resulting glitched image
  image(glitch, 0, 0);
}
```
## Offsetting
`glitch.offset(a, b, c, d, e);`

`a` - x-cordinate anchor of the area to offset

`b` - y-cordinate anchor of the area to offset

`c` - width of the area to offset

`d` - height of the are to offset

`e` - amount to offset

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

  // offset a part of the image
  glitch.offset(30, 40, 20, 20, 15);
  
  // display the resulting glitched image
  image(glitch, 0, 0);
}
```
## Pixel Sorting
`glitch.pixelSort(a, b);`

`a` - pixel sorting mode; one of three values:

- `0` - sorting by blackness threshold

- `1` - sorting by brightness threshold

- `2` - sorting by whiteness threshold

`b` - threshold value (between 0 - 1000)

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

  // pixel sort the image
  glitch.pixelSort(0, 200);
  
  // display the resulting glitched image
  image(glitch, 0, 0);
}
```
## Channel Shifting
