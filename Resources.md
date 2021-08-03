# Overview
The resources node of a stylesheet defines fonts, images, and colours that are used for element styles.

A populated resources node looks like this:
```xml
<Resources Folder="Gui\\MainMenu">
    <Colours>
        <Button Colour="#BABCDF"/>
        <Hovered Colour="#EEEEEE"/>
        <Clicked Colour="#AAAAAA"/>
    </Colours>
    <Fonts>
        <Button URI="Gui\\ButtonFont"/>
        <Paragraph URI="Gui\\ParagraphFont"/>
    </Fonts>
    <Images>
        <MainMenu URI="Gui\\MenuSprites" Tilemap="4, 4">
            <Pane/>
            <Inlay/>
            <Button/>
        </MainMenu/>
    </Images>
</Resources>
```

# Nodes
## Root
```xml
<Resources Folder="Gui\\MainMenu">
```
The root Resources node is created under the Main node of the stylesheet, and defines an attribute for the folder. This folder is treated as the root for all resources defined under this node, removing the need to prefix it to every resource's path.

## Colours
```xml
<Colours>
    <HexColour Colour="#BABCDF"/>
    <RGBColour Colour="*255, 0, 126"/>
    <MonoGameColour Colour="CornflowerBlue"/>
</Colours>
```
The colours resource node allows colours to be defined once and used throughout the stylesheet with the `$` character. Note that the `$` character will have no effect for colours defined within the resources node.

See [Colour](https://github.com/LiruJ/GuiCookie/wiki/Colour).

## Fonts
```xml
<Fonts>
    <Button URI="Gui\\ButtonFont"/>
    <Paragraph URI="Gui\\ParagraphFont"/>
</Fonts>
```
Defines fonts to be used by styles with text. The URI refers to the MonoGame SpriteFont file relative to the [root folder of the resource node](https://github.com/LiruJ/GuiCookie/wiki/Resources#root) within the MonoGame Content folder. Note that the SpriteFont must be added to the content pipeline file of the MonoGame project, just like game content.

## Images


