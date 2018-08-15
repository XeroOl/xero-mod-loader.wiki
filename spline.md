## The `spline` Library
The `spline` library is useful for using splines, a NITG-only feature that gives more control over the path that the arrows take. As this feature is NITG-only, the functions in this library will crash unless run in NITG. This library can be accessed by using the following code:
```lua
local spline = xero.loadfile('lua/xero/helpers/spline.lua')
```
### `spline.spline_tool`
This is a very powerful tool for making notedata-dependent splines. (nITG only)
* `spline.spline_tool(start_beat, length, splinefunction, speedmod, offsetwindow, maxsplinecount)`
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
spline.spline_tool(30,58,function(offset,note,beat,pn)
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