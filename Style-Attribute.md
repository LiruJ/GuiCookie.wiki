# Overview
A style attribute describes a certain aspect of a style. For example; the SliceFrame attribute allows an image to be specified along with some parameters, this is then used when drawing the element's frame to determine colour, image, slice sizes, and more.

Every style attribute has an optional Name parameter which allows for multiple of the same attribute type to be added to a single style. No default GuiCookie behaviour uses this functionality, but it can be used for custom styles.
```xml
    <SliceFrame/>
    <SliceFrame Name="InnerArea"/>
```
# List of Default Style Attributes
* [SliceFrame](https://github.com/LiruJ/GuiCookie/wiki/SliceFrame)
* [Font](https://github.com/LiruJ/GuiCookie/wiki/Font)
* [Content](https://github.com/LiruJ/GuiCookie/wiki/Content)