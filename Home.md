#  XeroOl's Mod Loader Wiki
This is the XeroOl's Mod Loader wiki.
XeroOl's Mod Loader is meant to be able to be used as a standalone mod table reader, or an add-on to an existing mod table reader.
## The `xero` Library
At beat 0, before `mods.lua` is loaded, the `xero` library becomes accessible globally. However, it is recommended to use it in `mods.lua` if possible.
### `xero.add_mod`
The `add_mod` function is used for adding mods/functions to the mod table. If you use it when `mods.lua` is initially executed, it will use less performance because the mods can be sorted. However, it can be used at any time after initialization.
* `add_mod(beat, myfunction)`
  * `myfunction(0)` will be called at the specified beat.
* `add_mod(start_beat, length, mystring)`
  * `mystring` will be applied as a mod via `GAMESTATE:ApplyGameCommand` during `start_beat <= currentbeat < start_beat + length`.
* `add_mod(start_beat, length, mystring, playernum)`
  * Same effect as `add_mod(start_beat, length, mystring)`, except any mods will only be applied to the specified player.
* `add_mod(start_beat, length, myfunction)`
  * `myfunction(x)` will be called on every frame that meets the condition `start_beat <= currentbeat < start_beat + length`, where `x` is the number of beats elapsed since `start_beat`. If `myfunction(x)` returns a string, then that string will be applied as a mod via `GAMESTATE:ApplyGameCommand`.
* `add_mod(start_beat, length, myfunction, playernum)`
  * Same effect as `add_mod(start_beat, length, myfunction)`, except any mods will only be applied to the specified player.
### `xero.loadfile`
This works a lot like lua's built in `dofile`, except where errors are caught and printed to the console/screen instead of crashing.
* `xero.loadfile(filename)`
### `xero.plr`
This one is not a function. `xero.plr` is a table. `xero.plr[1]` is Player 1, and `xero.plr[2]` is Player 2. If only one of the players is present, the other player is set to `nil`. Generally is useful for applying things (such as tweens) to players.
```lua
for pn, Player in pairs(xero.plr) do
   --stuff
end
```
### `xero.update_command`
This contains the main code that needs to be run every frame. The update command parses the mod table to apply the effects at the correct time. If you are using XeroOl's Mod Loader as a standalone, you don't need to use this at all, because it is already being called every frame. It can be called as `xero.update_command()` or `xero.update_command(true)`. Calling it with a value of `true` will tell the update command not to clear all mods every frame before adding currently active mods from the table.
## The `help` Library
Unlike the `xero` library, this library is not global. You can get access to it locally with the following code:
```lua
local help = xero.loadfile('lua/xero/helpers.lua')
```
It is recommended to only use this code in `mods.lua`.
### `help.interpolate`
This is useful for interpolating values.
* `help.interpolate(start_value, end_value, amount)`
  * When `amount` is at 0, `help.interpolate` will output `start_value`. When `amount` is at 1, `help.interpolate` will output `end_value`. At any value in-between, the output will be linearly interpolated.
### Ease functions
These are functions that help animate values if you don't want instant transitions. They can be used as arguments for `xero.ease`. They are short functions that create a unique animated look. As well as working as arguments in `xero.ease`, they also are convenient functions for doing other animations if you prefer composing existing functions over creating your own.
* `help.linear(x)`
  * This is a linear ease
* `help.cubic(x)`
  * This is a smooth looking ease
* `help.accelerate(x)`
  * This one speeds up until it hits the end
* `help.decelerate(x)`
  * This one slows down until it hits the end
* `help.push(x)`
  * This one reaches a peak at x=1/3, then returns to 0 at x=1
* `help.slam(x)`
  * This one reaches a peak at x=2/3, then returns to 0 at x=1
* `help.bounce(x)`
  * This one is a parabola that reaches a peak at x=1/2, then returns to 0 at x=1
* `help.bell(x)`
  * This one is a bell curve that reaches a peak at x=1/2, then returns to 0 at x=1
* `help.sleep(x)`
  * This one remains at 0 until x=1, where it instantly jumps to 1
* `help.half(x)`
  * This one remains at x=0 until x=1/2, where it instantly jumps to 1
* `help.jerk(x)`
  * Like `help.accelerate`, but more
* `help.jounce(x)`
  * Like `help.jerk`, but more
* `help.spike(x)`
  * This one reaches a sharp peak at x=1/2, then returns to 0 at x=1
* `help.tan(x)`
  * This one isn't recommended to use, but it kinda looks like a tan wave, but with smoothed edges
* `help.tan_accelerate(x)`
  * Again, don't use these
* `help.tan_decelerate(x)`
  * Just don't
* `help.inverse(x)`
  * Looks a lot like a 1/x graph, but rescaled so it is 0 at x=0, undefined at x=1/2, and 0 at x=1
### `help.ease`
Eases are for making smooth transitions between values. Sometimes, you want something to move smoothly. Using `help.ease`, you can easily make something move smoothly. It works by changing the percentage a mod is applied at every frame. You can use any of the eases described above, any eases you make yourself, and most eases from other templates.
* `help.ease(start_beat, length, myease , startpercent, endpercent, mod, [playernum])`
  * At the `start_beat`, the mod will transition smoothly from `startpercent` to `endpercent` according to `myease`. You can put an optional player number to apply the mod to a specific player.
* `help.ease(start_beat, length, sustainlength, myease , startpercent, endpercent, mod, [playernum])`
  * Works just as before, but where the mod stays at `endpercent` for `sustainlength` after the transition is finished. 
* `help.ease(start_beat, length, myease, {{startpercent1, endpercent1, mod1}, {startpercent2, endpercent2, mod2}, ... }, [playernum])`
  * If you want more than one mod to be eased at the same time, then you can pass in a table in this format.
* `help.ease(start_beat, length, sustainlength, myease , {{startpercent1, endpercent1, mod1}, {startpercent2, endpercent2, mod2}, ... }, [playernum])`
  * The table format also works with a sustainlength
### Advanced Ease Functions and Ease Builders
So these are still a work in progress and are not very useful as of now, but in the future, I'm considering having ways to combine eases together.
### `help.for_each_plr`
This is designed to be used when you want to add something that affects both players (ie tweens) to the mod table. It pretty much is a shortcut for `for i,v in pairs(xero.plr) do --[[stuff]] end`.
### `help.for_each_note`
This is designed to be a wrapper around nITG's `PushNoteData`, and will only work in nITG.
Here is how you use it:
```lua
help.for_each_note(start_beat,length,function(beat,column,notetype,length,pn)
   -- beat is the beat of the note
   -- column is 0-3 based on the column of the note
   -- notetype is the type of the note, same as in chart2lua
   -- length is the length of a note if it's a hold
   -- pn is the player number
end)
```
It is meant for making it easy to add mods that are dependant on notedata. Remember to pass `pn` to any `xero.add_mod` calls you make.
### `help.spline_tool`
This is a very powerful tool for making notedata-dependent splines. (nITG only)
* `help.spline_tool(start_beat, length, splinefunction, speedmod, offsetwindow, maxsplinecount)`
  * `start_beat` is the beat that the given spline effect begins.
  * `length` is the number of beats the effect will be on.
  * `splinefunction` is the function you provide to implement the splines. It will be called as `splinefunction(offset, note, curbeat, pn)`. It is expected to return a table with the values to be splined.
    * `offset` is the current offset of a given note, which is basically how many "beats" it is from the receptor, scaled by speed mod.
    * `note` is the notedata of the note. If the tool is trying to place a receptor, the note type will be `-1`.
    * `curbeat` is the current beat of the song.
    * `pn` is the player that the given note belongs to, either 1 or 2.
  * `speedmod` is an argument where you specify the current xmod value that the game will be running at. If the mod table has a `3x` in it, set `speedmod` to `3`. The default value of this is `1` if it is left nil.
  * `offsetwindow` is the window around an arrow that will be used to hold the arrow in place. If this number is too low, arrow positions may be inprecise, and may cause the arrow to shake. If this number is too high, splines might not apply properly. The correct value for this may vary depending on the speedmod and on the BPM of the song. The default value of this is 20 if it is left nil.
  *  `maxsplinecount` is the number of splines per property that will be applied before the table stops. If it is too low, splines may not apply properly, and if it is too high, you may see a performance drop. The default value is 38 if it is left nil. nITG doesn't support anything above 40. If you have performance issues, try lowering this value.


`splinefunction` is expected to return a table that looks something like this: `{X = <value>, Y = <value>}`. You don't need to only use `X` and `Y`; any spline-able property will be accepted.

Here's an example use:
```lua
xero.add_mod(30,58,'*9999 stealthpastreceptors, *9999 -100 drawsizeback, *9999 50 reverse')
help.spline_tool(30,58,function(offset,note,beat,pn)
   return {
      X=math.sin(note[1])*100,
      Y=math.cos(note[1])*100,
      Stealth=offset-600,
   }
end,3,30)
```
Make sure your `splinefunction` always has the same keys set in the tables it can return, or the code may crash.

Some tips to be aware of:
* Turning on `50 flip` or `50 reverse` can be helpful depending on how you want to control the arrows.
* If you set the position of the note solely based on notedata (like in the example), you'll get a driven-drop effect, because the notedata doesn't change over time.
* You don't have to only use a formula. if-else chains and stuff will work inside your `splinefunction`.