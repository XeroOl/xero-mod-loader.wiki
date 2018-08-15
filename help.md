## The `help` Library
The `help` library is for helpful functions that don't fit into other libraries. This library can be accessed by using the following code:
```lua
local help = xero.loadfile('lua/xero/helpers/helpers.lua')
```
### `help.interpolate`
This is useful for interpolating values.
* `help.interpolate(start_value, end_value, amount)`
  * When `amount` is at 0, `help.interpolate` will output `start_value`. When `amount` is at 1, `help.interpolate` will output `end_value`. At any value in-between, the output will be linearly interpolated.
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
### `help.reverse`
This is for doing column specific reverses in OpenITG. OpenITG does not support column specific reverse, but you can get the same effect with a combination of reverse, alternate, cross, and split. This function returns a mod string that instantly sets reverse, alternate, cross, and split to the correct values to match the inputs.
* `help.reverse(col0, col1, col2, col3)`
  * This returns a string to set the columns to that amount