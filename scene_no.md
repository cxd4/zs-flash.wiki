## Significance
`scene_no` is the game code's identifier for Link's location as of the last save.

## Syntax
I have yet to implement this into the save editor, because I have yet to see it change anything about the game (even through a GameShark while already loaded).  It mostly seems to be an idle record of where in the world Link was as of the last time the saved data was written, until I can find something active about it that affects the game so that I can test it and have something to implement it for.

## Observed Values

| hex. |       World Map Location       | Method of Saving |
| ----:| ------------------------------ | ---------------- |
| 1C00 | Prologue                       | file creation    |
| 5400 | Termina Field                  | defeated Majora  |
| C400 | Forest to Termina              | file first load  |
| D800 | South Clock Town               | Song of Time     |

## Notes

I still need to confirm what, if any, effects that changes to this field will have on the game.

Until then, this page exists mostly just because it is the very first 4 bytes of the entire flash.

## Relevant Bits
file[0x0000:0x0003]31..0 # only low []15..0 of []31..0 ??

## Derived Cheat Codes

These codes are mostly to document the RDRAM address where the loaded flash starts so that any other cheat code based on this save editor can be derived instantly.  (For example, the cheat for the normal USA ROM begins at DRAM address 1EF670; therefore, that is the starting point in RDRAM where the saved flash memory is loaded and maintained, which is subtracted from the effective addresses of other cheat codes found using this editor.)

While simply writing these values to flash memory appears to have no effect, constantly forcing them with a GameShark while playing does seem to lock Link down to only one map, no matter what doors he tries to exit through.

|          GameShark          |  ROM Version  |
| --------------------------- | ------------- |
| 811EF460 0000 811EF462 ???? | JAP (1.0)     |
| 811EF710 0000 811EF712 ???? | JAP (1.1)     |
| 811ED820 0000 811ED822 ???? | JAP (GC)      |
| 811EEE80 0000 811EEE82 ???? | USA (preview) |
| 811EF670 0000 811EF672 ???? | USA           |
| 811ED830 0000 811ED832 ???? | USA (GC)      |
| 811E6B50 0000 811E6B52 ???? | EUR (1.0)     |
| 811E6EF0 0000 811E6EF2 ???? | EUR (1.1)     |
| 811E5480 0000 811E5482 ???? | EUR (GC)      |
| 8123F790 0000 8123F792 ???? | EUR (debug)   |