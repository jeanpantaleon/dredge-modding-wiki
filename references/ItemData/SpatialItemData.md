# Spatial item data
*extends [ItemData](../Item.md)*

Subclasses :
- [DurableItemData](./DurableItemData.md)
- [EngineItemData](./EngineItemData.md)
- [GadgetItemData](./GadgetItemData.md)
- [HarvestableItemData](./HarvestableItemData.md)
- [HarvesterItemData](./HarvesterItemData.md)
- [LightItemData](./LightItemData.md)

## Properties

*Items that can be in an inventory*

`canBeSoldByPlayer : bool`

---
`canBeSoldInBulkAction : bool`

---
`value : int`

Represents the money value of the item

---
`hasSellOverride : bool`

--- 
`sellOverrideValue: decimal`

---
`sprite : string` 

Represents the id of the texture of the item (see [Textures](references/Textures.md))

---
`platformSpecificSpriteOverrides : Dictionary<Platform, Sprite>`

---
`itemColor : Color`

Represents the background color of the item displayed in the inventory. 

--- 
`hasSpecialDiscardAction : bool`

Represents the enablement of a special discard action.

---
`discardPromptOverride : string`: 

Represents the localization key for the item's discard action text.

---
`canBeDiscardedByPlayer : bool`

--- 
`showAlertOnDiscardHold : bool`

--- 
`discardHoldTimeOverride : bool`

--- 
`discardHoldTimeSec : float`

---
`canBeDiscardedDuringQuestPickup : bool`

--- 
`damageMode : string`

Represents the state caused by a slot being damaged in the boat.

---
`moveMode : MoveMode`

---
`ignoreDamageWhenPlacing : bool`

--- 
`isUnderlayItem : bool`

--- 
`forbidStorageTray : bool`

--- 
`dimensions : Vector2Int[]`

An array of strings representing the dimensions of the item in inventories. Number of elements in the array represent the height of the item, and the max length of each of the elements represent the width of the item.

---
`squishFactor : float`

---
`itemOwnPrerequisites : OwnedItemResearchablePrerequisite[]`

---
`researchPrerequisites : ResearchedItemResearchablePrerequisite[]`

---
`researchPointsRequired : int`

---
`buyableWithoutResearch : bool`

--- 
`researchIsForRecipe : bool`

--- 
`useIntenseAberratedUIShader : bool`

---