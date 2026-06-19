All Forgery functions that need to know what the executing mod is (e.g. `forgery.register_item`, `forgery.mod_log`) do so via an optional parameter called `wod`, which is automatically set to `global.cmod`.

For example: The TRUE signature of `forgery.register_item` is:

```gml
forgery.register_item(item_struct, item_id, [wod])
```

Which means, if you wanted to, you can call functions on behalf of other mods, if you obtained their mod struct. I'm not sure why you'd want to do this, and it's also completely undocumented on how you obtain other mod structs.