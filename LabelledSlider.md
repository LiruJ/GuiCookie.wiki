# Overview
A LabelledSlider controller manages a text label that displays the current value of a slider.

# Element Properties
## Slider
_[SliderBar](https://github.com/LiruJ/GuiCookie/wiki/SliderBar), [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "Slider"_

The SliderBar itself.

## Label
_ITextable, [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "Label"_

The label used to display the value.

# Properties
## Prefix
_string_

The string appended to the start of the label text.

## Suffix
_string_

The string appended to the end of the label text.

## IsPercentage
_bool_

If this is true, the slider value is treated as a scalar, where 0 is shown as 0% and 1 is shown as 100%. The `%` character is automatically added before the suffix.