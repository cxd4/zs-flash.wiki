## Significance
`non_equip_register` is the game code's identifier for Link's non-configurable equipment (wallet, quiver and bomb bag upgrades and possibly other fields yet to be discovered).

## Syntax
* `zs $filepath -U` -- Prints the current value from the file data.
* `zs $filepath -U (uint32_t)` -- Interprets the extra string parameter as an unsigned hexadecimal and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended word in MIPS (0x00000000 <= x <= 0xFFFFFFFF).

## Example Inputs

|    command    |                  comments
| ------------- | -------------------------------------------
| -U 0x00000003 | Have the Biggest Quiver (50 arrows) only.
| -U 0X00000018 | Have the Biggest Bomb Bag (30 bombs) only.
| -U 00000006   | Biggest Bomb Bag in wrong quest status cell
| -U 0000       | Child's Wallet (99 rupees)
| -U 0x1000     | Adult's Wallet (200 rupees)
| -U 00002000   | Giant's Wallet (500 rupees)
| -U 0x0012201B | found in multiple completed save files
| -U 0x120009   | found in debug "LINK" save file in ROM
| -U 0x00120000 | set by ROM upon early discover of Deku Nuts

## Notes

In the preceding game, _The Legend of Zelda:  Ocarina of Time_, it was possible to configure Link's equipment (the sword, shield, tunic and boots), but there were also non-configurable equipment upgrades like the wallet size and quiver.  For the time being, it is presumed that this `non_equip_register` label refers to upgrades that can't be manually equipped (i.e., permanent upgrades) and may have been inherited from the SRAM game data format of the prior Zelda game.

By crashing the ROM to access the debugger screens, it was possible to work out the following bit-field encoding of `non_equip_register`, in little endian:
```c
/* XXXX XXXX Xhhh gggf ffee dddc ccbb baaa */
typedef struct {
    unsigned quiver_upgrade:  3;
    unsigned bomb_bag_upgrade:  3; /* can store quiver instead */

 /* gauntlets and breathing scales from Zelda OOT, perhaps ?? */
    unsigned ccc:  3;
    unsigned ddd:  3;

    unsigned wallet_upgrade:  2; /* 00 child, 01 adult, 10 giant */
    unsigned fff:  3; /* never set or settable through ROM */
    unsigned ggg:  3; /* ???, set to 0b001 on new game creation */
    unsigned hhh:  3; /* ???, set to 0b001 on new game creation */

    unsigned unused:  9; /* never interpreted in debug screens */
} non_equip_register_encoding; /* finished game:  0x0012201B */
```
![Rom Crash Equipment Screen](https://cloud.githubusercontent.com/assets/1396303/10568657/31bd221c-75e9-11e5-889b-5f77fb5f8676.gif)

## Relevant Bits
file[0x00B8:0x00BB]31..0

## Derived Cheat Codes

Have the largest quiver, biggest bomb bag and the Giant's Wallet.

|   GameShark   |  ROM Version  |
| ------------- |:------------- |
|               | JAP (1.0)     |
|               | JAP (1.1)     |
|               | JAP (GC)      |
|               | USA (preview) |
| 811EF72A 201B | USA           |
|               | USA (GC)      |
|               | EUR (1.0)     |
|               | EUR (1.1)     |
|               | EUR (GC)      |
|               | EUR (debug)   |