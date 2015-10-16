## Significance
`item_register` is the game code's identifier for Link's item and mask inventory mappings.

## Syntax
* `zs $filepath -I (char[])` -- Prints the current inventory table for the "Masks" sub-screen, if the case-insensitive string starts with the letter `'M'`, or for the "Items" sub-screen otherwise.
* `zs $filepath -I (char[]) (unsigned int) (unsigned int) (uint8_t)` -- Interprets the final extra string parameter as an unsigned hexadecimal integer and stores the result to the relevant bits (as dictated by the two preceding `unsigned int` coordinate parameters), if said integer falls within the range of values representable by a zero-extended byte in MIPS (0x00 <= x <= 0xFF).

## Example Inputs

|      command      |                    effect                    |
| ----------------- | -------------------------------------------- |
| -I items 0 0 0x00 | installs the Ocarina of Time to the top-left |
| -I Items 2 1 0x08 | installs Deku Nuts to (x, y) = (2, 1)        |
| -I blah 1 1 0X07  | installs Bombchu to (x, y) = (1, 1)          |
| -I m(asks) 5 0 32 | installs the Deku Mask to top-right of Masks |

## Notes

Yet another structure partially similar to that of the SRAM in _The Legend of Zelda:  Ocarina of Time_, the `item_register` vector is just a table of byte identifiers representing which mask or other item can be selected from which field in the respective sub-screen.

It is perfectly plausible to switch items around from their normal positions:  An item like Bombchu can be mapped to a position within the Masks sub-screen, and a mask like the Bunny Hood could be mapped in place of any item on the Items sub-screen.  There are only two potential concerns:
* Certain fixed positions within the Items sub-screen are designated an ["ammunition" counter](item_count) of stock for that cell, which can cause the game to show Link as having 0, 1 or even multiple copies of that item.  Effectively, the item objects will all behave the same.
* Sometimes the game needs to compare a specific byte in the inventory vector for an exact item ID in order to accurately respond to actions done during the game.

Besides the obvious incompatibility of most of these object ID numbers with that which should correspond with the preceding Zelda game, there is also a conflict between **some** object identifiers (particularly any of the masks) used to refer to the intended item or mask, based on whether the "modern" or "beta" system of enumerating said objects is used.  All USA and PAL releases of the game (including the debug ROM) use the modern method, but the old Japanese releases (not counting the GC version release) use what will be referred to here as the old, "beta" method.

| Official Name (in English, if available) | Beta | Modern |
| ---------------------------------------- | ----:| ------:|
| Ocarina of Time                          |   00 |     00 |
| Hero's Bow                               |   01 |     01 |
| Fire Arrow                               |   02 |     02 |
| Ice Arrow                                |   03 |     03 |
| Light Arrow                              |   04 |     04 |
|                                          |   05 |     05 |
| Bomb                                     |   06 |     06 |
| Bombchu                                  |   07 |     07 |
| Deku Stick                               |   08 |     08 |
| Deku Nut                                 |   09 |     09 |
| Magic Beans                              |   0A |     0A |
|                                          |   0B |     0B |
| Powder Keg                               |   0C |     0C |
| Pictograph Box                           |   0D |     0D |
| Lens of Truth                            |   0E |     0E |
| Hookshot                                 |   0F |     0F |
| Great Fairy's Sword                      |   10 |     10 |
|                                          |   11 |     11 |
| Empty Bottle                             |   12 |     12 |
| Red Potion                               |   13 |     13 |
| Green Potion                             |   14 |     14 |
| Blue Potion                              |   15 |     15 |
| Fairy                                    |   16 |     16 |
| Deku Princess                            |   17 |     17 |
| Milk                                     |   18 |     18 |
| Milk (1/2)                               |   19 |     19 |
| Fish                                     |   1A |     1A |
| Bug                                      |   1B |     1B |
|                                          |   1C |     1C |
| Poe                                      |   1D |     1D |
| Big Poe                                  |   1E |     1E |
| Spring Water                             |   1F |     1F |
| Hot Spring Water                         |   20 |     20 |
| Zora Egg                                 |   21 |     21 |
| Gold Dust                                |   22 |     22 |
| Magical Mushroom                         |   23 |     23 |
|                                          |   24 |        |
|                                          |   25 |        |
| Sea Horse                                |   26 |     24 |
| Chateau Romani                           |   27 |     25 |
|                                          |   28 |        |
|                                          |   29 |        |
|                                          |   2A |        |
|                                          |   2B |        |
|                                          |   2C |        |
|                                          |   2D |        |
|                                          |   2E |        |
|                                          |   2F |        |
| Moon's Tear                              |   30 |     28 |
| Land Title Deed                          |   31 |     29 |
| Swamp Title Deed                         |   32 |     2A |
| Mountain Title Deed                      |   33 |     2B |
| Ocean Title Deed                         |   34 |     2C |
|                                          |   35 |        |
|                                          |   36 |        |
|                                          |   37 |        |
|                                          |   38 |        |
|                                          |   39 |        |
| Room Key                                 |   3A |     2D |
| Special Delivery to Mama                 |   3B |     2E |
| Letter to Kafei                          |   ?? |     2F |
| Pendant of Memories                      |   ?? |     30 |
|                                          |   3E |     ?? |
|                                          |   3F |        |
|                                          |   40 |        |
|                                          |   41 |        |
|                                          |   42 |        |
|                                          |   43 |        |
|                                          |   44 |        |
|                                          |   45 |        |
|                                          |   46 |        |
|                                          |   47 |        |
|                                          |   48 |        |
|                                          |   49 |        |
|                                          |   4A |        |
|                                          |   4B |        |
|                                          |   4C |        |
|                                          |   4D |        |
| Deku Mask                                |   4E |     32 |
| Goron Mask                               |   4F |     33 |
| Zora Mask                                |   50 |     34 |
| Fierce Deity Mask                        |   51 |     35 |
| Mask of Truth                            |   52 |     36 |
| Kafei's Mask                             |   53 |     37 |
| All-Night Mask                           |   54 |     38 |
| Bunny Hood                               |   55 |     39 |
| Keaton Mask                              |   56 |     3A |
| Garo's Mask                              |   57 |     3B |
| Romani's Mask                            |   58 |     3C |
| Circus Leader's Mask                     |   59 |     3D |
| Postman's Hat                            |   5A |     3E |
| Couple's Mask                            |   5B |     3F |
| Great Fairy's Mask                       |   5C |     40 |
| Gibdo Mask                               |   5D |     41 |
| Don Gero's Mask                          |   5E |     42 |
| Kamaro's Mask                            |   5F |     43 |
| Captain's Hat                            |   60 |     44 |
| Stone Mask                               |   61 |     45 |
| Bremen Mask                              |   62 |     46 |
| Blast Mask                               |   63 |     47 |
| Mask of Scents                           |   64 |     48 |
| Giant's Mask                             |   65 |     49 |
| ...                                      |  ... |    ... |
| no assignment                            |   FF |     FF |

It probably is no coincidence that the "items" half of this list corresponds well to the linear positioning of where the game maps those objects into the Items sub-screen.

## Relevant Bits
file[0x0070:0x009F] # 70h:87h items; 88h:9Fh masks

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