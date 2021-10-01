# Overview
A Square is simply a frame that keeps its height the same as its width, used for things like icons and square buttons.

## Definition
```xml
<Square Components="Frame, AspectRatioFitter" Ratio="1" RatioMode="WidthControlsHeight"/>
```
A Square template defines a [Frame](https://github.com/LiruJ/GuiCookie/wiki/Frame) and an [AspectRatioFitter](https://github.com/LiruJ/GuiCookie/wiki/AspectRatioFitter) component. It defaults to the height being matched to the width with a ratio of 1.

## Usage
```xml
<Square Size="128, 0"\>
```
Simply adding a square is all that is needed. The height will automatically set itself to 128 based on the width.