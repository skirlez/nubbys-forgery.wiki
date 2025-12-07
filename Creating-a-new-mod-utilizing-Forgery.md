To create a new mod utilizing Forgery, you should create a g3man mod. https://github.com/skirlez/g3man/wiki/Creating-a-new-mod

You have to choose between creating a mod with a GameMaker project for defining new assets, and a mod without one. Forgery provides a lot of functionality for adding new assets without a GameMaker project, but if you've worked with GameMaker before then it could be a very convenient option.

Also, if you do choose to use a GameMaker project, Forgery uses version 2024.13.1.242 of the runtime, and I recommend you do the same.

## Setting up the testing profile

1. Download the latest Forgery ZIP from https://github.com/skirlez/nubbys-forgery/releases/latest
2. Unzip and copy the `forgery` folder to your mod's `base` folder

3. Open `profile.json` for editing
4. Change `mod_order` to include "forgery". Make sure it appears before your mod's ID (which should also be there).
   (This field controls which mod has higher priority in the testing profile)

Now, when you use `frida.py` as explained in the g3man wiki, Forgery will apply together with your own mod.

## Editing mod.json

Open `mod.json` in `base/mod` for editing.

Firstly, **add Forgery as a dependency of your mod.**
```json
"depends" : [
    {
        "mod_id" : "forgery",
        "versions" : ["1.0"],
        "order" : "before_us"
    }
],
```

This will show an error in g3man if a user tries to apply your mod without forgery.
Secondly, add Forgery's required custom fields:

(if `"custom"` isn't a field, add it)
```gml
"custom" : {
    "forgery" : {
        "entrypoint" : (entrypoint),
        "translations_path" : (path),
        "compile_all_code_on_load" : (boolean)
    }
}
```

`translations_path` is the path to the translations folder (TODO: documentation). <br>
You can leave it empty (as `""`)

`compile_all_code_on_load` compiles all Catspeak code your mod provides when it is loaded. Set to either `true` or `false`.
I would recommend `true` for development, as it'll error on startup if there's a problem with the code instead of erroring when it needs to execute.

`entrypoint` can be a **runtime entrypoint:**
```gml
"entrypoint" : { 
    "type" : "runtime",
    "path" : (path)
},
```
where (path) is a path to a `mod.meow` file that will be compiled an executed at runtime. <br>
(All paths are relative to the mod folder. So a path to a `mod.meow` right next to a `mod.json` would just be `"mod.meow"`.)

(entrypoint) can also be a **compiled entrypoint**:

```gml
"entrypoint" : { 
    "type" : "compiled",
    "on_load" : (function name)
    "on_unload" : (function name)
},
```
In case your mod has a GameMaker project and you want the entrypoint to be there. <br>
(You can still have a runtime entrypoint with a mod that has a GameMaker project)


For an example of a filled `mod.json`, see [the example mod](https://github.com/skirlez/nubbys-forgery-example-mod/blob/main/base/mod/mod.json).

## The entrypoint code file

In case you chose to use a **runtime entrypoint**, your code file should look like this:

(gml)
```gml
on_load = function() {
  // code...
}
on_unload = function() {
  // code...
}
```
(Catspeak)
```lua
on_load = fun {

}
on_unload = fun {

}
```

In case you chose a **compiled entrypoint**, you should provide two functions like so, in any Script asset:
```gml
function my_cool_mod_load() {
	
}
function my_cool_mod_unload() {
	
}
```

## What Next
You can [call your own code](https://github.com/Skirlez/nubbys-forgery/wiki/Catspeak-and-Code-Execution#executing-your-own-code-files), and register your mod's 
[items](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Items)
/ [perks](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Perks)
/ [supervisors](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Supervisors)
from those functions.





