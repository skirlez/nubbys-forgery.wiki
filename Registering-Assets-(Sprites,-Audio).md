The modloader provides several functions for registering assets.

## `mod_get_path(path, [warn = true])`

This function allows you to transform a **relative path** `path` starting from your mod's root directory
(For example: `"sprites/sprite.png"`) into the full path on your computer. Some GameMaker functions want this path, and they will not understand the relative path.

`warn` decides whether or not the modloader should check and warn if the file you're trying to get the path of really exists.
By default it gets passed in as `true`.

## `register_mod_sprite(sprite, name)`

Registers a sprite with a name. It can later be retrieved with `get_mod_sprite(name)`.
When the mod is unloaded, this sprite will be freed automatically.

In order to use this function you will need to **load the sprite before calling it**.
This can be done using the built-in GameMaker functions 
[sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm)
and 
[sprite_add_ext](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add_ext.htm), 
and by storing the sprite as a horizontal spritesheet ([like this](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/sprites/spr_spring_item.png))

Example usage:
```lua
-- Get the full path for use with sprite_add
let spring_sprite_path = mod_get_path("sprites/spr_spring_item.png")

-- Say our sprite is a spritesheet with 16 frames, and we want our origin point to be 48x48, as is standard for 96x96 items.
-- We will run a line like this:
spring_sprite = sprite_add(spring_sprite_path, 16, false, false, 48, 48)

-- Register the sprite for later use
register_mod_sprite(spring_sprite, "spr_spring_item")
```

## `get_mod_sprite(name)`

Gets the sprite with that name belonging to your mod.
Example usage:
```lua
item.sprite = get_mod_sprite("spr_spring_item")
```