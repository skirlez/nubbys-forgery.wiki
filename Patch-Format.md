# .gmlp Patch Format
Nubby's Forgery uses its own special patching format. It is designed to be easy to use, resistant to code file updates, and for the patches to be able to used together on the same file, when possible.
(As of now mods can't use this yet, but they will be able to in the future. The modloader itself already uses it, see `/patches` in the source code)

The file has two sections.

# Meta Section
The meta section starts with `meta:`.
It has two variables you can set:

### `target` 
Takes in a code file's name, as it is shown in UndertaleModTool

### `critical`
Defines whether or not this patch is critical for your mod's functionality (cannot work without it).
takes a boolean value, and is true by default (You don't have to specify it at all).
This value will be used for resolving patch conflicts (See section below)

Example Meta section:
```
meta:
target = gml_GlobalScript_scr_Load_AutoSave
critical = false
```

# Patch Section
The patch section starts with `patch:`
It is a list of operations which defines which changes will be made to a file. You can think of this section
as moving a cursor around the file (called the position), and writing things at the cursor's position.
The cursor's position is a line number, and it starts at 1.

There are two types of operations: Moving operations, which change the cursor's position, and writing operations, which add text to the code file.

## Moving Operations

<details>
  <summary><h2>move(lines)</h2></summary>

Adds `lines` to the position.

Example:

```
move(5)
move(-2)
```

Moves the position down 5 lines, then up 2 lines.

</details>

<details>
  <summary><h2>move_to(line)</h2></summary>

Sets the position to `line`.

Example:

```
move_to(9)
move_to(1)
```

Sets the position to line 9. Then, it sets the position to line 1, the start of the file.

</details>

<details>
  <summary><h2>move_to_end()</h2></summary>

Example:

```
move_to_end()
```

Sets the position to the last line in the file.

</details>

<details>
  <summary><h2>find_line_with(substring)</h2></summary>

Moves the position to the first line with `substring`, starting from this line.
Note that if you are already on a line with the substring, this operation won't move.

Example:

```
find_line_with(
    'abc = 5'
)
```

Sets the current position to the first line it finds with `abc = 5`.

</details>

<details>
  <summary><h2>reverse_find_line_with(substring)</h2></summary>

Exactly the same as `find_line_with`, but checks backwards instead of forwards.

</details>

## Writing operations

<details>
  <summary><h2>write_before(string) and write_after(string)</h2></summary>

These operations add a piece of text before or after the current line.
It should be noted that, for example, if on line 5, writing "after" means "between" lines 5 and 6, and writing "before" means "between" lines 4 and 5.

Examples from the modloader's patches:

```
meta:
target = gml_Object_obj_SupervisorPreviewMAIN_Step_0
patch:
find_line_with('switch (SVPreviewVal)')
write_before(
	'on_supervisor_preview_choose_clicked_audio()'
)
```

This patch finds the first line matching `switch (SVPreviewVal)`, and calls a function *before* it is ran.

```
meta:
target = gml_Object_obj_LoadGameBtn_Create_0
patch:
move_to_end()
write_after(
'missing_resources = load_button_is_save_loadable()
mod_message = noone'
)
```

This patch adds a piece of code to the end of the file.

</details>

<details>
  <summary><h2>write_replace(string)</h2></summary>

This function replaces the contents of the entire line with your string.

Examples:
TODO

</details>

# Merging and Conflicts
Forgery Manager allows you to order the mods before patching; this is the order in which patches apply.
Mods that are closer to the top:
- Have their `write_before` code executed earlier
- Have their `write_after` code executed last
- Have priority in case of conflict

In the case where two or more patches use `write_replace` on the same line, there is a conflict; the patcher must choose which one to apply.

It will first check if all but one patches are uncritical patches; if so it will apply the critical patch.

In the case where there's two or more critical patches:
- We cannot proceed. An error will be shown to the user prompting to disable one or more mods from the list of mods

In the case where there's two or more uncritical patches:
- The patcher will apply the patch from the mod closest to the top of the list
