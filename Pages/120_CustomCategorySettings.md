# Custom Category Settings ("ItemType": 120)
---

## Customizable component categories (`CustomCategorySettings.json`)

### 1.1 JSON Structure
```json
{
  "ItemType": 120,
  "Categories": [
    {
      "Id": 7,
      "Name": "$Category_1",
      "Icon": "icon_star",
      "ParentId": 0,
      "AlwaysShow": true,
      "Priority": 2
    },
    {
      "Id": 9,
      "Name": "Category_2",
      "Icon": "icon_battery",
      "ParentId": 7,
      "AlwaysShow": false
    }
  ]
}
```
### Parameter Descriptions
- **Id** `(integer, from 7 to 999)`: Unique system identifier for the folder. Values ​​0-6 are reserved by the game's core code (you can only override their name and icon).
- **Name** `(string)`: Tab name. This can be plain text (e.g., "Heavy Lasers") or a localization key starting with a dollar sign (e.g., "$Category_SecretTech") if you're using translation files.
- **Icon** `(string)`: Sprite name for the menu icon.
- **ParentId** `(integer, from 0 to 999)`: ID of the parent folder, defining the hierarchy (subfolders).
  - Set to 0 to display the folder in the main root menu.
  - Set to the ID of another custom folder (e.g., 7) to make the current folder a subcategory.
  - Values ​​1-6 designate it as a subcategory of the base folder.

- **AlwaysShow** `(boolean, default: false)`: Modifier that prevents the folder from being automatically deleted by the engine.
  - `true`: The folder will always be shown, even if it is empty. This bypasses the standard "minimum number of elements" rule.
  - `false`: Enables standard UI optimizations. If a folder (and its subfolders) contains fewer than 3 elements, the folder is deleted and its contents are moved up one level.
- **Priority** `(integer, default: -1)`: Determines the category order. 0 — the folder will be placed at the very top (above Weapons). 1 — it will be placed between Weapons (which has a system priority of 1) and Armor (which has a system priority of 2), etc.

