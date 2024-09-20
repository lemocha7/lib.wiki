
# simKey Documentation
Documentation for version **2024-1-4**.

simKey is a JavaScript library used to poll multiple inputs with multiple mappings at once, with easy controller support included.


# File Format

simKey files should be in **JSON** format. Here is an example file:

```javascript
{
	"type":"simKey",
	"name":"projectName",

	"key":
	{
		"menu"
		{
			"up": [], "down": [], "left": [], "right": [],
			"enter": ["Enter", " ", "_B0"],
			"back": ["Backspace", "Escape", "_B1"],

			"_sim_buttons": ["arrow->[axis]", "WASD->[axis]", "dpad->[axis]"],
			"_sim_stick": ["_A0_.3->[axis]", "_A1_.3->[axis]"],
		}
	}
}
```


# simKey's Input Structure

simKey's inputs are categorized into **categories**, which hold **inputs**, which are activated by **key bindings**.


## Categories
```javascript
"key":
{
	"game": { ... },
	"menu": { ... },
	"pause": { ... }
}
```

Each category holds a list of inputs, each triggered by a list of keys (or controller buttons). Mapping the same key to different inputs is also allowed.

Categories should only be created if they have different inputs from each other. *For example*: a game only uses inputs for **A**, **B**, **4 directions**, and **pausing**. Such game would use these **4 direction inputs** for both gameplay *and* the menu. Creating a **game** and **menu** category would be both *redundant* and *bog down performance*, so they should be combined into an **input** category in such case.

```javascript
"input":
{
	"up": ["ArrowUp", "_B12"],
	"down": ["ArrowDown", "_B13"],
	"left": ["ArrowLeft", "_B14"],
	"right": ["ArrowRight", "_B15"],
	"a": ["z", "_B0"],
	"b": ["x", "_B1"],
	"pause": ["Enter", "_B8", "_B9"]
}
```

## Key Bindings

Key bindings go off of JS `event.key` bindings in the `KeyboardEvent`. Go to [W3Schools' Keyboard Key Helper](https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_event_key_key) to help.


```javascript
"key":
{
	"menu":
	{
		"up": ["ArrowUp", "w"],
		"down": ["ArrowDown", "s"],
		"left": ["ArrowLeft", "a"],
		"right": ["ArrowRight", "d"],
		"enter": ["Enter", " "],
		"back": ["Backspace", "Escape"]
	}
}
```

## Shorthand Mappings
```javascript
"_sim_buttons":
   ["face->hit",
	"arrow->[axis]",
	"WASD->[axis]",
	"dpad->[axis]"]
```

The line before the arrow is a container containing multiple inputs, and the line after the arrow is the destination, or what inputs categories they go to.

		dpad: ["_B12", "_B14", "_B13", "_B15"],
		shoulder: ["_B4", "_B5"],
		trigger: ["_B6", "_B7"],
		shoulder_trigger: ["_B4", "_B5", "_B6", "_B7"]

### Containers (before arrow)
|Shorthand|Description|Keys|
|--|--|--|
|`WASD`|WASD direction keys|`W`, `A`, `S`, `D`|
|`arrow`|Arrow keys|`ArrowUp`,`ArrowLeft`, `ArrowDown`, `ArrowRight`|
|`face`|Gamepad face buttons (A, B, X, Y)|`_B0`, `_B1`, `_B2`, `_B3`|


### Destination (after arrow)
*For example:* `face->hit` would place `_B0`, `_B1`, `_B2`, and `_B3` into the `hit` input category.

Inputs can also point into special category groups
|Shorthand|Categories|
|--|--|
|`[axis]`|`left`, `right`, `up`, `down`|


*For example:* `arrow->[axis]` would place



## Gamepad
### Button Inputs
Gamepad buttons are prefixed with `_B`, followed by the button's ID. *For example:* `_B0` would be the **A** button. Button IDs go off of JavaScript's own button IDs. **Here's a table showing what each button ID corresponds to.**

|ID|Button|
|--|--|
|0 |A / X|
|1 |B / O|
|2 |?|
|3 |?|
|4 |?|
|5 |?|
|6 |?|
|7 |?|
|8 |Start|
|9 |Select|
|10|?|
|11|?|
|12|D-Pad Up|
|13|D-Pad Down|
|14|D-Pad Left|
|15|D-Pad Right|



```javascript
"key":
{
	"menu":
	{
		"up": ["_B12"],
		"down": ["_B13"],
		"left": ["_B14"],
		"right": ["_B15"]
		"enter": ["_B0"],
		"back": ["_B1"],
		"pause": ["_B8", "_B9"]
	}
}
```
Example: **buttons 0 / 1** are the **A / B** buttons on a controller, **buttons 12 - 15** are the **d-pad** buttons, and **buttons 8 / 9** are the **start / select** buttons.

### Stick Inputs
```javascript
"_sim_stick": ["_A0_.3->[axis]", "_A1_.3->[axis]"]
```
Gamepad joystick inputs can map stick directions to multiple inputs or have a stick do a single input regardless of direction. They use **Shorthand Mappings** for inputs, as described in its section.

Gamepad analog stick inputs are prefixed with `_A`, followed by the analog stick ID. **0** is the **left joystick**, **1** is the **right joystick**, and further numbers are additional ones present on specialty controllers(?).

[...]
[second underscore is the **input deadzone** (how far the stick needs to be pressed in order to register an input). **1** requires the joystick to be fully pressed to the edge, while **0** responds to even the smallest inputs. **(is it the other way around?)**]
1 (max) -- 0.5 (halfway) -- 0 (min)

simKey's inputs are **strictly on/off, no values in between**. As such, it might be useful to use multiple stick inputs responding to different deadzone values.


# Library Documentation
Library source code can be found at [github link].

## `simKey.setup(jsonInput)` [function]
Parses the inputted setup JSON

`jsonInput` [string]
> Setup JSON file as a string


***
## `simKey.active` [object]
JavaScript object storing booleans of which inputs currently have a key mapping activating them.

```javascript
{
	menu:
	{
		up: true,
		down: false,
		left: false,
		right: true
	}
}
```
Example: both the **up** and **right** inputs are currently active in the **menu** category


***
## `simKey.used` [object]
JavaScript object storing a boolean for each input, which is reset to false on each input press/depress.

```javascript
{
	menu:
	{
		up: true,
		down: false,
		left: false,
		right: false
	}
}
```
Example: the **up** input has been set to used by code. Any of the 3 inputs *could* be active without triggering the **used** property. It all depends how the user implements it.


***
## `simKey.ctrl`, `simKey.alt`, `simKey.shift`, `simKey.space` [booleans]
Boolean for whether the **control**, **alt**, **shift**, and **space** keys are currently pressed on the keyboard.


***
## `simKey.mapActive` [object]
Holds a boolean to set if each object is polled for inputs.

```javascript
{
	game: true,
	menu: false,
	pause: false
}
```
Example: only inputs under the **game** category are currently run and triggered. A game could use this to disable the game category and enable the menu category once the menu is open. Note: categories should only be made if they have different inputs than another.

# Documentation - Internal Properties
## `simKey.map` [object]
Object storing the inputted key binding structure. **Used for internal use**.

## `simKey.mapGamepad` [object]
Object storing the gamepad binding structure. **Used for internal use**.

```javascript
{
	0:[["game","hit"], ["menu","enter"]],
	1:[["game","hit"], ["menu","back"]],
	2:[["game","hit"]],
	3:[["game","hit"]],

	8:[["game","pause"]],
	9:[["game","pause"]],

	12:[["menu","up"]],
	13:[["menu","down"]],
	14:[["menu","left"]],
	15:[["menu","right"]],

	-1:[
		["menu","up",0.3,"u"],
		["menu","left",0.3,"l"],
		["menu","down",0.3,"d"],
		["menu","right",0.3,"r"]]
}
```
simKey stores input bindings under each individual button *instead* of storing input bindings under each input type like key inputs do it.

#
simKey by [lemocha](https://lemocha7.github.io)
2023 - 2024