
Nubby's Forgery provides a standard entrypoint.
to use it, Forgery expects a `"forgery"` field inside your `mod.json`'s `"custom"` field.

```gml
"custom" : {
    "forgery" : {
        "entrypoint" : (entrypoint),
        "translations_path" : (path),
        "compile_all_code_on_load" : (boolean)
    }
}
```


(entrypoint) can be a **runtime entrypoint:**
```gml
"entrypoint" : { 
    "type" : "runtime",
    "path" : (path)
},
```
where (path) is a path to a `mod.gml` or `mod.meow` file that will be compiled an executed at runtime.

(entrypoint) can also be a **compiled entrypoint**:

```gml
"entrypoint" : { 
    "type" : "compiled",
    "on_load" : (function name)
    "on_unload" : (function name)
},
```
In case your mod has a GameMaker project.
For an example of a filled `mod.json`, see [the example mod](https://github.com/skirlez/nubbys-forgery-example-mod/blob/main/base/mod/mod.json).


To avoid having everything in one file, you can execute more of your own files from the entrypoint. See this [page](https://github.com/Skirlez/nubbys-forgery/wiki/Catspeak-and-Code-Execution).

## The loading process
- Forgery reads mods folder and starts iterating through every mod.
For every mod:
1. `mod.json` is read
2. Translations folder is read and loaded into the game
3. Entrypoint code file is initialized and `on_load` is called
(You then register your items, perks, supervisors, and so on)
4. If no errors occurred, the mod is now loaded

## Gameplay loading/Indexing

Nubby's Number Factory keeps most of its resource data in several large arrays, with each index in each array corresponding to some property of a resource.

For example, the Pants item takes index 0. In the array responding to item descriptions (`obj_ItemMGMT.ItemDesc`), you will find the Pants description inside index 0 there. (`obj_ItemMGMT.ItemDesc[0]`)

So, when the modloader indexes some resource, it means those arrays are resized to fit a new index, and all the arrays are filled with the resource's data at that new index. Thus, your resource gets integrated into some base game system.

You reach the supervisor screen ->

- Supervisors are indexed (only data relevant to the selection screen, such as the preview sprite, cost, etc...)

You press GO ->

In an **arbitrary and unknown order:**
- Items are indexed
- Perks are indexed
- Your supervisor's create event, if it is selected, is ran
- Your supervisor's gameplay sprites, if it is selected, are indexed

There is no manual "de-indexing" process, as the objects holding these arrays gets destroyed once you abandon/win a game, and in fact only starts existing when you start a game.

## Mod unloading
1. Entrypoint code file's `on_unload` function is called
2. All resources belonging to the mod are cleaned up
3. The mod is no longer loaded