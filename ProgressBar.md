# Overview
A ProgressBar handles updating the visuals of a [SliceFrame](https://github.com/LiruJ/GuiCookie/wiki/SliceFrame) to visually represent progress based on its properties.

# XML Attributes
## MinimumValue, MaximumValue
_float, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar MinimumValue="-5.75" MaximumValue="6.25"/>
```
Sets the minimum and maximum values of the progress bar. The minimum cannot be higher than the maximum, and they default to 0 and 1 respectively.

## Value
_float, [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup)_
```xml
<ProgressBar Value="2.5"/>
```
Sets the starting value of the progress bar to the given float value. This value is clamped between the minimum and maximum values and defaults to 0.

## DecimalDigits
_int, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar DecimalDigits="0"/>
```
Sets the number of decimal digits that the value is rounded to. This is an integer value that defaults to 10, setting it to 0 rounds the value to the nearest whole number.

## Direction
_Direction, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar Direction="Horizontal"/>
```
Sets the direction of the progress bar between these two values:
* Horizontal
* Vertical

Defaulting to horizontal.

## FillColour, FillTint
_Color?, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar FillColour="Green" FillTint="#CCC"/>
```
Sets the [colour](https://github.com/LiruJ/GuiCookie/wiki/Colour) and tint of the progress bar's fill. This overrides the SliceFrame named "Fill" of the element's base style variant, creating it if it does not exist.

## FillPadding
_[Sides](https://github.com/LiruJ/GuiCookie/wiki/Sides), [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar FillPadding="3, 5"/>
```
Sets the [padding](https://github.com/LiruJ/GuiCookie/wiki/Sides) applied to the fill. This allows the fill to be properly resized within the element without affecting the main padding of the element.

## DrawBehind
_bool, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ProgressBar DrawBehind="true"/>
```
Sets the boolean that determines the draw order of the frame and the fill. If this is true, the fill is drawn first, then the frame is drawn over it. Otherwise; the fill is drawn over the frame. This allows a frame with transparency to act as a border around the fill, although the value defaults to false.

# Properties
## MaximumValue, MinimumValue
Gets or sets the respective value. Note that if the given MinimumValue is greater than the existing MaximumValue, or vice versa, no change will be made. If both values need to be set at the same time, use the [SetMinimumAndMaximum(float, float)](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar#setminimumandmaximumfloat-float) function instead.

## Value
Gets or sets the main value of the progress bar, clamping it between the minimum and maximum values.

## NormalisedValue
Gets or sets the value from 0 to 1 of the progress bar's value, where 0 is the minimum value and 1 is the maximum.

## DecimalDigits
Gets or sets the number of decimal places the value is rounded to.

## Direction
Gets or sets the direction of the progress bar.

## FillColour, FillTint
Gets or sets the respective colour of the fill. This overrides the SliceFrame named "Fill" of the element's base style variant, creating it if it does not exist.

## FillPadding
Gets or sets the padding for the fill.

## DrawFillBehind
Gets or sets the value that determines the draw order of the frame and fill.

# Functions
## SetMinimumAndMaximum(float, float)
Sets both the minimum and maximum values to the given values at the same time, clamping the main value in the process. If the given minimum value is greater than the given maximum value, no changes are made.