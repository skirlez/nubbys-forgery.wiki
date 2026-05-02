## `forgery.register_challenge(challenge_struct, challenge_id)`
Registers this challenge struct and gives it the ID `"{mod_id}:{challenge_id}"`. Challenge structs MUST have all the variables in the next section. If any are missing, it will not get registered.

# Supervisor Struct
### `display_name` - String
The translation key of the challenge's name.

### `description` - String
The translation key of the challenge's description.

### `sprite` - Sprite
How the challenge should look in the menu. In vanilla, these sprites are usually 233x213 and are centered (origin at 106x66).

### `oval_sprite` - Sprite
The oval-shaped sprite of the challenge seen during gameplay. In vanilla, these sprites are usually 174x144, are centered (origin at 87x57), and have their animation speed set to 12 FPS.

### `on_create` - Function
Ran when the challenge manager object is created at the start of the game.
