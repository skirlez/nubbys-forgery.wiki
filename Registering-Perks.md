## `forgery.register_perk(perk_struct, perk_id)`

Registers this perk struct and gives it the ID `"{mod_id}:{perk_id}"`.
Perk structs MUST have these variables:

```
-- The translation key of the perk's name
display_name - string

-- The translation key of the perk's description
description - string

-- The sprite that should be assigned to the perk object
sprite - sprite asset

-- The Game Event on which the perk triggers.
-- For a list, see here https://github.com/Skirlez/nubbys-forgery/wiki/List-of-Game-Events
game_event - string

-- Tiers:
-- 0 - Common
-- 1 - Rare
-- 2 - Ultra-Rare
tier - number

-- Type
-- Common and and perks obtainable through the capsules use 0
-- Rare and perks that can only be obtained through food use 1
-- Ultra-Rare perks use 2
type - number

-- Which pool this perk will show up in
-- 0 - Unobtainable
-- 1 - Loot Capsules
pool - number

-- Perk trigger effect color
trigger_fx_color - color

-- This variable controls whether or not
-- To draw an additional window under the description
-- Displaying a certain game mechanic.
-- As of now, the only possible values are:
-- 0 - Nothing
-- 1 - Show disabled item definition
-- 1 is only used by The Snakey Perk.
perk.additional_info_type - number

-- Runs when the perk is created
perk.on_create - function
-- Runs when the perk is triggered
perk.on_trigger - function



```

Optional variables:
```
-- If this is set to true, Forgery won't insert some boilerplate code for your perk, 
-- like checking if its disabled, calling `scr_PerkQueue()`,
-- and so on. This variable is false if not set.
manage_own_trigger - boolean
```