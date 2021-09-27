# Overview
A ProgressBar can be used in many ways. It can, as its name implies, be used to display the progress of an operation, but it can also be used for more game-specific requirements like health bars.

An optional [SliceFrame](https://github.com/LiruJ/GuiCookie/wiki/SliceFrame) is used to define the graphic used to display the current progress of the bar. The graphic can also be set to a colour without needing to define a whole SliceFrame, see the [ProgressBar controller](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) page for more information on this behaviour.

## Definition
```xml
<ProgressBar Components="Frame" Controller="ProgressBar"/>
```
The ProgressBar template simply defines the [Frame](https://github.com/LiruJ/GuiCookie/wiki/Frame) component and [ProgressBar](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) controller with no children.

## Usage
```xml
<ProgressBar Size="128, 16"/>
```
Simply adding a ProgressBar to a layout will add a progress bar with a value of 0, and a minimum and maximum of 0 and 1 respectively.

See the [ProgressBar controller](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) page to see all accepted attributes.