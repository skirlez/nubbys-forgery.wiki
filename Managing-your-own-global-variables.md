## Global Variables
GameMaker has global variables you can access anywhere by typing `global.variablename`. For Nubby's Forgery mods, while you have access to `global`, it is a bad idea to use it for your own global variables:
- Nothing guarantees another mod won't happen to use the same variable name
- When your mod unloads, that variable stays in memory (This is minor, but still...)

## `global.cmod`
`cmod`, meaning current mod, is a global variable which holds the struct of the mod the currently executing code file belongs to. It is managed by the modloader itself. Since it is a struct unique to your mod, you can simply write and read to 
`global.cmod.variablename` instead of `global.variablename`, solving both of the issues mentioned earlier.

Note that `global.cmod` is actually a struct representation of your `mod.json`, and already has variables corresponding to the fields there. See [Mod Structure and Loading](https://github.com/Skirlez/nubbys-forgery/wiki/Mod-Structure-and-Loading) for those.