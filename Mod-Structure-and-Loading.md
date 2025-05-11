Nubby's Forgery has a modular structure. The only two files you really need are `mod.json`, and a `*.meow` file called the **entrypoint**, which is specified in `mod.json`.

## `mod.json`
```gml
{
    "mod_id" : (string),
    
    "display_name" : (string),
    
    "description" : (string),
    "credits" : (array of strings),
    
    // This is an arbitrary version string decided by you
    "version" : (string),

    // This is the target modloader version.
    // The modloader will check this to prevent the case
    // where an older version of the modloader tries to load a newer mod.
    // if this number is higher than the modloader's version, it will refuse to load the mod.
    "target_modloader_version" : (number),

    // Path to the entrypoint code file. This will be the first thing your mod runs.
    "entrypoint_path" : (string path),
    
    // Path to the languages folder
    // These translations will be read from before the entrypoint file is executed
    "translations_path" : (string path),
    
    // Should all code files be compiled when the mod is loaded?
    // If true, the mod will only load if all of them compile without error
    "compile_all_code_on_load" : (boolean)
}
```
For an example of a filled `mod.json`, see [the example mod](https://github.com/Skirlez/nubbys-forgery-example-mod).

To avoid having everything in one file, you can execute more of your own files from the entrypoint. See this [page](https://github.com/Skirlez/nubbys-forgery/wiki/Catspeak-and-Code-Execution).

## The loading process
- Modloader reads mods folder and starts iterating through every mod.
For every mod:
1. `mod.json` is read
2. Translations folder is read and loaded into the game
3. Entrypoint code file is initialized and `on_load` is called
(You then register your items, perks, supervisors, and so on)
4. If no errors occurred, the mod is now loaded

## Gameplay loading
"**Gameplay registered**" means this aspect of your mod gets integrated into the appropriate base game system.

You reach the supervisor screen ->

- Supervisor sprites are gameplay registered

You press GO ->

In an **arbitrary and unknown order:**
- Items are gameplay registered
- Perks are gameplay registered
- Your supervisor, if selected, is gameplay registered

## Mod unloading
1. Entrypoint code file's `on_unload` function is called
2. Game Event callbacks are deregistered
3. Items are deregistered
4. Perks are deregistered
5. Supervisors are deregistered
6. Translation keys are removed
7. Sprites are deleted
8. Audio streams are destroyed
9. Cached code files are removed
10. The mod is no longer loaded