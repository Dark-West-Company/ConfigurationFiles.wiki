# dw_crafting Mod Configuration Guide
## Introduction
This is an in-house mod developed by Blane.

This guide explains how to configure crafting recipes and categories.

## Recipe Structure

Each recipe is a Lua table entry keyed by the crafted item's name. The structure includes:

- **Text**: Display name for the recipe.
- **SubText**: Short description shown in the UI.
- **Desc**: Detailed description of the recipe.
- **Items**
  - **required**: List of required ingredients. Each entry includes:
    - `label`: Display name of the ingredient.
    - `name`: The internal item name (this is the identifier of the item).
    - `count`: Quantity required.
    - `take`: If true, the item is consumed.
    - `canUseDecay`: (optional) Durability/decay value.
  - **alternating**: (optional) List of alternative ingredients.
- **Reward**: List of items granted upon crafting. Each entry includes:
  - `name`: The internal item name (this is the identifier of the item).
  - `count`: Quantity granted.
- **Skill**: Skill required to craft (e.g., "CraftingBasic").
- **CraftTime**: Time (in seconds) to craft.
- **ExpCost**: Experience cost required to unlock this recipe (the amount of experience a player must have accumulated to craft it).
- **ExpReward**: Experience granted on success.
- **Type**: Usually "item".
- **Job**: Restricts recipe to a job (0 for none or a job name/table).
- **WorkbenchType**: Restricts to a workbench type (0 for none or a table of types).
- **Category**: Recipe category (must match a category in `config.lua`).

## Adding a New Recipe

1. Open the appropriate file in `shared/` (e.g., `shared/basics.lua`).
2. Add a new entry to the `recipes` table using the template below.
3. Ensure `Category` and `WorkbenchType` match those defined in [`config.lua`](../config.lua).
4. Save the file and reload the server or resource.

## Example Recipe Template

```lua
["example_item"] = {
    Text = "Display Name",
    SubText = "Short Description",
    Desc = "Detailed description.",
    Items = {
        required = {
            { label = "Ingredient 1", name = "item1", count = 2, take = true, canUseDecay = 10 },
            -- Add more ingredients as needed
        },
        alternating = {
            -- Optional: alternative ingredients
        },
    },
    Reward = {
        { name = "example_item", count = 1 },
        -- Add more rewards if needed
    },
    Skill = "CraftingBasic",
    CraftTime = 10,
    ExpCost = 0,
    ExpReward = 2,
    Type = "item",
    Job = 0,
    WorkbenchType = 0,
    Category = "basics",
},
```

## Categories and Workbench Types

Categories and workbench types are defined in [`config.lua`](../config.lua). Each recipe's `Category` and `WorkbenchType` must match an entry in `Config.Categories` and `Config.CraftingProps`. For example:

- **Category**: "basics", "food", "brewing", "butchery", "drugs", "medical", "survival", "blacksmithing", "jewelry", "magic"
- **WorkbenchType**: 0 (no restriction), or a table like `{'forge'}`

### Creating a New Category

To add a new crafting category:

1. Open [`config.lua`](../config.lua).
2. Find the `Config.Categories` table.
3. Add a new entry with a unique `ident`, display `text`, and other properties as needed (such as `WorkbenchType`, `Job`, and `Skill`).
   - Example:
     ```lua
     {
       ident = 'alchemy',
       text = 'Alchemy',
       WorkbenchType = 0,
       Job = 0,
       Skill = "CraftingAlchemy"
     }
     ```
   In your recipe, set the `Category` field to the new `ident` value (e.g., `"alchemy"`).

   Optionally, update UI or localization files if you want to display the new category differently in the interface.

   Make sure the `ident` value is unique and matches exactly in both the category definition and your recipes.

If you want to organize recipes by category and add a new file in the `shared/` folder (for example, `shared/alchemy.lua`):

1. Create your new Lua file in the `shared/` directory and define your recipes table as shown in the examples.
2. At the end of your new file, make sure to add each recipe to `Config.Crafting`:
   ```lua
   for key, recipe in pairs(recipes) do
     Config.Crafting[key] = recipe
   end
   ```
3. Ensure your server or resource loads the new file. If your resource manifest or loader script already includes all files in `shared/`, no further action is needed.
4. There is no need to reference the new file elsewhere as long as it is loaded with the rest of the shared files.

**Tip:** Keep your file naming and category `ident` values consistent for clarity.

## Tips and Troubleshooting

- Double-check that all required fields are present.
- Ensure `Category` and `WorkbenchType` match those in `config.lua`.
- Use unique keys for each recipe.
- If a recipe does not appear in-game, check for typos or missing fields.

## Appendix: Field Reference

| Field           | Type         | Description                                                      |
|-----------------|--------------|------------------------------------------------------------------|
| Text            | string       | Display name for the recipe                                      |
| SubText         | string       | Short description for UI                                         |
| Desc            | string       | Detailed description                                             |
| Items.required  | table        | List of required ingredients                                     |
| Items.required.name | string   | The internal item name (this is the identifier of the item)      |
| Items.alternating | table      | List of alternative ingredients (optional)                       |
| Reward          | table        | List of items granted on crafting                                |
| Skill           | string       | Skill required to craft                                          |
| CraftTime       | number       | Time (seconds) to craft                                          |
| ExpCost         | number       | Experience cost required to unlock this recipe (the amount of experience a player must have accumulated to craft it) |
| ExpReward       | number       | Experience granted on success                                    |
| Type            | string       | Usually "item"                                                  |
| Job             | number/table | Restricts to a job (0 for none, or job name/table)               |
| WorkbenchType   | number/table | Restricts to a workbench type (0 for none, or table of types)    |
| Category        | string       | Recipe category (must match `config.lua`)                        |
