## Retrieving output

### Retrieving BufferedImage of Pile

If you would like to use the Pile's output image without saving you can retrieve a BufferedImage as output using `getOutput()`. Be sure to use `updateGraphics()` if you have made any changes beforehand.

### Saving as image

To save the Pile output simply use `savePile(String filename)`. Be sure to use the extension `.PNG`, as the saved image will be a PNG. You can also use a `File` object to specify the location.