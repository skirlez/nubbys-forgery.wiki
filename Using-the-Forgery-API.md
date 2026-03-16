After you have a g3man mod, you can call Forgery functions using the provided Forgery API object (See this [page](https://github.com/skirlez/g3man/wiki/Dependencies-and-API-Objects) on the g3man wiki)

As of now, the latest (and only) API object Forgery exports is `forgery_7`. So, you can access all of the functions listed in this wiki using `global.forgery_7.functionname`. If using a GameMaker project, and calling Forgery functions from within GameMaker code, you can declare a macro:

```gml
#macro forgery global.forgery_7
```
To then be able to call any function like `forgery.functionname`.

Additionally, if running code from within Catspeak, a dynamic constant `forgery` is made for you, so you can also do `forgery.functionname`.
The API object that is selected depends on `custom.forgery.target_version` inside `mod.json`.

