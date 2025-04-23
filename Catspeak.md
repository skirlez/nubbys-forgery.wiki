Mods include [Catspeak](https://github.com/katsaii/catspeak-lang) files. Catspeak, like GML, is a scripting language. 

The modloader reads the Catspeak files that mods have, and executes them. If you know how to use GML, then Catspeak is very similar. 
This page goes over implementation details specific to the modloader. For a language overview see this page: https://www.katsaii.com/catspeak-lang/3.2.0/lan-overview.html

## Execution Contexts
While you're executing code in Catspeak, there is an **execution context** you must pay attention to, like in GML.
If you write code like this in your file:
```
thing = 5
```
That variable will be saved to the file's **global struct**.
if you instead write code like this in your file:
```
self.thing = 5
```
That variable will be saved to `self`'s variables, whatever `self` might refer to.

Below is a short table, detailing what `self` is for each situation.

If `self` is undefined, it means the modloader does not guarantee it points to anything, so avoid using it.

|Code|Context|
|-|-|
|Mod entrypoint file|globals=File's own, `self`=undefined|
|File called using `execute_mod_code_file_from_path`|globals=File's own, `self`=undefined|
|File obtained using `get_code_file` and then called|globals=File's own, `self`=Caller's globals|

When it is written that a file has globals set to the file's own, it means if you write something like this in a file
```
thing = 5
```
The next time that file is executed, `thing` will still be 5, because the **global struct belong to the file itself.**


There's two mode types of code that gets executed, with a special context:

|Code|Context|
|-|-|
|Item file called using register_mod_item|globals=Item struct of item being registered, `self`=undefined|
|Item file method|globals=Item struct the method came from, `self`=Item object instance|

There's an important difference here. Item files don't have their own globals - you may want to use an item file to define two items, like a base item and an upgrade - So when you execute that file again, it is assigned an entirely new global struct.
