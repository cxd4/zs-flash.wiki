## Significance
`equip_item` is the game code's identifier for Link's current sword and shield.

## Syntax
* `zs $filepath -E` -- Prints the current value from the file data.
* `zs $filepath -E (uint16_t)` -- Interprets the extra string parameter as an unsigned hexadecimal and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended halfword in MIPS (0x0000 <= x <= 0xFFFF).

## Example Inputs

|  request  |       noticeable effect      
| --------- | -----------------------------
| -U 0X0022 | Mirror Shield and Razor Sword
| -U 0010   | Hylian Shield and no sword
| -U        | Just show current setting.
| -U 0x3    | no shield with Gilded Sword

## Notes

Even for the uninitiated, hexadecimal is the most convenient numeric base for input to this data field because, as it so happens, the game encodes Link's equipment into 4-bit [nybbles](https://en.wikipedia.org/wiki/Nibble), so there are four hexadecimal digits each corresponding to each of Link's equipment configurations.  (Well, it's at least assumed that there **were** four of them, but Link has no tunic or boots configuration in this game.)

Here is a table of tested results inputted for `equip_item & 0x000F`:

|  x | stable result
| --:| -------------
|  0 | no sword
|  1 | Kokiri Sword
|  2 | Razor Sword
|  3 | Gilded Sword
|  4 | _折れた巨人のナイフ_

The Razor Sword can be given infinite strikes without expiry by hacking [[long_sword_hp]].

The debug ROM's inventory debugger does provide a user interface for setting the sword ID up to 4, but whatever sword was meant to be enumerated by this (e.g., Broken Biggoron's Sword or Giant's Knife) is not available in the releases for this game (or at least, no longer for Link's normal form).  For the pre-GC Japanese releases (before much beta content was removed), executing this sword freezes the RSP in a loop of corrupt instruction memory.  In any of the modern ROM versions, however, executing the sword uses the Great Fairy's Sword, but at least a spin attack can be charged up by using it as a B-button item instead of a C-button item.

Before said modern ROM versions, the sword's icon used to come with this description:
![removed-sword-description](https://cloud.githubusercontent.com/assets/1396303/10647661/a6b31f8e-7807-11e5-90b1-414c52af9503.png)

Here is a table of tested results inputted for `(equip_item & 0x00F0) >> 4`:

|  x | stable result
| --:| -------------
|  0 | no sword
|  1 | Hero's Shield
|  2 | Mirror Shield
|  3 | _removed_

The debug ROM's inventory debugger does provide a user interface for setting the shield ID up to 3, but there is no model for showing any shield in Link's geometry for this value.  The icon texture was that of the infamous "moon-and-star" Mirror Shield from the game's predecessor, but this image, too, was removed as a beta artifact after the Japanese, pre-USA releases.  It may have formerly been an unused placeholder for when there were three shields instead of two (possibly including the Deku Shield).

## Relevant Bits
file[0x006C:0x006D]15..0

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