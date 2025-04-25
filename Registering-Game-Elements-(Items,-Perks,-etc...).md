The modloader provides several functions for registering game elements.

- `register_mod_item(item_struct, item_id)`

Registers this item struct and gives it the ID "`mod_id`:`item_id`".
Item structs MUST have these variables:
```
-- The translation key of the item's name
display_name - string
-- The translation key of the item's description
description - string

-- The game event on which the item triggers.
-- For a list, see here https://github.com/Skirlez/nubbys-forgery/wiki/List-of-Game-Events
trigger_condition - string

-- Alternate trigger condition's game event for mutant tony
alt_trigger_condition - string

-- The sprite that should be assigned to the item's object
sprite - sprite asset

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
offset_price : 0,
upgrade_item_id : "",
odds_weight_early : 0,
odds_weight_mid : 0,
odds_weight_end : 0,
on_create : global.empty_method,
on_round_init : global.empty_method,
on_step : global.empty_method,
on_trigger : global.empty_method,
```