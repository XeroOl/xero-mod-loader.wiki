## The `ease` Library
The `ease` library is for making eased mods. This library can be accessed by using the following code:
```lua
local ease = xero.loadfile('lua/xero/helpers/ease.lua')
```
### `ease.interpolate`
This is useful for interpolating values.
* `ease.interpolate(start_value, end_value, amount)`
  * When `amount` is at 0, `ease.interpolate` will output `start_value`. When `amount` is at 1, `help.interpolate` will output `end_value`. At any value in-between, the output will be linearly interpolated.
### `ease.ease`
Eases are for making smooth transitions between values. Sometimes, you want something to move smoothly. Using `ease.ease`, you can easily make something move smoothly. It works by changing the percentage a mod is applied at every frame. You can use any of the eases described above, any eases you make yourself, and most eases from other templates.
* `ease.ease(start_beat, length, myease , startpercent, endpercent, mod, [playernum])`
  * At the `start_beat`, the mod will transition smoothly from `startpercent` to `endpercent` according to `myease`. You can put an optional player number to apply the mod to a specific player.
* `ease.ease(start_beat, length, sustainlength, myease , startpercent, endpercent, mod, [playernum])`
  * Works just as before, but where the mod stays at `endpercent` for `sustainlength` after the transition is finished. 
* `ease.ease(start_beat, length, myease, {{startpercent1, endpercent1, mod1}, {startpercent2, endpercent2, mod2}, ... }, [playernum])`
  * If you want more than one mod to be eased at the same time, then you can pass in a table in this format.
* `ease.ease(start_beat, length, sustainlength, myease , {{startpercent1, endpercent1, mod1}, {startpercent2, endpercent2, mod2}, ... }, [playernum])`
  * The table format also works with a sustainlength

Here are some examples you can try out:
* `ease.ease(1,1,ease.cubic,0,360,'rotationz')`
* `ease.ease(1,1,1,ease.cubic,0,360,'rotationz')`
* `ease.ease(1,1,ease.cubic,{{0,360,'rotationz'},{628,0,'confusionoffset'}})`
* `ease.ease(1,1,1,ease.cubic,{{0,360,'rotationz'},{628,0,'confusionoffset'}})`
### Ease functions
These are functions that help animate values if you don't want instant transitions. They can be used as arguments for `ease.ease`. They are short functions that create a unique animated look. As well as working as arguments in `ease.ease`, they also are convenient functions for doing other animations if you prefer composing existing functions over creating your own.
* `ease.linear(x)`
  * This is a linear ease
* `ease.cubic(x)`
  * This is a smooth looking ease
* `ease.accelerate(x)`
  * This one speeds up until it hits the end
* `ease.decelerate(x)`
  * This one slows down until it hits the end
* `ease.push(x)`
  * This one reaches a peak at x=1/3, then returns to 0 at x=1
* `ease.slam(x)`
  * This one reaches a peak at x=2/3, then returns to 0 at x=1
* `ease.bounce(x)`
  * This one is a parabola that reaches a peak at x=1/2, then returns to 0 at x=1
* `ease.bell(x)`
  * This one is a bell curve that reaches a peak at x=1/2, then returns to 0 at x=1
* `ease.sleep(x)`
  * This one remains at 0 until x=1, where it instantly jumps to 1
* `ease.half(x)`
  * This one remains at x=0 until x=1/2, where it instantly jumps to 1
* `ease.jerk(x)`
  * Like `ease.accelerate`, but more
* `ease.jounce(x)`
  * Like `ease.jerk`, but more
* `ease.spike(x)`
  * This one reaches a sharp peak at x=1/2, then returns to 0 at x=1
* `ease.tan(x)`
  * This one isn't recommended to use, but it kinda looks like a tan wave, but with smoothed edges
* `ease.tan_accelerate(x)`
  * Again, don't use these
* `ease.tan_decelerate(x)`
  * Just don't
* `ease.inverse(x)`
  * Looks a lot like a 1/x graph, but rescaled so it is 0 at x=0, undefined at x=1/2, and 0 at x=1
