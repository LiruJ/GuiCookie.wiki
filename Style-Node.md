## Overview
A style node exists within the Style Sheet and holds a collection of Style Attributes and Style Variants.

Any node added to the style node which has no children is loaded as a Style Attribute, whereas any child nodes with children are loaded as Style Variants. Style Variant nodes then have Style Attribute nodes as children to define the style of the variant.

## Variants
By default, there are 4 variants:
* Default. This is the default variant of the style, using the attributes loaded from child nodes with no children.
* Hovered. This is the variant used when the element has a Mouse Handler component and the user hovers over the element.
* Clicked. This is the variant used when the element has a Mouse Handler component and the user clicks the element.
* Disabled. This is the variant used when the element's Enabled property is false.

## Attributes
See [List of Style Attributes](https://github.com/LiruJ/GuiCookie/wiki/Style-Attribute#list-of-default-style-attributes).