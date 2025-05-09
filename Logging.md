# Setting up logging
To get a window where the game can log to, I made this very small program called [slip](https://github.com/Skirlez/slip).
You run it and it should just work. In the future I'll add a configuration file to the modloader so you can change which port it sends logs to.

# Logging

## `log(text...)`
Takes in up to 16 text arguments, and logs all of them with space `" "` as a separator. Your mod ID prefixes the log message.

Example usage:

Say our `mod_id` is `"example_mod"`
```lua
log("Hello", "World!!!!")
```
Logs:
`[example_mod] Hello World!!!!`