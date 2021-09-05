# Overview
```xml
<NumberCounter/>
```
The NumberCounter template defines an increment and decrement button with a label in the middle, laid out vertically with the increment button on top and decrement button on the bottom.

Its controller is [NumberCounter](https://github.com/LiruJ/GuiCookie/wiki/NumberCounter) and it defines the [DirectionalLayout](https://github.com/LiruJ/GuiCookie/wiki/DirectionalLayout) component.

# Children
A NumberCounter has three child elements that it looks for within OnFullSetup(), in order of definition within the template and using the names:

## IncrementButton
This is a [TextButton](https://github.com/LiruJ/GuiCookie/wiki/TextButton-Template) with the text "+", positioned at the very top and used to increment the value.

## Label
This is the [TextBox](https://github.com/LiruJ/GuiCookie/wiki/TextBox-Template) used to display the current value, positioned in the middle.

## DecrementButton
This is a [TextButton](https://github.com/LiruJ/GuiCookie/wiki/TextButton-Template) with the text "-", positioned at the very bottom and used to decrement the value.