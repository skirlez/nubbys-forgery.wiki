To create a new mod utilizing Forgery, you should create a g3man mod. https://github.com/skirlez/g3man/wiki/Creating-a-new-mod

You have to choose between creating a mod with a GameMaker project for defining new assets, and a mod without one. Forgery provides a lot of functionality for adding new assets without a GameMaker project, but if you've worked with GameMaker before then it could be a very convenient option.

Also, if you do choose to use a GameMaker project, Forgery uses version 2024.13.1.242 of the runtime, and I recommend you do the same.

## Editing mod.json

Once you have your mod ready, open `mod.json` in `base/mod` for editing.

Firstly, **add forgery as a dependency of your mod.**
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

In case you chose a **compiled entrypoint**, you should provide two functions like:
```gml
function my_cool_mod_load() {
	
}
function my_cool_mod_unload() {
	
}
```
in a Script resource.

## What Next
You can [call your own code](https://github.com/Skirlez/nubbys-forgery/wiki/Catspeak-and-Code-Execution#executing-your-own-code-files), and register your mod's 
[items](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Items)
/ [perks](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Perks)
/ [supervisors](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Supervisors)
from those functions.





