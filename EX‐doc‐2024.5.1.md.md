# EX Lib Documentation
Documentation for version **2024.5.1**.

EX Lib implements extra Integer, String, and Array functions.


# IntegerEX
## `IntegerEX.randBetween(min, max)` [function]
Generate a **random number** between **minimum** and **maximum** value.

`min` / `max` [int]
> Lower / upper limit of generated number

*Example:* `IntegerEX.randBetween(1, 5)` would return a number between `1` and `5`.

# StringEX
## `StringEX.missingLength(str, amount)` [function]
Find the difference in **input string's length** and **inputted int**.

`str` [string]
> String to get the length of

`amount` [int]
> Target length to compare

*Example:* `StringEX.missingLength("test string", 4)` would return `7`, since `"test string"` is 11 characters long.

# ArrayEX
## `ArrayEX.firstOpenSlot(arr)` [function]
Find the first **index in array** that is `undefined`.

`arr` [array]
> Array to check

*Example:*
`ArrayEX.firstOpenSlot([0, 1, undefined, 3, undefined])` would return `2`, since slot 2 is the first undefined.

#
EX Lib by [lemocha](https://lemocha7.github.io)
2024