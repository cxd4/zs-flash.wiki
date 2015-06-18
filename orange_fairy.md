## Significance
`orange_fairy` is the game code's identifier for an array of bytes, with each byte storing integers representing how many stray fairies Link has collected in the temple corresponding to that byte element of the array.

## Syntax
* `zs $filepath -f (unsigned int)` -- Prints the current value from the file data at the specified array element offset, if said offset is between 0 and 9 inclusive.
* `zs $filepath -f (unsigned int) (uint8_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended byte in MIPS (0 <= x <= 255).

## Example Inputs
```
zs $filepath -f 0 15 # 15 stray fairies from Woodfall Temple
zs $filepath -f 1 15 # 15 stray fairies from Snowhead Temple
zs $filepath -f 2 15 # 15 stray fairies from Great Bay Temple
zs $filepath -f 3  0 # no stray fairies from Stone Tower Temple
```

## Notes

There is enough buffer space in the array for 10 elements, but there are only 4 temples in the game where the number of stray fairies Link has needs to be tracked.  Probably, the remaining 6 bytes mattered more in the SRAM for _The Legend of Zelda:  Ocarina of Time_, which had more temples and dungeons.

It has not yet been concluded whether these are really unsigned bytes or sign-extended bytes, but there is a clear maximum of 15 collectable stray fairies per temple in either case.

## Relevant Bits
file[0x00D4..0x00DD]

## Derived Cheat Codes

|          GameShark          |  ROM Version  |
| --------------------------- |:------------- |
|                             | JAP (1.0)     |
|                             | JAP (1.1)     |
|                             | JAP (GC)      |
|                             | USA (preview) |
| 811EF73A 0101 811EF73C 0101 | USA           |
|                             | USA (GC)      |
|                             | EUR (1.0)     |
|                             | EUR (1.1)     |
|                             | EUR (GC)      |
|                             | EUR (debug)   |