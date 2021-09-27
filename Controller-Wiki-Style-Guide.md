# Purpose
The purpose of a controller wiki page is to describe how someone would use the class, as well as show and explain the properties, signals, attributes, children, and components used by the controller.

# Layout
The layout of a controller wiki page is as follows, in this order:
* Overview
* Components
* XML Attributes
* Element Properties
* Properties
* Signals
* Functions

All of which should use h1. If any of these sections are not needed, then they can be removed, ensuring the overall order stays the same.

Each section should explain its topic as such:
## Overview

This should explain what the controller is and what it is used for. A reader should be able to understand the purpose of the controller purely by reading the overview, and should not need to delve deeper into the page to gain that knowledge.

The overview section should not describe anything in detail.

## Components
This section should list the components used by controller. Each component listed should also state which initialisation function is used to obtain the component, if the component is optional, and the access of the component (protected, private, etc.). A reader should be able to read this section to determine how the controller will behave with a certain set of components, or if adding a specific component to an element will affect the controller.

The access modifier and initialisation function should be directly under the header of the component in that order, in _italics_, and linking to any used functions. The header itself should link to the page of the component, like so:

### [MouseHandler](https://github.com/LiruJ/GuiCookie/wiki/MouseHandler)
_protected, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_

Note that if a component is a property, it should still be listed in this section but not listed in the properties section.

## XML Attributes
This section should list every value that is read from the element's attributes, with the function from which the attribute is retrieved being directly under the header, like as shown in the [Components section of this guide](https://github.com/LiruJ/GuiCookie/wiki/Controller-Wiki-Style-Guide#components). The type of the attribute should then come before the function, linking to the relevant page if it is a GuiCookie type.

As well as this, a code example of the xml should be given with an example value, like so:
### ExampleAttribute
_string, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ExampleElement ExampleAttribute="ExampleValue"/>
```

Like attributes may be grouped together if they are used in roughly the same way, an example of this can be seen in the [minimum and maximum values for SliderBars](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar#minimumvalue-maximumvalue).

Note that many XML attributes are also public properties of the same class. The XML attributes section covers only how to write these values in the XML and what values are valid, whereas the properties section explains how to use these values in code.