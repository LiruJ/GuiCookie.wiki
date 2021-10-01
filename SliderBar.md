# Overview
A SliderBar extends [ProgressBar](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) and allows changing of the value using a [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler).

# Components
## [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler)
_private, [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup)_

This is used to handle the player clicking on the SliderBar so that it may update its value. An exception is thrown if this component is not found.

If the SliderBar has a handle element and the handle element's [StyleState](https://github.com/LiruJ/GuiCookie/wiki/Element#stylestate-style-currentstylevariant) does not have a MouseHandler, it will be set to the SliderBar's MouseHandler. This allows the handle's style to react to the player interacting with the SliderBar.

# Element Properties
## Handle
_[Element](https://github.com/LiruJ/GuiCookie/wiki/Element), [OnFullSetup()](https://github.com/LiruJ/GuiCookie/wiki/Element#onfullsetup), "Handle"_

This is the element treated as the visual handle of the SliderBar, it is repositioned when the value is changed and its size is used to determine the usable area of the SliderBar. 

For example; if the handle is 50% of the width of a horizontal SliderBar, then 25% of the left and 25% of the right of the SliderBar are considered unusable, as the handle cannot move outside of the bar. Therefore; 25% from the left is treated as the minimum value, and 25% from the right is treated as the maximum value, any clicks within these areas are clamped. If there is no handle, then the entire SliderBar's area is used.

Note that the position of the handle is calculated from the value, every time the value is changed. The value is not calculated from the handle's position at any point.

# Properties
See [ProgressBar](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) to see all inherited properties.
## ValueNoSignal
_float_

Gets or sets the value. If the value is set through this property, the [OnValueChanged](https://github.com/LiruJ/GuiCookie/wiki/SliderBar#OnValueChanged) signal will not be invoked, but the handle's position will still be recalculated.

## UsableSize
_float_

Gets the total usable space along the slider's axis that is taken into account when the SliderBar is clicked. This is the width or height of the SliderBar, minus the width or height of the handle if there is one.

# Signals
## OnValueChanged
This is invoked whenever the value is changed, unless the value is being set through [ValueNoSignal](https://github.com/LiruJ/GuiCookie/wiki/SliderBar#ValueNoSignal).

## LeftClicked
Invoked whenever the bar is left clicked, forwarded from [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler).

## RightClicked
Invoked whenever the bar is right clicked, forwarded from [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler).

# Functions
## ConnectValueChanged(Action)
_public, void_

Connects the given action to the [OnValueChanged](https://github.com/LiruJ/GuiCookie/wiki/SliderBar#OnValueChanged) signal.

## CalculateHandlePosition()
_public, void_

Recalculates the position of the handle so that it reflects the current value of the SliderBar. This is performed automatically whenever the value is changed.

## ResizeHandleRange(float)
_public, void_

Resizes the handle so that it covers the range argument. For example; if the slider's minimum value is 0 and the maximum value is 2, and the given argument is 1, the handle will fill 50% of the slider bar.

## onValueRecalculated(float)
_public, override, void_

Called by the underlying [ProgressBar](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) class whenever the value is changed, and is used to call [CalculateHandlePosition()](https://github.com/LiruJ/GuiCookie/wiki/SliderBar#CalculateHandlePosition).

## drawFill(IGuiCamera)
_protected, override, void_

Called by the underlying [ProgressBar](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar) class whenever the fill should be drawn. If there is no handle, then the base function is called, otherwise the fill is drawn up to the centre of the handle.