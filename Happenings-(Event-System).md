Nubby's Forgery has its own event system named Happenings (to avoid confusion between it, GameMaker events, Nubby's own Game Events...)

# Functions

## `create_happening(name)`
Registers a happening and gives it a name. For compatibility with mods, please prefix the name with your mod ID.
This function also returns the happening struct.

## `get_happening(name)`
Returns the happening struct with the given name.

## `happening.subscribe(callback)`
This is a method of the happening struct. This is how you supply a callback to a happening.
For example:
```lua
let happening = get_happening("example_mod:example_happening")
happening.subscribe(fun {
-- code will run when happening is triggered
})
```

## `happening.trigger(argument_struct)`
Triggers a happening struct, running all of the functions subscribed to it, and passes the `argument_struct` to each of them as a parameter.

# Built-in Happenings
The modloader provides a handful of built-in happenings.

|Happening Name|Description|Argument Struct|
|-|-|-|
|"on_game_event"|This happening is triggered when *any* of the game's Game Events are triggered| ` { event_name - string  }`|


# Example
Registering to "on_game_event"
```lua
get_happening("on_game_event").subscribe(fun (argument_struct) {
    -- argument_struct holds event_name
    -- we can check if it's a specific one, and run code when that happens
    if (argument_struct.event_name == "10Popped") {
    -- run code
    }
})
```