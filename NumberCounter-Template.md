# Overview
A NumberCounter can be used to offer a number that can be incremented and decremented with built-in buttons.

## Definition
```xml
<NumberCounter Controller="NumberCounter" Components="DirectionalLayout">
    <TextButton Size="100%, 33%" Text="+" Name="IncrementButton"/>
    <TextBox Size="100%, 33%" Name="Label"/>
    <TextButton Size="100%, 33%" Text="-" Name="DecrementButton"/>
</NumberCounter>
```

The NumberCounter template defines an increment and decrement button with a label in the middle, laid out vertically with the increment button on top and decrement button on the bottom.

Its controller is [NumberCounter](https://github.com/LiruJ/GuiCookie/wiki/NumberCounter) and it defines the [DirectionalLayout](https://github.com/LiruJ/GuiCookie/wiki/DirectionalLayout) component.

## Usage
```xml
<NumberCounter Size="32"/>
```
Simply adding the NumberCounter to a layout is enough for a basic counter.

# Children
A NumberCounter has three child elements that it looks for within OnFullSetup(), in order of definition within the template and using the names:

## IncrementButton
This is a [TextButton](https://github.com/LiruJ/GuiCookie/wiki/TextButton-Template) with the text "+", positioned at the very top and used to increment the value.

## Label
This is the [TextBox](https://github.com/LiruJ/GuiCookie/wiki/TextBox-Template) used to display the current value, positioned in the middle.

## DecrementButton
This is a [TextButton](https://github.com/LiruJ/GuiCookie/wiki/TextButton-Template) with the text "-", positioned at the very bottom and used to decrement the value.