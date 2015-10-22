## Significance
`opening_flag` is the game code's identifier for whether the opening scene has played yet.

## Syntax
* `zs $filepath -C` -- Prints the current value from the file data.
* `zs $filepath -C (int8_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a sign-extended byte in MIPS (-128 <= x <= +127).

## Tested Inputs

| in |               effect              
| --:| ----------------------------------
|  0 | Start from prologue in the forest.
| +1 | Start from South Clock Town.
| -1 | Start from South Clock Town.

## Notes

At some point from the beginning of a new file, the ROM sets `opening_flag = 0x01` to mark that Link has already gone through the opening prologue, the involuntary transformation to Deku Link and the time-consuming meeting with the Happy Mask Man in Clock Tower.  This effectively means that future loads of the game save will start at the Dawn of the First Day in Clock Town and not the opening forest scene.

Evidently, the value read logic is the same as the Boolean logic in C:  A zero value signifies "false" (`opening_flag == 0`) while any nonzero value signifies "true".

## Relevant Bits
file[0x0005]7..0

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