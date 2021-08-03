GuiCookie handles element graphics through the use of a stylesheet. This document is an XML file outlining the resources used and how specifically to use them in order to draw each element.

In Visual Studio, make a new folder in the Content folder, in this example the folder will be called "Gui". Within this folder, add a new XML file via Visual Studio's Add New Item menu. In this example, the stylesheet will be called "Style.xml". Add a new node to this file called "Main".

## Resources
Within this main node, a node named "Resources" should be created. This node describes the content required by the style in order to render, such as fonts, colours, and images. An attribute called "Folder" can be added to the resources node to specify the folder within the Content folder where these resources are held, especially useful if your UI will have multiple stylesheets.

### Colours
A node called "Colours" can be added to the resources node. Each colour added under this node will have its node name used as its name, and the "Colour" attribute will be parsed into a colour. This can be a hex value if the attribute starts with the '#' symbol, RGB value if it starts with the '*' symbol, or the name of Monogame colour can be used.

```xml
<Resources>
    <Colours>
        <HexColour Colour="#BABCDF"/>
        <RGBColour Colour="*255, 0, 126"/>
        <MonoGameColour Colour="CornflowerBlue"/>
    </Colours>
</Resources>
```

### Fonts
A node called "Fonts" can be added to the resources node. Each font added under this node will have its node name used as its name, and the "URI" attribute will describe the location of the .spritefont relative to the content folder (without the file extension). This will then be loaded via Monogame's ContentManager when the stylesheet is loaded.

```xml
<Resources>
    <Fonts>
        <ButtonFont URI="Gui\\ButtonFont"/>
    </Fonts>
</Resources>
```

### Images
A node called "Images" can be added to the resources node. Images are the most complex resource type to add, but are also the most powerful. Each image added under this node will have its node name used as its name, and its "URI" attribute will describe the location of the image file relative to the content folder (without the file extension) much the same as a font. This image node can also have a "Tilemap" attribute, which takes a comma-separated Point value describing how many tiles wide and tall the image is.

If an image has the Tilemap attribute, any images added as a child node will automatically use this information. The first child image will automatically use the tile at 0, 0, this tile position will be incremented along the x axis, then the y axis, for each successive child. The tile position can also be set with the "Tile" attribute of a child image node, with the next child image incrementing the tile position from there. If a specific area is required, rather than a tile position, the "Bounds" attribute can be added to the child image node instead, taking a comma-separated rectangle (x, y, width, height).

In this example, a 200x200 image is used with a tilemap size of 4x4 (50x50 for each tile). Five child images are defined using tiles, and one child is defined with bounds. The tiles use the positions {0, 0}, {1, 0}, {3, 0}, {0, 1}, and {1, 1} respectively.

```xml
<Resources>
    <Images>
        <MainMenu URI="Gui\\MainMenu" Tilemap="4, 4">
            <Pane/>
            <Button/>
            <ButtonPressed Tile="3, 0"/>
            <Inlay/>
            <List/>
            <Slider Bounds="0, 25, 25, 25"/>
        <MainMenu/>
    </Images>
</Resources>
```

Combined, the resources node will look something like this.

```xml
<Resources>
    <Colours>
        <HexColour Colour="#BABCDF"/>
        <RGBColour Colour="*255, 0, 126"/>
        <MonogameColour Colour="CornflowerBlue"/>
    </Colours>
    <Fonts>
        <ButtonFont URI="Gui\\ButtonFont"/>
    </Fonts>
    <Images>
        <MainMenu URI="Gui\\MainMenu" Tilemap="4, 4">
            <Pane/>
            <Button/>
            <ButtonPressed Tile="3, 0"/>
            <Inlay/>
            <List/>
            <Slider Bounds="0, 25, 25, 25"/>
        <MainMenu/>
    </Images>
</Resources>
```

## Styles
With resources done, styles can now be added. Add a new node under the main node named "Styles". Under this styles node, add a new node with the desired name of the style, in this example, "Default" will be used.

Under this default node, add a new node called "SliceFrame", this is what is used to determine how this style looks. Add an attribute called "Image" to the SliceFrame node, the value of this attribute should be the name of the desired image defined in the Resources node. Add an attribute called "NineSlice", this determines how to cut up the image when drawing the element's texture. The value of this attribute can be set to "Thirds", splitting the image up into 9 sections for the edges, corners, and centre pieces. Finally, an attribute named "Colour" can be added to recolour the image as it's drawn, this can be hex, rgb, Monogame constant, or can refer to a colour resource by prefixing the colour name with the '$' symbol.

```xml
<Styles>
    <Default>
        <SliceFrame Image="Pane" NineSlice="Thirds" Colour="$HexColour">
    </Default>
</Styles>
```