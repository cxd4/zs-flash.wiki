## Significance
In general, `week_event_reg` is the game code's identifier for the 800-bit Boolean vector that tracks whether or not certain things have happened or been discovered throughout the 3-day time cycle.  The full extent of what this entails is still an area of research for this program.

## Syntax
Implementation of reading and writing to this field of bits using the save editor is not finished.

## Notes

There are so many (albeit minor) things controlled by this vector, because it is 100 bytes long with each byte storing 8 true-or-false elements.  Research into the full extent of this array is in development, but here is what is known about the inner categories of this virtual register so far.

Because there is no physical register on MIPS hardware that can store or operate on 100-byte integers (fitting at least 800 bits in that same register), the bit-wise endian (which naturally is little) is consequentially inconsistent with the byte-wise endian because of the software emulation of an 800-bit field done by the game.

Bits _A_ through _P_ stored little-endian inside a physical register:

```..., {PONM LKJI}, {HGFE DCBA}```

Bits _A_ through _P_ stored little-endian on a byte-wise boundary, resulting from the byte-wise storage of an 800-bit virtual register:

```{HGFE DCBA}, {PONM LKJI}, ...```

In each of the below tables,
* _bit_ refers to the game's desired offset of the true-or-false setting,
* _B_ refers to the big-endian byte offset with respect to a C-language memory array of bytes (starting at `&(file[0x0EF8])`), and
* _b_ refers to the little-endian bit offset within each byte.

### `0xEF8` to `0xEFB`:  Discovered Areas

When entering some areas of Termina for the very first time ever, the game shows a little camera scenery just that time while opening up with the name.

| bit | B | b |         Scene Name         |
| ---:| -:| -:| -------------------------- |
|   0 | 0 | 0 | unused?
|   1 | 0 | 1 | Termina Field              |
|   2 | 0 | 2 | Ikana Graveyard            |
|   3 | 0 | 3 | Romani Ranch               |
|   4 | 0 | 4 | Gorman Track               |
|   5 | 0 | 5 | Mountain Village?          |
|   6 | 0 | 6 | Goron Village?             |
|   7 | 0 | 7 | Snowhead?                  |
|   8 | 1 | 0 | Southern Swamp             |
|   9 | 1 | 1 | Woodfall                   |
|  10 | 1 | 2 | Deku Palace                |
|  11 | 1 | 3 | Great Bay Coast            |
|  12 | 1 | 4 | Pirates' Fortress          |
|  13 | 1 | 5 | Zora Hall                  |
|  14 | 1 | 6 | Waterfall Rapids           |
|  15 | 1 | 7 | Ikana Canyon               |
|  16 | 2 | 0 | unused?
|  17 | 2 | 1 | Stone Tower                |
|  18 | 2 | 2 | flipped Stone Tower        |
|  19 | 2 | 3 | East Clock Town            |
|  20 | 2 | 4 | West Clock Town            |
|  21 | 2 | 5 | North Clock Town           |
|  22 | 2 | 6 | Woodfall Temple            |
|  23 | 2 | 7 | Snowhead Temple            |
|  24 | 3 | 0 | unused?                    |
|  25 | 3 | 1 | Stone Tower Temple         |
|  26 | 3 | 2 | flipped Stone Tower Temple |
|  27 | 3 | 3 | unused                     |
|  28 | 3 | 4 | unused                     |
|  29 | 3 | 5 | unused                     |
|  30 | 3 | 6 | unused                     |
|  31 | 3 | 7 | unused                     |

### `0xF1B`:  Purchased Maps

Simple record of the maps purchased from Tingle.  Note that these bits do not necessarily fill in the geography on the Map sub-screen (0xEA4 through 0xEB3) or the named selectable area spots on said sub-screen (0xF60 through 0xF63).

| bit |  Map Bought  |
| ---:| ------------ |
| 280 | Clock Town   |
| 281 | Woodfall     |
| 282 | Snowhead     |
| 283 | Romani Ranch |
| 284 | Great Bay    |
| 285 | Ikana        |
| 286 | unused       |
| 287 | unknown

### `0xF3A` to `0xF40`:  Bombers' Notebook

| bit | B | b |        Character        |   Type   |       Location       |          Event Name          |
| ---:| -:| -:| ----------------------- | -------- | -------------------- | ---------------------------- |
| 528 | 0 | 0 | Anju                    | met      |
| 529 | 0 | 1 | Kafei                   | met      |
| 530 | 0 | 2 | Man from Curiosity Shop | met      |
| 531 | 0 | 3 | Old Lady from Bomb Shop | met      |
| 532 | 0 | 4 | Romani                  | met      |
| 533 | 0 | 5 | Cremia                  | met      |
| 534 | 0 | 6 | Mr. Dotour              | met      |
| 535 | 0 | 7 | Madame Aroma            | met      |
| 536 | 1 | 0 | Toto                    | met      |
| 537 | 1 | 1 | Gorman                  | met      |
| 538 | 1 | 2 | Postman                 | met      |
| 539 | 1 | 3 | Rosa Sisters            | met      |
| 540 | 1 | 4 | ???                     | met      |
| 541 | 1 | 5 | Anju's Grandmother      | met      |
| 542 | 1 | 6 | Kamaro                  | met      |
| 543 | 1 | 7 | Grog                    | met      |
| 544 | 2 | 0 | Gorman Brothers         | met      |
| 545 | 2 | 1 | Shiro                   | met      |
| 546 | 2 | 2 | Guru-Guru               | met      |
| 547 | 2 | 3 | Bombers Secret Society  | met      |
| 548 | 2 | 4 | Anju                    | generic  | Inn Lobby            | Received Room Key            |
| 549 | 2 | 5 | Anju                    | generic  | Inn Lobby            | Secret Night Meeting         |
| 550 | 2 | 6 | Anju                    | generic  | Inn Kitchen          | Promised to meet Kafei       |
| 551 | 2 | 7 | Anju                    | generic  | Inn Kitchen          | Received Letter to Kafei     |
| 552 | 3 | 0 | Postman                 | generic  | Postbox              | Deposit Letter to Kafei      |
| 553 | 3 | 1 | Kafei                   | generic  | Backroom             | Pendant of Memories          |
| 554 | 3 | 2 | Anju                    | generic  | Inn                  | Delivered Pendant            |
| 555 | 3 | 3 | Kafei                   | generic  | Ikana                | Escaped from Sakon's Hideout |
| 556 | 3 | 4 | Romani                  | generic  | Romani Ranch         | Became ranch hand            |
| 557 | 3 | 5 | Romani                  | generic  | Romani Ranch         | Saved cows from "them"       |
| 558 | 3 | 6 | Romani                  | got gift | Romani Ranch         | Milk Bottle                  |
| 559 | 3 | 7 | Cremia                  | generic  | Romani Ranch         | Protected milk delivery      |
| 560 | 4 | 0 | Cremia                  | got mask | Romani Ranch         | Romani's Mask                |
| 561 | 4 | 1 | Man from Curiosity Shop | got mask | Backroom             | Keaton Mask                  |
| 562 | 4 | 2 | Man from Curiosity Shop | generic  | Backroom             | Letter to Mama               |
| 563 | 4 | 3 | Madame Aroma            | got gift | Milk Bar             | Chateau Romani               |
| 564 | 4 | 4 | Bombers Secret Society  | got gift | North of Town        | Bombers' Notebook            |
| 565 | 4 | 5 | Bombers Secret Society  | generic  | North of Town        | Secret code:  XXXXX          |
| 566 | 4 | 6 | Mr. Dotour              | got gift | Mayor's Residence    | Dotour's Thanks              |
| 567 | 4 | 7 | Rosa Sisters            | got gift | West of Town         | Rosa sisters' thanks         |
| 568 | 5 | 0 | ???                     | got gift | Inn Restroom         | Thanks for the paper         |
| 569 | 5 | 1 | Anju's Grandmother      | got gift | Inn Study            | Reading Prize 1              |
| 570 | 5 | 2 | Anju's Grandmother      | got gift | Inn Study            | Reading Prize 2              |
| 571 | 5 | 3 | Postman                 | got gift | Post Office          | Training Award               |
| 572 | 5 | 4 | Madame Aroma            | got mask | Mayor's Drawing Room | Kafei's Mask                 |
| 573 | 5 | 5 | Man from Curiosity Shop | got mask | Curiosity Shop       | All-Night Mask               |
| 574 | 5 | 6 | Grog                    | got mask | Cucco Shack          | Bunny Hood                   |
| 575 | 5 | 7 | Gorman Brothers         | got mask | Gorman Track         | Garo's Mask                  |
| 576 | 6 | 0 | Gorman                  | got mask | Milk Bar             | Circus Leader's Mask         |
| 577 | 6 | 1 | Postman                 | got mask | Town:  Near Milk Bar | Postman's Hat                |
| 578 | 6 | 2 | both Kafei and Anju     | got mask | Inn's Employee Room  | Couple's Mask
| 579 | 6 | 3 | Old Lady from Bomb Shop | got mask | North of Town        | Blast Mask                   |
| 580 | 6 | 4 | Kamaro                  | got mask | Termina Field        | Kamaro's Mask                |
| 581 | 6 | 5 | Shiro                   | got mask | Road to Ikana        | Stone Mask                   |
| 582 | 6 | 6 | Guru-Guru               | got mask | Town Laundry Pool    | Bremen Mask                  |
| 583 | 6 | 7 | unused                  |          |                      |                              |

## Relevant Bits
&(file[0x0EF8:0x0F5B])[100][1]7..0
