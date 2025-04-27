## `register_mod_item(item_struct, item_id)`

Registers this item struct and gives it the ID "`mod_id`:`item_id`".
Item structs MUST have these variables:
```
-- The translation key of the item's name
display_name - string

-- The translation key of the item's description
description - string

-- The sprite that should be assigned to the item's object
-- See how to register your own sprites 
-- in here https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Assets-(Sprites,-Audio)
sprite - sprite asset

-- The game event on which the item triggers.
-- For a list, see here https://github.com/Skirlez/nubbys-forgery/wiki/List-of-Game-Events
trigger_condition - string

-- Alternate trigger condition's game event for mutant tony
alt_trigger_condition - string

-- 1 is used for normal items, 2 is used for upgraded items
level - number

-- Item types:
-- 0 - Item
-- 1 - Upgraded Item
-- 2 - Corrupted Item
-- 3 - Upgraded Corrupted Item
-- 4 - Food
type - number

-- Item tiers:
-- 0 - Common
-- 1 - Rare
-- 2 - Ultra Rare
tier - number

-- Relates to unused gameplay mechanics. Tinker with at your own risk.
status - number

-- effect_id is a string describing what the item does
-- It is only used for identification by other objects in code,
-- for example the The Eggy Perk, the perk that retriggers summoning items,
-- checks this variable so it knows what to retrigger.
-- For a list of base game effects see TODO
effect_id - string

-- Which pool this item will show up in
-- 0 - Unobtainable
-- 1 - Nubby-Mart
-- 2 - Black Market
-- 3 - Café Nubby

-- Do not set it to 3.
pool - number

-- Price added to the item's base rarity price (can be negative)
-- Base rarity prices:
-- Common - 5
-- Rare, Ultra-Rare - 10
offset_price - number

-- Upgrade's item ID
upgrade_item_id - string

-- Odds that affect the item's chance of appearing in early, mid, and endgame.
-- 5, 5, 5 is the default.
odds_weight_early - number
odds_weight_mid - number
odds_weight_end - number

-- Event functions
-- These functions are going to be called by the modloader!
-- In all event functions, self is the instance of the item running this code

-- Runs when the item is created
on_create - function
-- Runs when triggered
on_trigger - function
```
If the struct is missing one of these, or if one of these has the wrong type, the modloader will warn about it and not register the item. See the example mod's 
[example_item.meow](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/items/example_item.meow) 
for how it creates a struct, and 
[items.meow](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/items/items.meow) 
for how it registers the structs.

You can additionally have these variables, but they are optional, and the item will work without them:
```
-- Runs when a round is initialized (before Nubby is launched)
on_round_init - function

-- Runs once per frame (for every item that exists)
on_step - function

-- Overrides the default behavior for how to evaluate the description translation key
-- (by default, this is scr_Text(item.description, "\n"))
description_evaluate - function
```


## `register_all_mod_items(path)`

Attempts to register all items in the **relative path** `path` (relative to the mod's root directory).
It will do so by trying to run every code file's `construct()` function in that directory.
If the file doesn't have one, it will log an error and skip to the next item. Item IDs are inferred from the code files' filenames.