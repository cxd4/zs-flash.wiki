## Significance
`register_item` is the game code's identifier for Link's current sword and shield.

## Syntax
* `zs $filepath -e (unsigned int)` -- Prints the current value from the file data.
* `zs $filepath -e (unsigned int) (uint8_t)` -- Interprets the extra string parameter as an unsigned hexadecimal and stores the resulting integer to the relevant bits as dictated by the preceding memory offset (0 <= x <= 15), if said integer falls within the range of values representable by a zero-extended byte in MIPS (0x00 <= x <= 0xFF).

## Example Inputs
```shell
zs $FILEPATH -e 3 39 # maps Bunny Hood to C-right
zs $FILEPATH -e 3 0x39 # same as above
zs $FILEPATH -e 0 49 # maps Giant's Mask to B button
zs $FILEPATH -e 1 4F # maps Gilded Sword to C-left
```

Remember that many of these source byte values will only work assuming a modern release of the ROM as opposed to the older beta system of enumerating the object IDs as in the pre-GC Japanese releases.  See the tables at the [[item_register]] page for details.

## Notes

The inventory item ID numbers are the same as specified in the notes for the [[item_register]] data field--0x00 for the Ocarina of Time, 0x01 for the Hero's Bow, 0x02 for Fire Arrows, and so on.

The offset, an `unsigned int` between 0x0 to 0xF, is which C- or B-button action icon the equipment assignment corresponds to.  There are three C-button icons and one B-button icon, but there are also four transformations of Link's which are accounted for, resulting in 16 meaningful offsets.

| offset | corresponds to
| ------:| --------------
|      0 | B-button icon
|      1 | C-left
|      2 | C-down
|      3 | C-right
|      4 | to do...
|      5 |
|      6 |
|      7 |
|      8 |
|      9 |
|      A |
|      B |
|      C | B-button (Deku flight?)
|      D |
|      E |
|      F | ... to do

Most of the offsets into the vector have no confirmed purpose (yet?).

## Relevant Bits
file[0x004C:0x005B]127..0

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