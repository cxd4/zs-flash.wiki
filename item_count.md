## Significance
`item_count` is the game code's identifier for Link's inventory registry per item.

## Syntax
* `zs $filepath -i (unsigned int)` -- Prints the current value from the file data at the specified array offset, if said offset is between 0 and 23 inclusive.
* `zs $filepath -i (unsigned int) (int8_t)` -- Interprets the extra string parameter as a signed decimal integer and stores the result to the relevant bits, if said integer falls within the range of values representable by a sign-extended byte in MIPS (-128 <= x <= +127).

## Example Inputs

|  command  |         effect         |
| --------- | ---------------------- |
| -i 1 20   | 20 arrows              |
| -i 6 10   | 10 bombs               |
| -i 9 +127 | 127 deku nuts          |
| -i 8 -128 | no usable deku sticks  |

## Notes

As with the case of _The Legend of Zelda:  Ocarina of Time_, this "item count" table is needed to store how much ammunition (in general) of a particular item Link has.  The only thorough difference between the predecessor and sequel games so far as this goes is the ordering of the item objects.  For example, `0x00` is the ID for the "Ocarina of Time" item for _The Legend of Zelda:  Majora's Mask_, but it is the ID for a different item represented in the SRAM game data for the preceding Zelda game.

The general rule of thumb is:  The offset into this `item_count` register is the same as the ID number of the item whose ammunition it is counting.  For example, the Bombchu inventory item has an ID number of 0x07 (again, not the case for the older Zelda game), so `&item_count[0x07]` references where the number of bombchu in Link's inventory is stored.  Another more arbitrary example is the Ocarina of Time itself, whose item ID in this game is 0x00, so `&item_count[0x00]` refers to how many ocarinas (of Time) Link possesses.  Obviously, this sort of use for inventory hacking is not quite beneficial.

<a name="inventory-offsets">
Here is a complete table of the usable offsets into the count array:
</a>

| offset | counts ammunition for
| ------:| ---------------------
|   0x00
|   0x01 | arrows
|   0x02
|   0x03
|   0x04
|   0x05
|   0x06 | bombs
|   0x07 | bombchu
|   0x08 | deku sticks
|   0x09 | deku nuts
|   0x0A | magic beans
|   0x0B
|   0x0C | powder kegs
|   0x0D | _ignored_ (pertains to Pictograph Box)
|   0x0E
|   0x0F
|   0x10
|   0x11
|   0x12
|   0x13 | (garbage, beyond the bottled items class)
|   0x14 | (garbage, beyond the bottled items class)
|   0x15 | (garbage, beyond the bottled items class)
|   0x16 | (garbage, beyond the bottled items class)
|   0x17 | (garbage, beyond the bottled items class)

If a negative count is specified for any of these, then the negative value is displayed as a zero-extended `uint8_t` in the C-button equipment view but as a corrupt count in the paused sub-screen view.  This utility will prefer the signed `int8_t` interpretation, as only positive values from 1 to 127 seem to ever permit Link to execute any of the items requiring a count.

If a positive count is specified but exceeds the maximum in-game capacity rule for that item (e.g., 50 arrows even though Link currently has only the standard quiver, which can only contain 30), the count will be recognized initially but will later get clamped down to the maximum in-game limit if the item is ever executed.  (So storing 2 powder kegs or more is legal, but at the moment when even a single one is pulled out, the remaining stock just gets clamped down to 1.)

The developers have a saved game file statically linked inside the ROM for debugging (also used by the preview demo ROM, with the file name "LINK"), and it sets the maximum number of arrows (0x01), bombs (0x06), bombchu (0x07), deku sticks (0x08), deku nuts (0x09), magic beans (0x0A), and the powder keg in Link's inventory.  The element corresponding to Link's "Pictograph Box" (0x0D) is always set to 0 (and seems to just be ignored, regardless), and everything else in the table is just set to 1.

Again, trying to give Link multiple "Ocarina of Time"s (among other unreachable or beta scratch) with a command like `-i 0 25` is of no particular use.  It will show up in the items sub-screen if the save file is hacked to position Link's Ocarina of Time into an abnormal location in said sub-screen (where the bow, bombs, bombchu or anything else that the game is programmed to display a count for should have been) but is otherwise completely ignored.  It is most likely unused extra space for future possible items that Nintendo simply never designated to need a count for.

## Relevant Bits
file[0x00A0:0x00B7]

## Derived Cheat Codes

|          GameShark          |  ROM Version  |
| --------------------------- |:------------- |
|                             | JAP (1.0)     |
|                             | JAP (1.1)     |
|                             | JAP (GC)      |
|                             | USA (preview) |
|                             | USA           |
|                             | USA (GC)      |
|                             | EUR (1.0)     |
|                             | EUR (1.1)     |
|                             | EUR (GC)      |
|                             | EUR (debug)   |