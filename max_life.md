## Significance
`max_life` is the game code's identifier for Link's life energy reservoir.

## Syntax
* `zs $filepath -L 0` -- Prints the current value from the file data.
* `zs $filepath -L 0 (int16_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a sign-extended halfword in MIPS (-32768 <= x <= +32767).

## Example Inputs
```
zs $filepath -L 0 0x030 # Have 3 heart containers (new game).
zs $filepath -L 0 0x140 # Have 20 heart containers.
zs $filepath -L 0 -0x8000 # Have -2048 heart containers.
zs $filepath -L 0 32767 # Have +2047.9375 containers.
```

## Notes

One health point in this game seems to be one-sixteenth of a heart, so 16 H.P. = 1 heart, or `max_life >> 4` heart containers.  Oddly enough, the number of double-defense hearts (set normally within the game to 20), the upgrade achieved through recovering all Stray Fairies of Great Bay Temple, can be directly controlled by configuring [[key_register]][9], which ideally should have just been the tenth dungeon counter for how many small keys Link has and not the strength of his health points.

## Relevant Bits
file[0x0034:0x0035]15..0

## Derived Cheat Codes

|   GameShark   |  ROM Version  |
| ------------- |:------------- |
|               | JAP (1.0)     |
|               | JAP (1.1)     |
|               | JAP (GC)      |
|               | USA (preview) |
|               | USA           |
|               | USA (GC)      |
|               | EUR (1.0)     |
|               | EUR (1.1)     |
|               | EUR (GC)      |
|               | EUR (debug)   |