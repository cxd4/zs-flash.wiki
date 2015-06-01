The data chip used to store game data for _The Legend of Zelda:  Majora's Mask_ is Nintendo 64 flash memory--128 * 1024 bytes of save data.  The full data for a single "section" is 8192 bytes, although less than 4096 bytes have any known use to them.  (128 * 1024)/8192 gives 16 of these sections, but some of the sections are organized a little differently by the old Japanese releases of the game.

After the game's publication by Nintendo of Japan, the introduction of saving without the Ocarina of time--by means of checking active owl statues--has constituted a reallocation of which sections are which.  First, those differences will be outlined here.

### Sectional Allocation (Japanese releases)
1.  `0x000000:0x001FFF` -- File 1
2.  `0x002000:0x003FFF` -- reserved
3.  `0x004000:0x005FFF` -- File 2
4.  `0x006000:0x007FFF` -- reserved
5.  `0x008000:0x009FFF` -- File 3 (yes, it exists!)
6.  `0x00A000:0x00BFFF` -- reserved
7.  `0x00C000:0x00DFFF` -- 128-byte global settings
8.  `0x00E000:0x00FFFF` -- reserved
9.  `0x010000:0x011FFF` -- File 1 backup copy
10.  `0x012000:0x013FFF` -- reserved
11.  `0x014000:0x015FFF` -- File 2 backup copy
12.  `0x016000:0x017FFF` -- reserved
13.  `0x018000:0x019FFF` -- File 3 backup copy
14.  `0x01A000:0x01BFFF` -- reserved
15.  `0x01C000:0x01DFFF` -- global settings backup copy
16.  `0x01E000:0x01FFFF` -- reserved

### Sectional Allocation (USA and PAL releases)
1.  `0x000000:0x001FFF` -- File 1
2.  `0x002000:0x003FFF` -- File 1 backup copy
3.  `0x004000:0x005FFF` -- File 2
4.  `0x006000:0x007FFF` -- File 2 backup copy
5.  `0x008000:0x009FFF` -- File 1 owl buffer
6.  `0x00A000:0x00BFFF` -- reserved
7.  `0x00C000:0x00DFFF` -- File 1 owl backup
8.  `0x00E000:0x00FFFF` -- reserved
9.  `0x010000:0x011FFF` -- File 2 owl buffer
10.  `0x012000:0x013FFF` -- reserved
11.  `0x014000:0x015FFF` -- File 2 owl backup
12.  `0x016000:0x017FFF` -- reserved
13.  `0x018000:0x019FFF` -- 128-byte global settings
14.  `0x01A000:0x01BFFF` -- reserved
15.  `0x01C000:0x01DFFF` -- reserved
16.  `0x01E000:0x01FFFF` -- reserved

There is no direct way to prove whether the save file is "meant" to be loaded on the Japanese or non-Japanese ROM versions, as it seems quite possible to keep the saved data maintained in a way that either version will accept it as valid.  However, most people only care to edit saved data for File 1, so that is the default data pointer assumed when the edit utility starts up--though this can be changed by the user on a low level to point to any of the other 15 sections.

Basically, all 16 of these sections have the exact same type of data (except for the 128-byte global settings which are easily administered through the game and not implemented in the edit utility).  Unless it's reserved (unused space meant for the possibility of future extensions), the 8192-byte section in question has the exact same rules and formatting of which byte does what (even for owl-saved data).

### Data Structure in each 4096-Byte Section ###
* `0x0004`:  currently worn mask (-m, [[player_mask]])
