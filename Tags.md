All Forgery resources can be tagged by providing a `tags` variable in their struct. The tags will be copied from it when you register the resource. (meaning, modifying that array later won't do anything).

## forgery.get_resources_with_tag(type, tag)

`type` can be one of `forgery.resources.item/perk/supervisor/challenge`

The function returns the list of all resource structs that have this tag.


### Example
This is how Forgery adds items to the Mystery Box Perk's item pool.
```gml
function add_items_to_mystery_box_perk() {
	var items = forgery.get_resources_with_tag(forgery.resources.item, "forgery:mystery_box_friendly")
	for (var i = 0; i < array_length(items); i++) {
		var index = mod_registry_get_left(global.index_registry, forgery.resources.item, items[i])
		array_push(MystBoxPool, index)
	}
}
```