# Overview
The ImageBox controller acts as a manager for the underlying [ImageBlock](https://github.com/LiruJ/GuiCookie/wiki/ImageBlock) component. This is a mostly empty class, existing purely to make interacting with dedicated image boxes easier.

# Components
## [ImageBlock](https://github.com/LiruJ/GuiCookie/wiki/ImageBlock)
_public, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

The underlying image block.

# Properties
## ClippingMode
_ClippingMode_

This is used to determine how the image is drawn based on the size of the element itself.

## Texture
_Texture2D_

The image texture that is drawn.

## Colour
_Color?_

The colour applied to the image.

## Image
_Image_

The image that is displayed.

# Functions
## SetImageFromName(string)
_public, void_

Finds the image with the given name in the [ResourceManager](https://github.com/LiruJ/GuiCookie/wiki/ResourceManager) and sets the image to it.

Throws an exception if the image with the given name does not exist.