# Overview
A button is an element that handles player clicks. The base Button template acts as a clickable [Pane](https://github.com/LiruJ/GuiCookie/wiki/Pane) with no text or image.

## Definition
```xml
<Button Components="Frame, MouseHandler" Controller="Button"/>

<TextButton Components="Frame, TextBlock, MouseHandler" Controller="TextButton"/>

<ImageButton Components="Frame, ImageBlock, MouseHandler" Controller="ImageButton"/>
```
A Button template defines a [Frame](https://github.com/LiruJ/GuiCookie/wiki/Frame) and [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component, with its controller being [Button](https://github.com/LiruJ/GuiCookie/wiki/Button)

The TextButton template also defines a [TextBlock](https://github.com/LiruJ/GuiCookie/wiki/TextBlock) component and uses [TextButton](https://github.com/LiruJ/GuiCookie/wiki/TextButton) as its controller.

The ImageButton template defines an [ImageBlock](https://github.com/LiruJ/GuiCookie/wiki/ImageBlock) instead of the TextBlock, and uses [ImageButton](https://github.com/LiruJ/GuiCookie/wiki/ImageButton) as its controller.

## Usage
### Button
```xml
<Button Size="128, 32"/>
```
Simply adding a button is all that is needed. It will appear as a frame that can be clicked.

### TextButton
```xml
<TextButton Size="128, 32" Text="This is a button"/>
```
Adding the text button is enough for a normal button, the text attribute sets the starting text of the button.

### ImageButton
```xml
<ImageButton Size="128, 32" Image="ButtonIcon"/>
```
Adding the image button is enough for a normal button, the image attribute sets the image to the image with the given name, defined in the [images resource node](https://github.com/LiruJ/GuiCookie/wiki/Resources#images) of the style sheet.