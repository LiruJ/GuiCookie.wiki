# Overview
Colours allow raw strings to be parsed into MonoGame colours which can then be used to colour and tint graphics. Note that the British spelling "Colour" must be used in XML, as alternative spellings has not been implemented yet.

# Creation
## RGB
```xml
<Node Colour="*255, 0, 126"/>
<Node Colour="*255, 0, 126, 240"/>
```
Starting the string with the `*` character reads the string as an RGB colour with an optional alpha, separated by the `,` character.

## Hex
```xml
<Node Colour="#f2a"/>
<Node Colour="#f2a5"/>
<Node Colour="#ffccff"/>
<Node Colour="#ffccff77"/>
```
Starting the string with the `#` character reads the string as a hex colour with an optional alpha.

## Reference
```xml
<Node Colour="$PlayButton"/>
```
Starting the string with the `$` character attempts to find the colour resource with that name. This can be used to define a single colour scheme in a single place, which is then referenced by every style.

See [Colour Resource](https://github.com/LiruJ/GuiCookie/wiki/Resources#colours).

## MonoGame
```xml
<Node Colour="CornflowerBlue"/>
<Node Colour="LawnGreen"/>
<Node Colour="darkorange"/>
```
If the string does not start with a `*`, `#`, or `$` character, GuiCookie will attempt to read it as a [MonoGame colour](http://www.foszor.com/blog/xna-color-chart/), not case sensitive.