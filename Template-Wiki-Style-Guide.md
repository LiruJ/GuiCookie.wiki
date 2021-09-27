# Purpose
The purpose of a template wiki page is to describe how someone would use a template within a layout sheet of a UI, as well as explain the attributes and children of the template.

# Layout
The layout of a template wiki page is as follows, in this order:
* Overview
    * Definition
    * Usage
* Attributes

# Overview

## Definition

## Usage

# Attributes
This section should list every value that is read from the element's attributes, with the type of the attribute being immediately under each header in _italics_, linking to the relevant page if it is a GuiCookie type.

As well as this, a code example of the xml should be given with an example value, like so:
### ExampleAttribute
_string, [OnCreated()](https://github.com/LiruJ/GuiCookie/wiki/Element#oncreated)_
```xml
<ExampleElement ExampleAttribute="ExampleValue"/>
```

Like attributes may be grouped together if they are used in roughly the same way, an example of this can be seen in the [minimum and maximum values for SliderBars](https://github.com/LiruJ/GuiCookie/wiki/ProgressBar#minimumvalue-maximumvalue).