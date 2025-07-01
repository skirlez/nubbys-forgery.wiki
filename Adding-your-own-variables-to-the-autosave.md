Nubby's Forgery creates an accompanying file to the `NUBBY_AutoSave_F.save` autosave file, named `NUBBY_AutoSave_F.save.forgery`.
This page presents functions to add your own variables into this file, so they can be saved and loaded.

## `mod_register_autosave_save_callback(function)`
This function takes in a callback function, which will be called on autosave. The function will be provided with a struct - You can write into this struct, and can later read from it in `mod_register_autosave_load_callback`.

GML Example:
```gml
mod_register_autosave_save_callback(function(data) {
	data[$ "focused_slot"] = global.cmod.focused_slot;
})
```
Catspeak Example:
```lua
mod_register_autosave_save_callback(fun(data) {
	data["focused_slot"] = global.cmod.focused_slot;
})
```
## `mod_register_autosave_load_callback(function)`
This function takes in a callback function, which will be called when loading an autosave. The function will be provided with a struct, which should contain everything your mod wrote in `mod_register_autosave_save_callback`.

GML Example:
```gml
mod_register_autosave_load_callback(function(data) {
	global.cmod.focused_slot = data[$ "focused_slot"];
})
```
Catspeak Example:
```lua
mod_register_autosave_load_callback(fun(data) {
	global.cmod.focused_slot = data["focused_slot"];
})