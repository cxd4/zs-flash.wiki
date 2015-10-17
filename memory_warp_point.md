## Significance
`memory_warp_point` is the game code's identifier for the 16 binary flags, which store the activation status of each owl statue (whether Link's sword has struck it).

## Syntax
* `zs $filepath -o` -- Prints the current value from the file data.
* `zs $filepath -o (uint16_t)` -- Interprets the extra string parameter as a string of binary digits (a number in base two only!) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended halfword in MIPS (0x0000 <= x <= 0xFFFF).

## Example Inputs

|   digital mask   |   location of owl statue   |
| ---------------- | -------------------------- |
|`0000000000000001`| `68B0` Great Bay Coast     |
|`0000000000000010`| `6A60` Zora Cape           |
|`0000000000000100`| `B230` Snowhead            |
|`0000000000001000`| `9A80` Mountain Village    |
|`0000000000010000`| `D890` South Clock Town    |
|`0000000000100000`| `3E40` Milk Road           |
|`0000000001000000`| `8640` Woodfall            |
|`0000000010000000`| `84A0` Southern Swamp      |
|`0000000100000000`| `2040` Ikana Canyon        |
|`0000001000000000`| `AA30` Stone Tower Temple  |
|`1000000000000000`| (secret Clock Town glitch) |
|`0000001111111111`| all reachable owl statues  |
|`0111110000000000`| unused or undiscovered     |

## Notes

Owl statues are all left unactivated in the debugging save data linked statically to the game.  Executing the command `zs $FLASH_LOCATION -o 1111111111` is sufficient for enabling all 10 of the known owl statues Link can warp to via the Song of Soaring.  (Hexadecimals do not work simply because of the limitations of `strtoul()` in the standard library.)

It is unclear why, but the final and most-significant bit corresponds to the owl statue which has become part of a popular series of glitches with the game--exploited from within West Clock Town and progressing towards the owl statue seen from that angle in South Clock Town.

The reason why this is strange is because all of the binary flags in between this bit and the set of all bits corresponding to known, normal owl statues all have a reserved or unknown purpose.  It's almost as if the developers purposely skipped over all of those bits and intentionally made the final bit correspond to a separate owl statue from the usable one in South Clock Town, as in the case of some poorly delivered easter egg.

## Relevant Bits
file[0x0046:0x0047]15..0

## Derived Cheat Codes

Enable all standard owl statues (not including the Clock Town glitch).

|   GameShark   |  ROM Version  |
| ------------- |:------------- |
| 811EF4A6 03FF | JAP (1.0)     |
| 811EF756 03FF | JAP (1.1)     |
| 811ED876 03FF | JAP (GC)      |
| 811EEEC6 03FF | USA (preview) |
| 811EF6B6 03FF | USA           |
| 811ED876 03FF | USA (GC)      |
| 811E6B96 03FF | EUR (1.0)     |
| 811E6F36 03FF | EUR (1.1)     |
| 811E54C6 03FF | EUR (GC)      |
| 8123F7D6 03FF | EUR (debug)   |