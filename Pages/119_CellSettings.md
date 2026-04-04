# Custom Cells ("ItemType": 119)
---
## Custom Cell Visualization Settings (`CellSettings.json`)
This file controls how certain symbols (cells) are used. These are visual settings for slots, which are specified in the `Layout` parameters for ships and the `CellType` parameters for modules.
### 1.1 JSON Structure
The configuration file must be an array of `Cells` objects, where each object corresponds to the `CellData` schema.
```json
{
  "ItemType": 119,
  "Cells": [
    {
      "Symbol": "1",
      "Color": "#FF5733FF",
      "Image": "cell1",
	  "EnableCustomShapeHighlight": true,
	  "MergeCells": true,
	  "AllowedCustomCells": "AB"
    },
    {
      "Symbol": "A",
      "Color": "#FF5733FF",
	  "Color2": "#00FF00",
      "Image": "cell1",
	  "EnableCustomShapeHighlight": true,
	  "MergeCells": true,
	  "AllowedCustomCells": "12345",
	  "ShowInShipyard": false,	  
	  "ShipyardPlacementRule": "45BC"	  
    },
    {
      "Symbol": "B",
      "Color": "#FF5733FF",
	  "Color2": "#00FF00",
	  "EnableCustomShapeHighlight": true,
	  "MergeCells": true,
	  "AllowedCustomCells": "12345"
    },
  ]
}
```
### Parameter Descriptions
- **Symbol** `(string)`: A unique cell symbol used when drawing the hull layout (Layout) and linked to the weapons/modules (CellType).
- **Color** `(color)`: The color of the cell in the constructor. Specified in HEX format (e.g., #RRGGBBAA, where AA represents alpha/transparency).
- **Color2, Color3, Color4**: Additional colors for complex cell.
- **Image** `(string)`: The name of the sprite/texture to be overlaid on top of the cell.
- **EnableCustomShapeHighlight** `(bool, default: false)`: If set to true, the game will use a complex highlight shape when hovering the cursor over the slot.
- **MergeCells** `(bool, default: false)`: If set to true, adjacent cells (n*n) with the same Symbol will visually merge into one large slot.
- **AllowedCustomCells** `(string, default: "")`: Determines which components with other custom cell symbols are allowed to be placed on top of this ship cell besides itself. For example, if this cell is "X" and the parameter is set to "YZ", modules containing "Y" or "Z" cells can be successfully installed in this slot.
- **ShowInShipyard** `(boolean, default: true)`: Determines whether to generate a button in the list of selectable cells for this custom cell type in the shipyard UI (upgrade panel). Set to false if this cell should only exist on prefabricated ships and cannot be manually added by the player.
- **ShipyardPlacementRule** `(string, default: "")`: Determines the rules for expanding (adding cells) in the shipyard. It specifies which existing cell symbols can be attached (placed adjacent) to a new cell.

****For characters 0-5, the following do not work: ShowInShipyard and ShipyardPlacementRule. The other settings work.***

