Welcome to the UncraftEverything wiki!

This is a simple wiki to show how configs in this mod works.

But, most important is the recipe for `Uncrafting Table`

## Crafting Recipe for `Uncrafting Table`
**C: Crafting Table**

| C | C |
| - | - |
| **C** | **C** |

## Config (uncrafteverything-common.toml)
Config support hot reload (Which mean you can edit and save while you are in game, it will be updated automatically)

### Restrictions
There are 2 type of restrictions, WHITELIST and BLACKLIST.

By default, the `restrictionType` field is set to `BLACKLIST`

#### BLACKLIST
In BLACKLIST mode, everything inside `restrictions` will no longer able to uncraft.

#### WHITELIST
In WHITELIST mode, only items inside `restrictions` can be uncrafted.

#### `restrictions` field
The `restrictions` field is an array/list field. You can separate item/tag by comma.
```toml
# Press F3 + h in game and hover item to check their modid:name
restrictions = [
  "minecraft:crafting_table", # This will directly select Crafting Table
  "minecraft:*", # This will select everything under `minecraft` namespace (It can be replaced with any modid)
  "*", # Everything will be selected regardless of namespace/modid and item name
  "minecraft:*_glass", # This will select every item that end with `_glass` under `minecraft` namespace
  "minecraft:black_*", # This will select everything that start with `black_` under `minecraft` namespace
  "minecraft:green_*_glass", # This will select everything that start with `green_` and end with `_glass` under `minecraft` namespace
  "#minecraft:planks" # This is an item tag instead of item name, it will select all items under the tag
]
# Ofcourse, `_` is not strictly required before or after `*`, any combination of `modid:item_name` can be accepted as long as `:` separator is there 
```

### AllowEnchantedItems
This config is just a simple [true/false] field to set whether enchanted item can be uncrafted.

Default is set to `false`

```toml
# Set to `true` to allow enchanted item being uncrafted (exp/enchantment will not be given)
allowEnchantedItems = true
```

### Experience
The experience section is to config how many experience is needed for uncrafting.

There will be another config file for more detailed experience cost configuration. (It will be at below `Experience` section)

#### ExperienceType
There is 2 types of experience we can choose to deduct from player when uncrafting, which is `POINT` and `LEVEL`.

By default, it is set to `POINT`
```toml
#Allowed Values: LEVEL, POINT
experienceType = "POINT"
```

#### Experiences
This is to set the amount of experience point/level that is needed when uncrafting.
```toml
# Set to 0 if you want to disable experience from being used
experiences = 1
```

## Config (uncrafteverything-exp.json)
Config support hot reload (Which mean you can edit and save while you are in game, it will be updated automatically)

This is a special config file to set a specific experience point/level needed for certain items.

It support the same format as `restrictions` to select item.
To set experience for each selected items:
```json5
{
  "modid:item_name": 5 //The value inside "" is the item to be selected, and the number is the experience point/level to be deducted on uncrafting
}
```
Detailed Explaination for selecting item:
```json5
{
  "minecraft:crafting_table": 2, //This will directly select Crafting Table
  "minecraft:*": 3, //This will select everything under `minecraft` namespace (It can be replaced with any modid)
  "minecraft:*_glass": 4, //This will select every item that end with `_glass` under `minecraft` namespace
  "minecraft:black_*": 1, //This will select everything that start with `black_` under `minecraft` namespace
  "minecraft:green_*_glass": 0, //This will select everything that start with `green_` and end with `_glass` under `minecraft` namespace
  "#minecraft:planks": 8 //This is an item tag instead of item name, it will select all items under the tag
}
```