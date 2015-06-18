## Significance
`key_compass_map` is the game code's identifier for an array of bytes, with each byte storing Boolean flags representing whether the boss key, dungeon map and compass have been collected in the temple corresponding to that byte element of the array.

## Syntax
* `zs $filepath -d (unsigned int)` -- Prints the current value from the file data at the specified array element offset, if said offset is between 0 and 9 inclusive.
* `zs $filepath -d (unsigned int) (uint8_t)` -- Interprets the extra string parameter as a string of binary digits (base two numbers only!) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended byte in MIPS (0 <= x <= 255).

## Example Inputs
```
zs $filepath -d 0 000 # Woodfall Temple with nothing
zs $filepath -d 0 111 # Woodfall Temple with map, compass and boss key
zs $filepath -d 1 011 # Snowhead Temple with compass and boss key
zs $filepath -d 2 100 # Great Bay Temple with map only
zs $filepath -d 3  10 # Stone Tower Temple with compass only
zs $filepath -d 3 11111000 # reserved/unused flags, Stone Tower Temple
zs $filepath -d 4 0 # reserved/unused dungeon
zs $filepath -d 9 111 # reserved/unused dungeon
```

## Notes

There is enough buffer space in the array for 10 elements, but there are only 4 temples in the game where the number of small keys Link has needs to be tracked.  Probably, the remaining 6 bytes mattered more in the SRAM for _The Legend of Zelda:  Ocarina of Time_, which had more temples and dungeons.

## Relevant Bits
file[0x00C0..0x00C9]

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