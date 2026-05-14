*This page is part of the reference block of this wiki.*

JSON fields explaination :

- `itemNameKey`: A string representing the localization key for the item's name (see [Localization](references/Localization.md))
- `itemDescriptionKey`: A string representing the localization key for the item's description
- `itemType`: A string representing the main type of the item (see [Item Types](references/Item-Types.md))
- `itemSubtype`: A string representing the sub-type of the item (see [Item Types](references/Item-Types.md))
- `sprite`: A string representing the id of the texture of the item (see [Textures](references/Textures.md))
- `itemColor`: A JSON object representing the background color of the item displayed in the inventory. It should contain 4 integer fields :
    - `r` for the red component, 
    - `g` for the green component, 
    - `b` for the blue component
    - `a` for the alpha component (transparency)
- `value`: An integer representing the money value of the item
- `dimensions`: An array of strings representing the dimensions of the item in inventories. Number of elements in the array represent the height of the item, and the max length of each of the elements represent the width of the item.
- `damageMode`: A string representing the state caused by a slot being damaged in the boat. It can be
- `hasSpecialDiscardAction`: A boolean representing the enablement of a special discard action.
- `discardPromptOverride`: A string representing the localization key for the item's discard action text.