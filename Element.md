# Overview
The Element class is the default controller for every element within GuiCookie. If a controller is not specified for an element, this class will be used.

This class is quite large, so this page is still a work in progress.

# Properties
## StyleState, Style, CurrentStyleVariant

## InitialisationState

## Template, Attributes

## Name, HasName

## Tag, HasTag

## Root

## Bounds

## Parent

## BlocksMouse

## Enabled, Visible, EnabledAndVisible

## ChildCount, HasChildren

# Signals
## OnChildAdded\<Element\>

## OnChildRemoved\<Element\>

## OnEnabled

## OnDisabled

# Initialisation Functions
## OnCreated()
This is called immediately after the element was created and [Component.OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Component#oncreated) has been called for each component.

Child elements will not exist at this point, although all attributes will be available and all components will at the very least exist.

## OnFullSetup()
This is called after OnCreated(), meaning that the children of the element will at least exist and will have called OnCreated(). This is mostly useful for getting access to child elements, although none of them would have called OnFullSetup() yet, so may not have fully set up.

## OnPostFullSetup()
This is called immediately after OnFullSetup(), meaning that every child of the element should be more or less set up. This is useful if a child's child is needed.

# Event Functions
## OnPositionChanged()

## OnSizeChanged()

## OnStyleChanged()

## OnDestroyed()

# Child Functions
## ContainsChild(Element)
Returns true if the element contains the given element; otherwise false.

## GetChild\<T\>()
Returns the first child element that is of the given type T, or null if no such child exists.

## GetInterfacedChild\<T\>()
Returns the first child element that implements the given type T, or null if no such child exists or the given type is not an interface.

## TryGetInterfacedChild\<T\>(out T)
Finds the first child element that implements the given type T and sets the out parameter to it. Returns true if the element was found; otherwise false.

## GetChildByName(string, bool)
Finds and returns the child element with the given name. If the given boolean value is true, then each child element will be recursively searched for an element with the given name. If no child exists with the given name, null is returned.

If the given name is null or empty, an ArgumentException will be thrown.

This function searches recursively breadth-first.

## GetChildByName\<T\>(string, bool)
Calls the [GetChildByName](https://github.com/LiruJ/GuiCookie/wiki/Element#getchildbynamestring-bool) function, but casts the result to the given type T before returning.

## GetInterfacedChildByName\<T\>(string, bool)
Calls the [GetChildByName](https://github.com/LiruJ/GuiCookie/wiki/Element#getchildbynamestring-bool) function and casts the result to the given T. Returns null if no child was found, or the given T was not an interface.

## TryGetInterfacedChildByName\<T\>(string, out T, bool)
Finds the first child element with the given name that implements the given type T and sets the out parameter to it. Returns true if the element was found; otherwise false.

## GetChildByIndex(int)
Finds and returns the child at the given index. This will throw an IndexOutOfRangeException if the index is out of range.

## GetChildByIndex\<T\>(int)
Calls the [GetChildByIndex(int)](https://github.com/LiruJ/GuiCookie/wiki/Element#getchildbyindexint) function and returns the result cast to the given type T.

## AddChild(Element)
Adds the given element as a child, returning true if the addition was a success; otherwise false.

Note that for performance reasons, there are no checks to ensure validity of the element hierarchy as a whole. This means that it is possible to add an element as a child of one of its grandchildren. Care should be taken to ensure this does not happen.

## RemoveChild(Element)
Removes the given element from a child, returning true if the removal was a success; otherwise false.

# Collection Functions
## Destroy()

## GetEnumerator()

# Component Functions
## GetComponent\<T\>()

## TryGetComponent\<T\>(out T)

## GetInterfacedComponent\<T\>()

## TryGetInterfacedComponent\<T\>(out T)

## UpdateComponents(GameTime)

# Update Functions
## Update(GameTime)

## LateUpdate(GameTime)

# Draw Functions
## Draw(IGuiCamera)
