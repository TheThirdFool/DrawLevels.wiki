The level is the object that contains information about each level added to the scheme. 

This info contains:
* Energy
* Colour
* Width
* Branches
* Label
* Position

Branches split the level so that separate decay channels can be easily differentiated.

The level object also has a 'Label' which is automatically set to the energy + "keV".

The 'Position' value defines where that label is with respect to the level line. Its default value is "a" for above. It can be manually set to change the position using `L.Position = "b"`. The positional arguments are described here:

|L.Position | Label Placement |
| ----------- | ----------- |
| `"a"` | Above the level (default) |
| `"l"` | In line with the level |
| `"b"` | Below the level |
