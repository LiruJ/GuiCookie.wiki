# Overview
A ProgressBar handles updating the visuals of a [SliceFrame](https://github.com/LiruJ/GuiCookie/wiki/SliceFrame) to visually represent progress based on its properties.

# Properties
## MaximumValue, MinimumValue
_float, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the respective value. Note that if the given MinimumValue is greater than the existing MaximumValue, or vice versa, no change will be made. If both values need to be set at the same time, use the [SetMinimumAndMaximum(float, float)](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar#setminimumandmaximumfloat-float) function instead.

## Value
_float, [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup)_

Gets or sets the main value of the progress bar, clamping it between the minimum and maximum values.

## NormalisedValue
_float_

Gets or sets the value from 0 to 1 of the progress bar's value, where 0 is the minimum value and 1 is the maximum.

## DecimalDigits
_int, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the number of decimal places the value is rounded to.

## Direction
_Direction, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the direction of the progress bar.

## FillColour, FillTint
_Color?, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the respective colour of the fill. This overrides the SliceFrame named "Fill" of the element's base style variant, creating it if it does not exist.

## FillPadding
_[Sides](https://github.com/LiruJ/GuiCookie/wiki/Sides), [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the padding for the fill.

## DrawFillBehind
_bool, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Gets or sets the value that determines the draw order of the frame and fill.

# Functions
## SetMinimumAndMaximum(float, float)
_public, void_

Sets both the minimum and maximum values to the given values at the same time, clamping the main value in the process. If the given minimum value is greater than the given maximum value, no changes are made.