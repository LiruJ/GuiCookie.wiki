# Overview
The Button controller is the base class for elements that should act as a button.

# Components
The Button controller looks for a [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component within the element, throwing an exception if one is not found. This is a protected field which is set in OnCreated, meaning that any controllers that extend Button should bear this in mind.

# Signals
## LeftClicked
A Signal that is invoked when the button is left clicked, forwarded from the button's [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component.
## RightClicked
A Signal that is invoked when the button is right clicked, forwarded from the button's [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler) component.

# Functions
## ConnectLeftClick(Action)
Connects the given action to the LeftClicked signal.

## ConnectRightClick(Action)
Connects the given action to the RightClicked signal.