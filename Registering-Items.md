## `forgery.register_item(item_struct, item_id)`

Registers this item struct and gives it the ID `"{mod_id}:{item_id}"`.
Item structs MUST have all the variables in the next section. If any are missing, it will not get registered.

# Item Struct
### `display_name` - String
The translation key of the item's name

### `description` - String
The translation key of the item's description

### `sprite` - Sprite
The sprite that should be assigned to the item's object

### `game_event` - String
The Game Event on which the item triggers.
For a list, see here https://github.com/Skirlez/nubbys-forgery/wiki/List-of-Game-Events

### `alt_game_event` - String
Alternate Game Event for Mutant Tony

### `level` - Number
1 - Normal item

2 - Upgraded item

### `tier` - Number
0 - Common

1 - Rare

2 - Ultra Rare

### `augment` - String
`"none"` - Used by non-corrupted items

`"corrupted"` - Used by corrupted items

### `effect` - String
String describing what the item does.
It is only used for identification by other objects in code.

For example: The Eggy Perk (the perk that retriggers summoning items)
checks this variable, and any item with the value `"summoner"` is retriggered.
For a list of base game effects see TODO

### `pool` - Number
Which pool this item will show up in

0 - Unobtainable

1 - Nubby-Mart

2 - Black Market

3 - Café Nubby

### `offset_price` - Number
Price added to the item's base rarity price (can be negative)
Base rarity prices:

Common - 5

Rare, Ultra-Rare - 10


### `upgrade_item_id` - String
Upgrade's item ID

### `on_create` - Function
Runs when the item is created.

### `on_trigger` - Function
Runs when the item is triggered. 


## Optional variables

You can additionally have these variables, but they are optional, and the item will work without them:
### `on_round_init` - Function
Runs when the round is initialized (before Nubby is launched)

### `on_step` - Function
Runs every frame

### `manage_own_trigger` - Boolean
If this is set to true, Forgery won't insert some boilerplate code for your item, like checking if its disabled, calling `scr_ItemQueue()`,
and so on. This variable is false if not set.

### `odds_weight_early`, `odds_weight_mid`, `odds_weight_end` - Number

Odds that affect the item's chance of appearing in early, mid, and endgame.
5, 5, 5 is the default. Vanilla values never go above 5 in these variables,
but increasing them beyond that does work.

### `food` - Boolean
This should be set to true for food items, (alongside with `game_event` being set to "Eat", and `alt_game_event` to "Empty").

### `food_crumb_colors` - Array
Which colors should the game use for food crumbs, if the item is a food item.

## Example
See the example mod's 
[example_item.meow](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/base/mod/items/example_item.meow) 
for how it creates a struct, and 
[items.meow](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/base/mod/items/items.meow) 
for how it registers the structs.
