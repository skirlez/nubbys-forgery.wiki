To create a new mod utilizing Forgery, you should create a g3man mod. 

You have to choose between creating a mod with a GameMaker project for defining new assets, and a mod without one. Forgery provides a lot of functionality for adding new assets without a GameMaker project, but if you've worked with GameMaker before then it could be a very convenient option.

If you do choose to use a GameMaker project, Forgery uses version 2024.13.1.242 of the runtime, and I recommend you do the same.

See this page on g3man's own wiki: https://github.com/skirlez/g3man/wiki/Creating-a-new-mod

You can also just start from and edit the example Forgery mods, both found here: https://github.com/skirlez/g3man-examples

## Setting up Forgery as a dependency
After `frida-project-config.jsonc` is created, you can add a block like this to it:
```json
"fetch": {
	"dependencies": ["github:skirlez/nubbys-forgery"],
},
```
to add Forgery as a dependency.

Additionally, edit `mod_order` to include "forgery" in the list first, like so: <br>
`"mod_order" : ["forgery", "your_mod_id"]`

Then, run `frida.py fetch` to fetch dependencies.

Now, when you use Frida, Forgery will build and apply together with your own mod.

## Editing mod.json

Open `mod.json` in `base/(your mod's ID)` for editing.

You need to tell g3man that your mod wants Forgery in order to run.
You can do that by editing the "imports" field, like so:
```json
"imports": [
  {
    "name" : "forgery_7",
    "contingency_type" : "suggest",
    "contingency": {
      "name" : "Nubby's Forgery",
      "link" : "https://github.com/skirlez/nubbys-forgery/releases/tag/BETA-V7"
    }
  }
],
```
This will show an error in g3man if a user tries to apply your mod without Forgery.

Secondly, add Forgery's required custom fields:
(if `"custom"` isn't a field, add it)
```gml
"custom" : {
    "forgery" : {
        "entrypoint_type" : (string),
        "entrypoint" : (entrypoint),
        "translations_path" : (path),
        "compile_all_code_on_load" : (boolean)
    }
}
```

`translations_path` is the path to the translations folder (See [page](https://github.com/skirlez/nubbys-forgery/wiki/Translations)). <br>
You can leave it empty (as `""`) if you don't have or want one.

`compile_all_code_on_load` compiles all Catspeak code your mod provides when it is loaded. Set to either `true` or `false`.
I would recommend `true` for development, as it'll error on startup if there's a problem with the code instead of erroring when it needs to execute.

`entrypoint_type` defines how your mod starts executing code.


It can be set to "runtime":
```gml
"entrypoint_type" : "runtime"
"entrypoint" : { 
    "path" : (path)
},
```
where (path) is a path to a `mod.meow` Catspeak file that will be compiled an executed at runtime. <br>
(All paths are relative to the mod folder. So a path to a `mod.meow` right next to a `mod.json` would just be `"mod.meow"`.)

`entrypoint_type` can also be set to "compiled":
```gml
"entrypoint_type" : "compiled"
"entrypoint" : { 
    "on_load" : (function name)
    "on_unload" : (function name)
},
```
In case your mod has a GameMaker project and you want the entrypoint to be some function from the project. <br>
(You can still have a runtime entrypoint with a mod that has a GameMaker project)

For an example of a filled `mod.json`, see one of [the example mods](https://github.com/skirlez/g3man-examples/blob/main/nubbys-forgery-example-mod-2/g3man/base/example_mod_2/mod.json).

## The entrypoint code file

In case you chose to use a **runtime entrypoint**, your code file should look like this:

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
You can use the Forgery API
[items](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Items)
/ [perks](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Perks)
/ [supervisors](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Supervisors)
/ [challenges](https://github.com/Skirlez/nubbys-forgery/wiki/Registering-Challenges)
to register new content.

If using Catspeak, you can also [call your own code](https://github.com/Skirlez/nubbys-forgery/wiki/Catspeak-and-Code-Execution#executing-your-own-code-files) to organize your code into different files.




