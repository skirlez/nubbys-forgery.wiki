## The loading process
Forgery reads the mods folder and starts iterating through every mod.
For every mod:

1. `mod.json` is read
2. `custom.forgery.translations_path` is read and loaded into the game (if it exists)
3. `custom.forgery.entrypoint.on_load` is called / the `on_load` function from `custom.forgery.entrypoint.path` is called
(You then register your items, perks, supervisors, and so on)

4. If no errors occurred, the mod is now loaded

## Gameplay loading/Indexing

Nubby's Number Factory keeps most of its resource data in several large arrays, with each index in each array corresponding to some property of a resource.

For example, the Pants item takes index 0. In the array responding to item descriptions (`obj_ItemMGMT.ItemDesc`), you will find the Pants description inside index 0 there. (`obj_ItemMGMT.ItemDesc[0]`)

So, when Forgery indexes some resource, it means those arrays are resized to fit a new index, and all the arrays are filled with the resource's data at that new index. Thus, your resource gets integrated into some base game system.

Modded resources get indexed right after all vanilla resources of that type are indexed. So the following section explains exactly when each resource type gets indexed.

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
1. `custom.forgery.entrypoint.on_unload` is called / `custom.forgery.entrypoint.path`'s `on_unload` function is called
2. All resources belonging to the mod are cleaned up
3. The mod is no longer loaded