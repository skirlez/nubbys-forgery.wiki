Forgery provides several functions for registering assets in case you don't want your mod to have a GameMaker project. 

(These aren't of much use if you do have a GameMaker project, as you can just add assets directly...)

The idea is that you first load your assets at runtime using relevant built-in GameMaker functionality, and then register those assets with forgery, which will provide you a convenient way to reobtain those assets with an identifier, and will also unload said assets for you if your mod gets unloaded.


## `forgery.get_path(path, [warn = true])`

This function allows you to transform a **relative path** `path` starting from your mod's root directory
(For example: `"sprites/sprite.png"`) into the path relative to the game folder itself. GameMaker functions want this path, and they will not understand the mod relative path.

`warn` decides whether or not Forgery should check and warn if the file you're trying to get the path of really exists.
By default it gets passed in as `true`.

# Sprites

## `forgery.register_sprite(sprite, name)`

Registers a sprite with a name. It can later be retrieved with `forgery.get_sprite(name)`.
When the mod is unloaded, this sprite will be freed automatically (if added at runtime).

This function does not handle importing the sprite. That is done using the built-in GameMaker functions 
[sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm)
and 
[sprite_add_ext](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add_ext.htm), 
and by storing the sprite as a horizontal spritesheet ([like this](https://github.com/Skirlez/nubbys-forgery-example-mod/blob/main/sprites/spr_spring_item.png))

Example usage:
```lua
-- Get the full path for use with sprite_add
let spring_sprite_path = forgery.get_path("sprites/spr_spring_item.png")

-- Say our sprite is a spritesheet with 16 frames, and we want our origin point to be 48x48, as is standard for 96x96 items.
-- We will run a line like this:
let spring_sprite = sprite_add(spring_sprite_path, 16, false, false, 48, 48)

-- Register the sprite for later use
forgery.register_sprite(spring_sprite, "spr_spring_item")
```

## `forgery.get_sprite(name)`

Gets the sprite with that name belonging to your mod.
Example usage:
```lua
item.sprite = forgery.get_sprite("spr_spring_item")
```

# Sounds
## `forgery.register_sound(sound, name)`

Much like `forgery.register_sprite`, this registers a sound with a name. It can later be retrieved with `forgery.get_sound(name)`.
When the mod is unloaded, this sound will be freed automatically (if it was added at runtime).

This function does not handle importing the sound. That is done by the built-in GameMaker function [audio_create_stream](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Audio/audio_create_stream.htm), and by storing your file in .ogg format.

Example usage:
```lua
let sound = audio_create_stream(forgery.get_path("sounds/my_sound_file.ogg"))
forgery.register_sound(sound, "snd_my_sound")
```

## `forgery.get_sound(name)`

Gets the sound with that name belonging to your mod.
Example usage:
```lua
supervisor.go_sound = forgery.get_sound("snd_my_sound")
```