## Significance
`key_register` is the game code's identifier for an array of bytes, with each byte storing integers representing how many small keys Link has in the temple corresponding to that byte element of the array.

## Syntax
* `zs $filepath -k (unsigned int)` -- Prints the current value from the file data at the specified array element offset, if said offset is between 0 and 9 inclusive.
* `zs $filepath -k (unsigned int) (uint8_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a sign-extended byte in MIPS (-128 <= x <= +127).

## Example Inputs
```
zs $filepath -k 0  99 # Woodfall Temple with 99 small keys
zs $filepath -k 1   1 # Snowhead Temple with 1 small key
zs $filepath -k 2 100 # Great Bay Temple with 100 small keys (doesn't look pretty)
zs $filepath -k 3  -1 # Stone Tower Temple, broken small key counter
zs $filepath -k 9 20 # have 20 double-defense heart containers
```

## Notes

There is enough buffer space in the array for 10 elements, but there are only 4 temples in the game where the number of small keys Link has needs to be tracked.  Probably, the remaining 6 bytes mattered more in the SRAM for _The Legend of Zelda:  Ocarina of Time_, which had more temples and dungeons.

For some odd reason, `key_register[9]` is actually a counter of how many of Link's heart containers are double-defense.  When returning all of the lost stray fairies from Great Bay Temple, the Great Fairy of Strength causes all damage done to Link's health to be halved.  (No matter how many heart containers Link currently has, `key_register[9]` is always set to 20.)  The conclusion that data this important would be part of the Small Key counter array seems counter-intuitive, but the evidence is there in the debug ROM's sectional tracing of the byte stream.

## Relevant Bits
file[0x00CA..0x00D3]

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