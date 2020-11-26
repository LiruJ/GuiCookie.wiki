# Compiling
All instructions are written with Visual Studio in mind, although it should be easy enough to follow them with any other tool.

First, clone the project and build it in release mode. The dll file will be under GuiCookie/bin/Release. It is possible to add a reference in your Monogame project to the dll file directly, but it is recommended to copy and paste GuiCookie.dll, LiruGameHelper.dll, and LiruGameHelperMonogame.dll into your project and reference that.

# Making a Stylesheet
GuiCookie handles element graphics through the use of a stylesheet. This document is an XML file outlining the resources used and how specifically to use them in order to draw each element.

In Visual Studio, make a new folder in the Content folder, in this example the folder will be called "Gui". Within this folder, add a new XML file via Visual Studio's Add New Item menu. In this example, the stylesheet will be called "Style.xml". Add a new node to this file called "Main".

## Resources
Within this main node, a node named "Resources" should be created. This node describes the content required by the style in order to render, such as fonts, colours, and images. An attribute called "Folder" can be added to the resources node to specify the folder within the Content folder where these resources are held, especially useful if your UI will have multiple stylesheets.

### Colours
A node called "Colours" can be added to the resources node. Each colour added under this node will have its node name used as its name, and the "Colour" attribute will be parsed into a colour. This can be a hex value if the attribute starts with the '#' symbol, RGB value if it starts with the '*' symbol, or the name of Monogame colour can be used.

`<Resources>`\
&nbsp;&nbsp;`<Colours>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<HexColour Colour="#BABCDF"/>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<RGBColour Colour="*255, 0, 126"/>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<MonogameColour Colour="CornflowerBlue"/>`\
&nbsp;&nbsp;`</Colours>`\
`</Resources>`

### Fonts
A node called "Fonts" can be added to the resources node. Each font added under this node will have its node name used as its name, and the "URI" attribute will describe the location of the .spritefont relative to the content folder (without the file extension). This will then be loaded via Monogame's ContentManager when the stylesheet is loaded.

`<Resources>`\
&nbsp;&nbsp;`<Fonts>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<ButtonFont URI="Gui\\ButtonFont"/>`\
&nbsp;&nbsp;`</Fonts>`\
`</Resources>`

### Images
A node called "Images" can be added to the resources node. Images are the most complex resource type to add, but are also the most powerful. Each image added under this node will have its node name used as its name, and its "URI" attribute will describe the location of the image file relative to the content folder (without the file extension) much the same as a font. This image node can also have a "Tilemap" attribute, which takes a comma-separated Point value describing how many tiles wide and tall the image is.

If an image has the Tilemap attribute, any images added as a child node will automatically use this information. The first child image will automatically use the tile at 0, 0, this tile position will be incremented along the x axis, then the y axis, for each successive child. The tile position can also be set with the "Tile" attribute of a child image node, with the next child image incrementing the tile position from there. If a specific area is required, rather than a tile position, the "Bounds" attribute can be added to the child image node instead, taking a comma-separated rectangle (x, y, width, height).

In this example, a 200x200 image is used with a tilemap size of 4x4 (50x50 for each tile). Five child images are defined using tiles, and one child is defined with bounds. The tiles use the positions {0, 0}, {1, 0}, {3, 0}, {0, 1}, and {1, 1} respectively.

`<Resources>`\
&nbsp;&nbsp;`<Images>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<MainMenu URI="Gui\\MainMenu" Tilemap="4, 4">`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<Pane/>`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<Button/>`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ButtonPressed Tile="3, 0"/>`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<Inlay/>`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<List/>`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<Slider Bounds="0, 25, 25, 25"/>`\
&nbsp;&nbsp;&nbsp;&nbsp;`<MainMenu/>`\
&nbsp;&nbsp;`</Images>`\
`</Resources>`