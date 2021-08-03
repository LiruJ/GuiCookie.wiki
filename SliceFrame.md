# Overview
A SliceFrame attribute determines how a style's frame is drawn. This is done by specifying an image and some parameters to process it. By default, simply providing the name of an image defined in the Resources node along with the NineSlice attribute will slice that image into 9 sections; edges, corners, and the centre. These sections are then tiled or stretched to create an image the size of the element.

# XML Attributes
## Image
```xml
<SliceFrame Image="Button"/>
```
Specifies the image to be used. Note that this is not a path, but instead refers to an image defined in the Resources node.

If no image is provided, a solid colour will be used instead. This colour can be changed with the Colour attribute.

## NineSlice
```xml
<SliceFrame NineSlice="Thirds"/>
```
See [NineSlice](https://github.com/LiruJ/GuiCookie/wiki/NineSlice).

## Colour
```xml
<SliceFrame Colour="#ccffcc"/>
```
The colour applied to the image, or the colour of the solid block if no image is given.

See [Colour](https://github.com/LiruJ/GuiCookie/wiki/Colour).