# Overview
The NumberCounter controller binds together two buttons, a label, and stores an integer value. The buttons are used to increment and decrement the integer value, and the label is used to display the current value of the integer.

# Element Properties
In order of retrieval:

## Label
This is an ITextable used to display the current value.

This is found as an immediate child of the NumberCounter's element with the name "Label" in the OnFullSetup function.

## IncrementButton
This is a [Button](https://github.com/LiruJ/GuiCookie/wiki/Button) used to increment the value.

This is found as an immediate child of the NumberCounter's element with the name "IncrementButton" in the OnFullSetup function.

## DecrementButton
This is a [Button](https://github.com/LiruJ/GuiCookie/wiki/Button) used to decrement the value.

This is found as an immediate child of the NumberCounter's element with the name "DecrementButton" in the OnFullSetup function.

# Properties
## Value
Gets or sets the value of the counter, automatically updating the label.

# Signals
## OnValueChanged
Is fired when the value is changed. Note that the value has to actually change for this signal to fire