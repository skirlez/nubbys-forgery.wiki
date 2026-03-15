## `forgery.register_supervisor(supervisor_struct, supervisor_id)`
Registers this supervisor struct and gives it the ID `"{mod_id}:{supervisor_id}"`. Supervisor structs MUST have all the variables in the next section. If any are missing, it will not get registered.

# Supervisor Struct
### `display_name` - String
The translation key of the supervisor's name.

### `description` - String
The translation key of the supervisor's description

### `sprites` - Supervisor Sprites Struct
More on this struct below, in the next section

### `clicked_sounds` - Array of Sounds
An array of sounds to play when your supervisor is clicked in the selection screen. Can be empty.

### `go_sound` - Sound
The sound that plays when you press GO with your supervisor selected. (Base Tony uses `au_Tony_VOGo`)

### `name_color` - Color
The color of the supervisor's name on the supervisor selection screen.

### `cost` - Number
The cost of the supervisor in stars. 0 is recommended.

### `on_create` - Function
Ran when the supervisor object is created at the start of the game.

### `on_destroy` - Function
Ran when the game ends and you go to the menu/restart

# Supervisors Sprites Struct

The sprites struct must have the following variables:
### `idle_neutral` - Sprite
The idle sprite for this supervisor, used during gameplay

### `preview` - Sprite
The preview sprite for this supervisor, used during the selection screen

## Optional variables
The sprites struct *can* have the following variables, but it doesn't have to. Any missing variable
will get set to whatever `idle_neutral` is.

### `preview_clicked` - Sprite
### `angry` - Sprite
### `evil` - Sprite
### `head_swivel` - Sprite
### `scream` - Sprite
### `idle_happy` - Sprite
### `idle_sad` - Sprite
### `idle_weird` - Sprite

## Optional (Tutorial) variables
Not only do you not need the following variables, but they don't need you... They are only used in the tutorial, where you can't select your supervisor.

### `talk` - Sprite
### `sad` - Sprite

## These Ones are Literally Unused,
But did you know every supervisor in the game has them anyway?
 
### `happy` - Sprite
### `idle_grimace` - Sprite
