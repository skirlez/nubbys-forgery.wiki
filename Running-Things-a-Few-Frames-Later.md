Title

## `forgery.run_delayed(frames, arg, function)`
Runs `function` in `frames` frames, passing in the `arg` object. It does so while still remembering which mod called it, so you can call Forgery functions from this callback.

Example:

in GML
```gml
forgery.run_delayed(30, undefined, function () {
    forgery.log("Hello!")
})
```

in Catspeak
```lua
forgery.run_delayed(30, undefined, fun {
    forgery.log("Hello!")
})
```

This code will print "Hello!" in 30 frames.

Using the `arg`:
in GML
```gml
forgery.run_delayed(30, id, function(this) {
    forgery.log("Accessing variable from the object that called this: " + string(this.variable))
})
```

in Catspeak
```lua
forgery.run_delayed(30, self.id, fun(this) {
    forgery.log("Accessing variable from the object that called this: " + string(this.variable))
})
```
If you want to pass in two arguments, you can just pack them into a struct and pass that in instead.


It should be noted the internal timer(s) used to queue these functions tick down in the Begin Step event. Meaning if you call this function in Step, End Step, or any event that happens after Begin Step, it will start ticking down on the next frame (which is probably what you want). But, if you call this function in Begin Step, you cannot predict if the timer will start ticking down on that frame or on the next. So don't do that if you care about precise timing.

It is valid to pass `0` into frames, which will execute your function as soon as Forgery iterates on the queue.

It is invalid to pass `"g"`, which will Explode the game.

Forgery will automatically clean up any of your functions that are in the queue when your mod is unloaded, so don't worry about that.
