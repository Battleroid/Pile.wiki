# Introduction

Pile is a basic image stitching library of sorts. You give it so many images, it puts them together into one big image. That's pretty much the entirety of what it does. There's still some clean up and improvements to be made, but most of them aren't anything too important.

## Creating Piles

### Creating a Pile with explicit size

Pile can be used in a variety of ways, but the most intuitive is to provide a fixed number of rows and columns. This can be easily done using the following two constructors:

```java
Pile(int rows, int cols, BufferedImage[] images, boolean maintainAspectRatio)
```

The cell size is not specified here with this constructor. Instead the cell size is determined by the longest side of all the images given. If you would like to force a specific cell size, just use: 

```java
Pile(int length, int rows, int cols, BufferedImage[] images, boolean maintainAspectRatio)
```

Sample of explicit rows and columns:

![Pile Comparison with Cat](https://raw.githubusercontent.com/Battleroid/pile-cam-inversion-demo/master/pile_comparison.png)

### Creating a Pile on autopilot

If you would prefer a more automatic approach to creating the Pile, simply use the following constructor:

```java
Pile(BufferedImage[] images, boolean maintainAspectRatio)
```

The Pile will try to create the create the closest square possible given the number of images, eliminating empty rows as necessary. In addition to creating the appropriate grid size, it'll use the longest side of all the provided images for the cell size.

### Modifying a Pile past initialization

Say after you create a Pile object you would not only like to explicitly set a row and column size, but you'd also like to set the length, and or possibly change the entire BufferedImage array. Well you can do all of that with a few methods.

* Set the images to a new BufferedImage array: `setImages(BufferedImage[] images)`
* Set grid cell size length: `setLength(int length)`
* Set rows and columns: `setRows(int rows)` & `setCols(int cols)`
* Clear the entire set of images: `clearPile()`
* Change from explicitly set rows, columns and length to automatic 'best sized' solution as used in `Pile(BufferedImage[] images, int maintainAspectRatio)` and call `updateGraphics()` in one go: `selfAdjust()`

#### Note!

After you've made these changes the Pile object's image will not be updated until the method `updateGraphics()`. This will adjust the image to the parameters you set previously. Including the rows, columns, length, images, background color, etc.

`updateGraphics()` defaults to calling `updateGraphics(false, false)`. If you have a smaller number of images than the grid size you may wish to use wrapping. Wrapping will loop through the images continuously when building the stitched image.

## Retrieving output

### Retrieving BufferedImage of Pile

If you would like to use the Pile's output image without saving you can retrieve a BufferedImage as output using `getOutput()`. Be sure to use `updateGraphics()` if you have made any changes beforehand.

### Saving as image

To save the Pile output simply use `savePile(String filename)`. Be sure to use the extension `.PNG`, as the saved image will be a PNG. You can also use a `File` object to specify the location.