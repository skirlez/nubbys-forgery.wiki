The modloader provides several functions for registering assets.

- `register_mod_sprite(sprite, name)`

Registers a sprite with a name. It can later be retrieved with `get_mod_sprite(name)`.
When the mod is unloaded, this sprite will be freed automatically.

- `get_mod_sprite(name)`

Gets the sprite with that name belonging to your mod.