## The `spellcards` Library
This libary is useful for working with spellcards, which are a NITG feature that allow different sections of the song to be marked. The spellcard markers show up in the NITG editor and on the scatterplot in Simply Love (NITGv3). *The functions in this library will only take effect in NITG!* This library can be accessed by using the following code:
```lua
local spellcards = xero.loadfile('lua/xero/helpers/spellcards.lua')
```
### `spellcards.add_spellcard`
Adds a spellcard with the specified data.
* `spellcards.add_spellcard(start_beat,length,name,difficulty,color)`
  * Adds a spellcard at the start beat for the specified length. The name of the spellcard is set to `name`. The difficulty of the spellcard is specified by `difficulty`. The color of the spellcard is specified by `color`, where `color` is a table of length 4. `color[1]` corresponds to red, `color[2]` corresponds to green, `color[3]` corresponds to blue, and `color[4]` corresponds to alpha. The entries in `color` are on a scale from `0.0` to `1.0`.