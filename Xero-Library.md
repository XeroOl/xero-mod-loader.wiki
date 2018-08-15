## The `xero` Library
`xero` is a global library which contains the core functionality of Xero's Mod Loader.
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