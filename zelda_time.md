## Significance
`zelda_time` is the game code's identifier for the 24-hour time of the current day, at least according to the laws of time for Termina in the Zelda universe.

## Syntax
* `zs $filepath -z` -- Prints the current value from the file data.
* `zs $filepath -z (uint16_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended halfword in MIPS (0 <= x <= 65535).

## Example Inputs
```
zs $filepath -z 0x0000 # 00:00:00 (midnight, 12 AM)
zs $filepath -z 0x0200 # 00:11:15 (00:11.25 in the morning)
zs $filepath -z 0x0400 # 00:22:30 (00:22.50 in the morning)
zs $filepath -z 0x0600 # 00:33:45 (00:33.75 in the morning)
zs $filepath -z 0x0800 # 00:45:00 (12:45 AM)
zs $filepath -z 0x1000 # 01:30
zs $filepath -z 0x2000 # 03:00
zs $filepath -z 0x4000 # 06:00 (Dawn of the nth Day)
zs $filepath -z 0x6000 # 09:00
zs $filepath -z 0x8000 # 12:00 (noon, 12 PM)
zs $filepath -z 0xA000 # 3 PM in the afternoon
zs $filepath -z 0xC000 # 6 PM (Night of the nth Day)
zs $filepath -z 0xE000 # 9 PM at night
zs $filepath -z 0xFFFF # 23:59:59.681640625 (directly before midnight)
zs $filepath -z 0x5555 # 07:59:59.560546875 AM (set for new/blank files)
```

## Notes
This has not yet been found to have an effect on the loaded game save file, [[unless it was saved by means of an owl statue|owl_area]].  To do so will also require targeting a different save file section, using `"-@ 2"` or `"-@ 4"` to write to the owl statue save files for File 1 and File 2, correspondingly.  Ordinary saving via the Song of Time will likely just ignore whatever value this field was set to, making this portion of the save editor probably useless outside of owl saves.  (It does however mine out the GameShark cheat code variation of this save data field, which of course can easily be applied during game play.)  All of this applies to changing the [[current day number|total day]] as well.

The most precise interval for whole-number hours seems to be 0x2000 (3 hours).

The most precise interval for whole-number minutes seems to be 0x0800 (45 minutes).

The most precise interval for whole-number seconds seems to be 0x0200 (675 seconds).  (0200_16 is 512 decimal, which is a perfect power of 2 and has no other factors other than 1 and 512 itself.  Therefore, 675 seconds is the smallest interval you can increment the time by without having partial seconds.)

Apparently, the basic unit seems to be 675/512 = 1 + 163/512 = +1.318359375 seconds.

## Relevant Bits
file[0x000C:0x000D]15..0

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