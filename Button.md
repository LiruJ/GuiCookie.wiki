# Overview
The Button controller is the base class for elements that should act as a button.

# Components
## [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler)
_protected, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

This is used to handle mouse functionality with the button, and will throw an exception if not found.

# Signals
## LeftClicked
A Signal that is invoked when the button is left clicked, forwarded from the button's [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component.

## RightClicked
A Signal that is invoked when the button is right clicked, forwarded from the button's [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component.

# Functions
## ConnectLeftClick(Action)
_public, void_

Connects the given action to the [LeftClicked](https://github.com/LiruJ/GuiCookie/wiki/Button#leftclicked) signal.

## ConnectRightClick(Action)
_public, void_

Connects the given action to the [RightClicked](https://github.com/LiruJ/GuiCookie/wiki/Button#rightclicked) signal.