## Significance
`collect_register` is the game code's identifier for the 32-bit binary flags variable representing most of the data tracked by the Quest Status sub-screen seen by pressing START.

## Syntax
* `zs $filepath -q` -- Prints the current value from the file data.
* `zs $filepath -q (uint32_t)` -- Interprets the extra string parameter as a string of binary digits (a number in base two only!) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended word in MIPS (0x00000000 <= x <= 0xFFFFFFFF).

## Example Inputs

|        binary digits mask        |       noticeable effect       |
| -------------------------------- | ----------------------------- |
|`00000000000000000000000000000001`| Have Odolwa's Remains only.   |
|`00000000000000000000000000000010`| Have Goht's Remains only.     |
|`00000000000000000000000000000100`| Have Gyorg's Remains only.    |
|`00000000000000000000000000001000`| Have Twinmold's Remains only. |
|`00000000000000000000000000010000`
|`00000000000000000000000000100000`
|`00000000000000000000000001000000`| Learned Sonata of Awakening.  |
|`00000000000000000000000010000000`| Learned Goron's Lullaby.      |
|`00000000000000000000000100000000`| Learned New Wave Bossa Nova.  |
|`00000000000000000000001000000000`| Learned Elegy of Emptiness.   |
|`00000000000000000000010000000000`| Learned Oath to Order.        |
|`00000000000000000000100000000000`| Learned Saria's Song (beta).  |
|`00000000000000000001000000000000`| Learned Song of Time.         |
|`00000000000000000010000000000000`| Learned Song of Healing.      |
|`00000000000000000100000000000000`| Learned Epona's Song.         |
|`00000000000000001000000000000000`| Learned Song of Soaring.      |
|`00000000000000010000000000000000`| Learned Song of Storms.       |
|`00000000000000100000000000000000`| Learned Sun's Song (beta).    |
|`00000000000001000000000000000000`| Have Bombers' Notebook.       |
|`00000000000010000000000000000000`| ??? (Some saves set this....) |
|`00000000000100000000000000000000`| ?
|`00000000001000000000000000000000`| ?
|`00000000010000000000000000000000`| ?
|`00000000100000000000000000000000`| ?
|`00000001000000000000000000000000`| Learned Goron Lullaby Intro.  |
|`00000010000000000000000000000000`| Pictograph Box, picture taken |
|`00000100000000000000000000000000`| (reserved, ignored in debug)  |
|`00001000000000000000000000000000`| (reserved, ignored in debug)  |
|`00010000000000000000000000000000`| 1/4 heart container assembled |
|`00100000000000000000000000000000`| 2/4 heart container assembled |
|`01000000000000000000000000000000`| weird heart effect; avoid use |
|`10000000000000000000000000000000`| (ignored in debugger screens) |
|`00000000000000000000000000001111`| Have all boss masks.          |
|`00000000000000011111011111000000`| All ocarina melodies learned. |
|`00110000000000000000000000000000`| 3/4 heart container assembled |
|`00110000000001011111011111001111`| Have all the things!          |
|`00001100111110000000000000110000`| unknown effects, maybe unused |

## Notes

Several of the flags in the collect register appear to be reserved or no longer used--they may possibly be some remnant of the way data used to be stored since the preceding game, _Legend of Zelda:  Ocarina of Time_, in which there were at least six medallions (instead of four boss masks), twelve melodies (instead of only ten), three spiritual stones, an extra quest item for the Rumble Pak accessory, and possibly other things that could have been stored as Boolean data using the flags of this register at one time.

Based on a 100% [complete game save file taken from a real N64](http://n64.icequake.net/mirror/www.dextrose.com/files/n64/sram_saves/zelda2_save.zip), another 100% [complete game save file saved using emulators like Project64](https://dl.dropboxusercontent.com/u/16494013/saves/n64/thelegendofzeldamajorasmask.fla), and pre-discovered GameShark cheat commands, the typical "complete" value of this 32-bit register appears to be `0x010DF7CF` (or the binary flags `0000 0001 0000 1101 1111 0111 1100 1111`).

Requiring only binary input (and never hexadecimal) for the command syntax of this option was not desired by the programmer; it's just that the C function `strtoul` has no automatic way of interpreting binary numbers without forcing that as the required input and disallowing hexadecimal.

## Relevant Bits
file[0x00BC:0x00BF]31..0

## Derived Cheat Codes

|          GameShark          |  ROM Version  |
| --------------------------- |:------------- |
|                             | JAP (1.0)     |
|                             | JAP (1.1)     |
|                             | JAP (GC)      |
|                             | USA (preview) |
| 811EF72C ???? 811EF72E ???? | USA           |
|                             | USA (GC)      |
|                             | EUR (1.0)     |
|                             | EUR (1.1)     |
|                             | EUR (GC)      |
|                             | EUR (debug)   |