# Translations

Nubby's Number Factory has its own translation system. The vanilla game function `scr_Text(key, ...)` takes in a **translation key** and returns its corresponding text in the current language. It also takes in parameters for [placeholders](https://github.com/skirlez/nubbys-forgery/wiki/_new#placeholders)).

In `mod.json`, `custom.forgery.translations_path` defines your **translations folder**. In it, you can include `.csv` files to extend this system.

In every `.csv` file, each line is formatted like so:
```
"key","string"
```
On the left is the translation key, and on the right is the string the key resolves to.

For example: A few select lines from the [example mod](https://github.com/skirlez/nubbys-forgery-example-mod/tree/main/base/mod/trans)'s `en.csv`:
```
"example_mod:example_item_name","Jump Spring"
"example_mod:example_item_desc","[#ffffff]{a}*Gives Nubby upwards velocity."

"example_mod:24Popped","[#ffd500]24 pegs popped [spr_ITArrow,0]"

"example_mod:example_perk_desc","[#e6ffe6]{a}*Force-triggers the item in the FOCUS slot, twice.{a}*On trigger, FOCUS moves one slot to the right.{a}*Rests on [#ffb3ff]SLOT #7[#e6ffe6], and wraps around to [#ffb3ff]SLOT #1[#e6ffe6]. {a}(FOCUS slot: #{b})"
```

(Good practice: The key that you add should be prefixed with your mod's string ID, as shown above, to avoid conflicts with other mods)

Below is a table for each language the game supports, and the filename you need to support it:

|Language|Filename|
|-|-|
|English|`en.csv`|
|Brazilian Portuguese|`pt-BR.csv`|
|Danish|`da.csv`|
|Italian|`it.csv`|
|Catalan|`ca.csv`|
|Slovakian|`sk.csv`|
|Ukrainian|`uk.csv`|
|Portuguese|`pt.csv`|
|French|`fr.csv`|
|Polish|`pl.csv`|

Of course, you don't have to support every language. If you don't support a language, or if you only partially support a language, Forgery will bring any missing keys from the English translation file.

## Special character sequences

### Scribble
Nubby's Number Factory uses [Scribble](https://www.jujuadams.com/Scribble/#/latest/) for text rendering.

This means you can utlilize its powerful [in-line commands](https://www.jujuadams.com/Scribble/#/latest/text-formatting) feature.
Nubby mainly uses two (but you can use any from the page linked):

- `[#ffffff]` sets the color of the text after it. In this case, the text is set to white (the color is in hex format).
For example: All item descriptions start with [#ffffff] so their text is white.

- `[sprite_name,image_index]` draws a sprite at a certain index. 
For example: `[spr_ITArrow,0]` draws the arrow sprite that every item/perk trigger has.


### Placeholders
Not to be confused with Scribble's commands, the game also has some of its own special character sequence for placeholders:

`{a}`, `{b}`, `{c}` and so on, are placeholders, and are determined via code.

A pattern you may notice in `NNF_Full_LocalizationEN.csv` is that item descriptions use `{a}` for newlines. This is because the game indeed uses this placeholder to pass a newline character (`\n`) to `{a}`, and Forgery replicates this pattern. Generally:
- Translation keys for names are given no parameters (`display_name`)
- Translation keys for description are passed `\n` as `{a}` (`description`)

You can work around this behavior. In fact, the example mod does it to pass a `{b}` parameter to a perk's description (view code [here](https://github.com/skirlez/nubbys-forgery-example-mod/blob/main/base/mod/perks/example_perk.meow)).

## Fallback
If you don't want to bother with translations... You don't have to! If the game can't find a key, as a fallback measure it resolves the key to the key itself.

What this means is that if you just type in text instead of a translation key, the text is what will be shown. Scribble's in-line commands will work as well (but not placeholders, since they are unrelated to Scribble)