# Overview
An element may have multiple components to determine its behaviour. Components ensure that the design of elements is as modular as possible, and that behaviours can be reused across many elements.

# Functions
## OnCreated()
Called after the component has been added to an element. 

The element itself will not be done setting up, and its children are therefore very likely to be null, although other components will exist and can be safely saved.

## OnSetup()
Called after the component's element has been fully set up.

The element's children will all exist when this function is called and can be safely saved.

## OnPostSetup()
Called after OnSetup().

This can be used to access components after they have set themselves up.

## Update(GameTime)
Called every update cycle, even if the element is disabled.

## Draw(IGuiCamera)
Called once per frame, as long as the element is visible.

# List of Default Components
* [Frame](https://github.com/LiruJ/GuiCookie/wiki/Frame)
* TextBlock
* ImageBlock
* [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler)
* AspectRatioFitter
* GridLayout
* DirectionalLayout
* Draggable
* DropTarget
* [TitledPanel](https://github.com/LiruJ/GuiCookie/wiki/TitledPanel)