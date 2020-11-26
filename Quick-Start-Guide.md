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