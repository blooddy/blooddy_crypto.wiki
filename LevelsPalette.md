This class provides a [palette](http://en.wikipedia.org/wiki/List_of_palettes#RGB_arrangements) that can be used in [[PNG8Encoder]].

Name | Value
:--- | :---
Package	| `by.blooddy.crypto.image.palette`
Name | `class LevelsPalette`
Implements | [[IPalette]]

Constructor
-----------
Name | Description
:--- | :---
`LevelsPalette(rLevel:uint=8, gLevel:uint=8, bLevel:uint=4, transparent:Boolean=false)` | Creates a `LevelsPalette` object.

Properties
----------
Name | Description
:--- | :---
`transparent:Boolean` | Defines whether the palette supports per-pixel transparency.

Methods
--------------
Name | Description
:--- | :---
`getList():Vector.<uint>` | Returns the list of the colors used in the palette.
`getIndexByColor(color:uint):uint` | Returns the index of the color inside the palette. It is possible that the same index will be returned for different color values.