# Configuration file guide

The configuration contains two types of entries: "key" entries which specify the behavior of one key or a group of key, and "effect blocks" which define a particular lighting effect that can be referenced by "key" entries.

Lines prefixed with `#` and blank lines are ignored.

### Key Entries

```
<keycodes> <mode> <mode options>
```

* `<keycodes>` is a comma-separated list of decimal keycodes identifying the keys to apply the desired parameters to.
	* You can find the keycode of a key using the `xev` utility (part of `xorg-xev` in Archlinux, `x11-utils` in Ubuntu) : launch `xev` from the terminal, press the desired key and look for "keycode" in the `KeyPress` event.
	* You can specify a range of keycodes, example : `15-23`
	* There are a few built-in aliases you can use in lieu of keycodes :
		* `all` : the whole keyboard
		* `f_row`: F1-F12 row
		* `arrows` : directional arrows
		* `numrow` : numerical row (above letters), including symbols
		* `numpad` : numerical pad, including symbols, numlock, Enter
		* `characters` : letters+characters except numrow
	* The Function key (Fn) does not have a keycode, so it is identified by the special alias `fn`.
	* You can mix keycodes, keycode ranges and aliases. Example : `45,arrows,79-82,fn,18`

* `<mode>` : RGB mode for the selected keys:
    * Available Modes:
        * `steady <color>`: Fixed color mode.
        * `effect <name>`: User-defined effect. See 'effect blocks' below for instructions on how to define a new effect.
        * `reactive <start color> <press color> <duration>`: Reactive mode; the color will change when you press the key and revert to normal after `duration` ms.
* `<mode options>` :
    * `steady`: The desired color in HTML notation. Example : `00ff00` (green).
    * `effect`: The identifier of an assigned effect block. Example: `effect1`.
    * `reactive`: The desired starting & target colors in HTML notation, followed by the duration of the effect (in ms). Example: `ff0000 0000ff 250`(Red to Blue with a 250ms duration.)


If the same key is configured differently by multiple lines, the lowest line takes priority.

### Effect Blocks

Effects are defined by specifying a start color and then a succession of intermediate patterns (either `trans` or `wave`). 

```
effect <effectname>
    start <startcolor>

    # Then a sequence of lines with any of the two following formats
    trans <color> <duration>
    wave <origin x> <origin y> <axis> <wavelength> <direction>

end
```

* `<effectname>` : A short identifying name for an effect. This name is used to associate effects with keys.
* `start <startcolor>` : Indicates what the starting color of the effect will be, before any transitions take place.
* `trans <color> <duration>` : Defines a transition.
    * A transition is a shift between two color states. Transitions are loaded in the order they are defined. 
    * Up to 16 transitions can be registered to a single effect.
    * Transitions operate in a 'loop' - they will repeat in the defined order indefinitely.
    * When the animation ends, the color immediately changes back to the starting color before looping again. This creates an effect I call a "seam". A good way of avoiding the seam is to create a transition
    that returns to the starting color.
    * The combined duration of all transitions in the loop cannot be greater then 65535 milliseconds. The MSI Control Center
    only supports up to a 30 second duration, so that is a good rule of thumb to go by.
        * `color` : The desired color in HTML notation. Example : 00ff00
        * `duration` : The duration of this transition, in milliseconds. 
* `wave <origin x> <origin y> <axis> <wavelength> <direction>`: Activates the 'wave' effect.
    * The wave effect will ONLY play across keys that share the same effect.
    * The seam is exceptionally visible when Wave Mode is being used.
        * `<origin x>, <origin y>`: Defines the starting point of the wave effect on the keyboard, in percentage form - 0-100 (0, 0 is the upper left corner of the keyboard.)
        * `<axis>`: Defines which axes that the wave will radiate on. (Supported: `x`, `y`, `xy`)
        * `<wavelength>`: Defines the length of each wave pulse. (0-100, percentage)
        * `<direction>`: Defines whether the wave will go inwards or outwards. (Supported: `in`, `out`)

## Examples

All keys white except yellow arrows and orange "Fn" key.
```
all steady ffffff
arrows steady ffff00
fn steady ffc800
```

Only WASD keys (for US layout) lit up in red.
```
25,38,39,40 steady ff0000
```

Reactive keys that start red, and change to blue for 250ms when the key is pressed.
```
25,38,39,40 reactive ff0000 0000ff 250
```

Defines an effect called `shift1` that transitions from red, to green, to blue over approximately 15 seconds. The final transition is given an extra 1.5 seconds to make the transition from blue back to red smoother (hiding the 'seam').
```
effect shift1
	start ff0000
	trans 00ff00 500
	trans 0000ff 500
	trans ff0000 750
end
```
An effect that uses wave mode. Starts blue, and creates three short waves that flow outward from the center in different colors.
```
effect threewave
	start 0000ff
	trans 000000 200
	trans 00ff00 150
	trans 000000 200
	trans ff0000 150
	trans 000000 250
	wave 40 60 xy 5 out
end
```

An iteration of the first effect, only the arrow and function keys use the `shift1` effect.
```
all steady ffffff
arrows steady shift1
fn steady shift1
```

A simple, keyboard-wide effect that uses the 'threewave' effect.
```
all effect threewave
```

See https://github.com/Askannz/msi-perkeyrgb/tree/master/examples for some additional examples.