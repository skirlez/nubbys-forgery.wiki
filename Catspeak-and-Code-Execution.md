Mods include [Catspeak](https://github.com/katsaii/catspeak-lang) files. Catspeak, like GML, is a scripting language. 

The modloader reads the Catspeak files that mods have, and executes them. If you know how to use GML, then Catspeak is very similar. 
This page goes over implementation details specific to the modloader. For a language overview see this page: https://www.katsaii.com/catspeak-lang/3.2.0/lan-overview.html

# Nearly everything is exposed to you
Every single resource is exposed to you when running mods, except select functions.
Here's a table with reasons as to why:
|Functions|Reason|
|-|-|
|`keyboard_key_press`, `keyboard_key_release`|High malicious potential, as these press keys out of the game too|
|`get_open_filename`, `get_save_filename`, `get_open_filename_ext`, `get_save_filename_ext`|These functions can bypass the save/load sandbox|

***Important!*** Global built-in variables, such as `room`, `async_load`, `view_camera`, etc. Can be obtained by adding `_get()` to the end of their name. So to get the current room, you'd call `room_get()` for example.

# Executing your own code files
The modloader provides you with several functions to execute any code files belonging to your mod.

Let's say we have this file, at `(your mod's folder)/folder/code.meow`:
```lua
log_info("Hello World!")
my_function = fun {
    log_info("This is my function!")
}
```
We'll be using it as an example here.

## `execute_mod_code_file(path)`

The simplest thing you can do is execute one of your code files, and that is what `execute_mod_code_file(path)` does.

```lua
-- Get and run code file
execute_mod_code_file("folder/code.meow") -- logs "Hello World!"
```


## `get_code_file(path)`

You can use `get_code_file(path)` gets the code file at `path` that belongs to this mod.
This is a **relative path**, meaning it starts from the mod folder. 

After you get the file, you can run it like a function.
```lua
-- Get the file
file = get_code_file("folder/code.meow")
-- Run it
file() -- logs "Hello World!"
```

## `catspeak_globals(code_file)`

But say you want to access a **function** defined inside your code file. You need to access the file's global struct after it runs.
This can be done like so, with Catspeak's own `catspeak_globals` function:
```lua
-- Get the file
file = get_code_file("folder/code.meow")
-- Run it so the functions get defined, if you haven't ran it before
file() -- logs "Hello World!"
-- Get file globals
file_globals = catspeak_globals(file)
-- Call our function from the globals
file_globals.my_function() -- logs "This is my function!"
```

**Important!** You have to run the file before calling the function because the functions are not defined up to that point.
It is only when you run the file, and the line `my_function = fun {` is reached, that the function exists.
You can think of running a code file as **initializing** it, which is the term that will be used to describe this action
from now on.

## `get_code_file_globals(path)`

You can use `get_code_file_globals(path)`, which returns the globals of a file right away.
```lua
-- Get the file
file = get_code_file("folder/code.meow")
-- Initialize the file so the functions get defined. This MUST happen at some point before running the code below, or you'll get an error.
file() -- logs "Hello World!"

-- Anywhere else in the mod
-- Get file globals
file_globals = get_code_file_globals("folder/code.meow")
-- Call our function from the globals
file_globals.my_function() -- logs "This is my function!"
```

## `init_code_file_and_get_globals(path)`

There are legitimate cases where you really want to run a method from a file just once.
For that, you can use `init_code_file_and_get_globals(path)`, which both initializes the file and will get its globals.
You can technically use it on a file that's already been ran, but it would be redundant, so I recommend only using it on files
you run once.
```lua
file_globals = init_code_file_and_get_globals("folder/code.meow") -- logs "Hello World!"
file_globals.my_function() -- logs "This is my function!"
```

### A note on performance
When you get a file using any of these functions, it is read and compiled in real-time **once**, and then cached. Any retrieval after that retrieves that does not read the file from disk or compile anything. **It's essentially as costly as a few hashmap accesses** (So almost none at all)

Additionally, you may set `compile_all_code_on_load` to `true` in your `mod.json`. This will cause all files to be read and compiled when the mod is loaded, so none of those functions will ever read from disk or compile. It will also prevent your mod from loading if any of your files fail to compile.

### Why so many functions when you can do everything with just 2 of them?
I imagine people will have many items / perks defined, so using an optimal function could save you quite a few lines.
Additionally, beginner programmers may be unfamiliar with concepts like variables storing functions, So I think it'll be helpful to have something that abstracts that away somewhat.