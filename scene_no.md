## Significance
`scene_no` is the game code's identifier for Link's location as of the last save.

## Syntax
I have yet to implement this into the save editor, because I have yet to see it change anything about the game (even through a GameShark while already loaded).  It mostly seems to be an idle record of where in the world Link was as of the last time the saved data was written, until I can find something active about it that affects the game so that I can test it and have something to implement it for.

## Observed Values

| hex. |        World Map Description        |
| ----:| ----------------------------------- |
| 0000 | The Mayor's Residence
| 0200 | The Moon (last boss)
| 0400 | Magic Hags' Potion Shop
| 0600 | Romani Barn
| 0800 | Honey & Darling's Shop
| 0A00 | Beneath the Graveyard (2nd night)
| 0C00 | default (Southern Swamp, alt.)?
| 0E00 | Curiosity Shop
| 1000 | Test Scene (debug and JAP 1.0 only)
| 1400 | Underground Hole (statues of truth)
| 1500 | Lone Peak Shrine
| 1C00 | Prologue
| 2000 | Ikana Canyon
| 2200 | Pirates' Fortress
| 2400 | Milk Bar
| 2600 | Stone Tower Temple (normal)
| 2800 | Treasure Chest Shop
| 2A00 | Stone Tower Temple (inverted)
| 2C00 | Top of Clock Tower
| 2E00 | Underground Opening to Termina
| 3000 | Woodfall Temple
| 3200 | Road to Mountain Village
| 3400 | Ancient Castle of Ikana
| 3600 | Deku Playground
| 3800 | Odolwa
| 3A00 | Town Shooting Gallery
| 3C00 | Snowhead Temple
| 3E00 | Milk Road
| 4000 | Pirates' Fortress (Aveil's room)
| 4200 | Swamp Shooting Gallery
| 4400 | Pinnacle Rock
| 4600 | Fairy's Fountain
| 4800 | Swamp Spider House
| 4A00 | Oceanic Spider House
| 4C00 | Bombers' Hideout
| 4E00 | The Moon (Woodfall construct)
| 5000 | Deku Palace
| 5200 | Mountain Smithy
| 5400 | Termina Field
| 5600 | Post Office
| 5800 | Marine Research Lab
| 5A00 | Beneath the Graveyard
| 5E00 | Goron Shrine
| 6000 | Zora Hall
| 6200 | Trading Post
| 6400 | Romani Ranch
| 6600 | Twinmold
| 6800 | Great Bay Coast
| 6A00 | Great Bay Coast (other side)
| 6C00 | Lottery Shop
| 7000 | Pirates' Fortress
| 7200 | Fisherman's Hut
| 7400 | Goron Shop
| 7600 | Deku King's Chamber
| 7800 | The Moon (Snowhead construct)
| 7A00 | Road to Southern Swamp
| 7C00 | Doggy Racetrack
| 7E00 | Cucco Shack
| 8000 | Ikana Graveyard
| 8200 | Goht
| 8400 | Southern Swamp
| 8600 | Woodfall
| 8800 | The Moon (Great Bay construct)
| 8A00 | Goron Village (spring)
| 8C00 | Great Bay Temple
| 8E00 | Waterfall Rapids
| 9000 | Beneath the Well
| 9200 | Tijo's and Mikau's Room
| 9400 | Goron Village
| 9600 | Goron Graveyard
| 9800 | Sakon's Hideout
| 9A00 | Mountain Village
| 9C00 | Ghost Hut
| 9E00 | Deku Shrine
| A000 | Gates to Ikana
| A200 | Swordsman's School
| A400 | Music Box House
| A600 | Throne Room of Ikana Castle
| A800 | Tourist Information
| AA00 | Stone Tower
| AC00 | Stone Tower (inverted)
| AE00 | Mountain Village (spring)
| B000 | Trail to Snowhead
| B200 | Snowhead
| B400 | Field to Goron Village
| B600 | Field to Goron Village (spring)
| B800 | Gyrog
| BA00 | Secret Shrine
| BC00 | Stock Pot Inn
| BE00 | To the Dragon Cloud
| C000 | Clock Tower
| C200 | Woods of Mystery
| C400 | Forest to Termina
| C600 | The Moon (stone construct)
| C800 | The Moon
| CA00 | Bomb Shop
| CC00 | Spirit Realm of the Guardians
| CE00 | Gorman Racetrack
| D000 | Goron Racetrack
| D200 | East Clock Town
| D400 | West Clock Town
| D600 | North Clock Town
| D800 | South Clock Town
| DA00 | Laundry Pool

This table is meant only to be exhaustive of the scene world map identifiers and does not attempt to list any of the map spot values (those for which the low 8 bits of these 16-bit values are significant).  There is also an [alternative version of this table](https://dl.dropboxusercontent.com/u/16494013/n64/drdram/mmscenes.xhtml) which includes the debugging names for these scene rooms.

## Notes

I still need to confirm what, if any, effects that changes to this field will have on the game.

Until then, this page exists mostly just because it is the very first 4 bytes of the entire flash.

The world number seems to be equal to `(hex & 0xFE00) >> 9` (e.g., `0x1500 >> 9` is `0x1400 >> 9`, which is 10 in decimal, so "Lone Peak Shrine" is just part of the "Underground Hole" map list.)

## Relevant Bits
file[0x0000:0x0003]31..0 # only low []15..0 of []31..0 ??

## Derived Cheat Codes

These codes are mostly to document the RDRAM address where the loaded flash starts so that any other cheat code based on this save editor can be derived instantly.  (For example, the cheat for the normal USA ROM begins at DRAM address 1EF670; therefore, that is the starting point in RDRAM where the saved flash memory is loaded and maintained, which is subtracted from the effective addresses of other cheat codes found using this editor.)

While simply writing these values to flash memory appears to have no effect, constantly forcing them with a GameShark while playing does seem to lock Link down to only one map, no matter what doors he tries to exit through.

|          GameShark          |  ROM Version  |
| --------------------------- | ------------- |
| 811EF460 0000 811EF462 ???? | JAP (1.0)     |
| 811EF710 0000 811EF712 ???? | JAP (1.1)     |
| 811ED830 0000 811ED832 ???? | JAP (GC)      |
| 811EEE80 0000 811EEE82 ???? | USA (preview) |
| 811EF670 0000 811EF672 ???? | USA           |
| 811ED830 0000 811ED832 ???? | USA (GC)      |
| 811E6B50 0000 811E6B52 ???? | EUR (1.0)     |
| 811E6EF0 0000 811E6EF2 ???? | EUR (1.1)     |
| 811E5480 0000 811E5482 ???? | EUR (GC)      |
| 8123F790 0000 8123F792 ???? | EUR (debug)   |