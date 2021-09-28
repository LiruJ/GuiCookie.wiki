# Overview
The NumberCounter controller binds together two buttons, a label, and stores an integer value. The buttons are used to increment and decrement the integer value, and the label is used to display the current value of the integer.

# Element Properties
In order of retrieval:

## Label
_ITextable, [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "Label"_

This is used to display the current value.

## IncrementButton
_[Button](https://github.com/LiruJ/GuiCookie/wiki/Button), [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "IncrementButton"_

This is used to increment the value.

## DecrementButton
_[Button](https://github.com/LiruJ/GuiCookie/wiki/Button), [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "DecrementButton"_

This is used to decrement the value.

# Properties
## Value
_int_

Gets or sets the value of the counter, automatically updating the label.

# Signals
## OnValueChanged
Is fired when the value is changed. Note that the value has to actually change for this signal to fire.