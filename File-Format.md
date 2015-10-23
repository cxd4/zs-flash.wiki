The data chip used to store game data for _The Legend of Zelda:  Majora's Mask_ is Nintendo 64 flash memory--128 * 1024 bytes of save data.  The full data for a single "section" is 8192 bytes, although less than 4096 bytes have any known use to them.  (128 * 1024)/8192 gives 16 of these sections, but some of the sections are organized a little differently by the old Japanese releases of the game.

After the game's publication by Nintendo of Japan, the introduction of saving without the Ocarina of Time--by means of checking active owl statues--has constituted a reallocation of which sections are which.  First, those differences will be outlined here.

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

<a name="format-table">
### Data Structure in each 8192-Byte Section ###
</a>

| from |  to  |  bits  |   game state reference   | flag |      Significance
| ---- | ---- | ------:| ------------------------ | ---- | ----------------------
| 0000 | 0003 |  31..0 |[[scene_no]]              |      |
| 0004 | 0004 |   7..0 |[[player_mask]]           | -m   | currently worn mask
| 0005 | 0005 |   7..0 |[[opening_flag]]          | -C   | Begin in Clock Town.
| 0006 | 0006
| 0007 | 0007 |   7..0 |[[link_age]]
| 0008 | 000B |  31..0 |[[day_time]]
| 000C | 000D |  15..0 |[[zelda_time]]            | -z   | current time of day
| 000E | 000F |  15..0 | unnamed? (JAP unused)
| 0010 | 0013 |  31..0 |[[asahiru_fg]]
| 0014 | 0017 |  31..0 |[[change_zelda_time]]     | -Z   | vector speed of time
| 0018 | 001B |  31..0 |[[totalday]]              | -D   | day number
| 001C | 001F |  31..0 |[[eventday]]
| 0020 | 0020 |   7..0 |[[player_character]]      | -p   | active transformation
| 0021 | 0021 |   7..0 |[[spring_flag]]
| 0022 | 0022 |   7..0 |[[bell_flag]]             | -F   | traveling with Tatl
| 0023 | 0023
| 0024 | 0029 |  47..0 |[[newf]]
| 002A | 002B |  15..0 |[[savect]]                |      | number of file saves
| 002C | 0033 |  63..0 |[[player_name]]           | -N   | Link's name
| 0034 | 0035 |  15..0 |[[max_life]]              | -L   | current life energy
| 0036 | 0037 |  15..0 |[[now_life]]              | -L   | life energy limit
| 0038 | 0038 |   7..0 |[[magic_max]]             | -M   | current magic power
| 0039 | 0039 |   7..0 |[[magic_now]]             | -M   | magic power limit
| 003A | 003B |  15..0 |[[lupy_count]]            | -r   | Link's rupees
| 003C | 003D |  15..0 |[[long_sword_hp]]         | -R   | Razor Sword hits left
| 003E | 003F |  15..0 |[[navi_timer]]
| 0040 | 0040 |   7..0 |[[magic_mode]]
| 0041 | 0041 |   7..0 |[[magic_ability]]
| 0042 | 0042 |   7..0 |[[life_ability]]
| 0043 | 0043 |   7..0 |[[ocarina_round]]
| 0044 | 0044 |   7..0 |[[first_memory]]
| 0045
| 0046 | 0047 |  15..0 |[[memory_warp_point]]     | -o   | owl statues contact
| 0048 | 0048 |   7..0 |[[last_warp_point]]
| 0049
| 004A | 004B |  15..0 |[[scene_data_ID]]
| 004C | 005B | 127..0 |[[register_item]]         | -e   | C- and B-button icons
| 005C | 006B | 127..0 |[[register_item_pt]]
| 006C | 006D |  15..0 |[[equip_item]]            | -E   | sword and shield
| 006E | 006F
| 0070 | 0087 |        |[[item_register]] (items) | -I   | item subscreen table
| 0088 | 009F |        |[[item_register]] (masks) | -I   | mask collection
| 00A0 | 00B7 |        |[[item_count]]            | -i   | inventory (ammo)
| 00B8 | 00BB |  31..0 |[[non_equip_register]]    | -U   | equipment upgrades
| 00BC | 00BF |  31..0 |[[collect_register]]      | -q   | Quest Status flags
| 00C0 | 00C9 |        |[[key_compass_map]]       | -d   | dungeon equipment
| 00CA | 00D3 |        |[[key_register]]          | -k   | dungeon small keys
| 00D4 | 00DD |        |[[orange_fairy]]          | -f   | dungeon stray fairies
| 00DE | 00F5 |        |[[degnuts_memory_name]]
| 00F6 | 0EF7 |        | apparently unnamed
| 0EF8 | 0F5B |        |[[week_event_reg]]
| 0F5C | 0F5F |  31..0 |[[area_arrival]]
| 0F60 | 0F63 |  31..0 |[[cloud_clear]]
| 0F64 | 0FEB
| 0FEC | 0FF4 |        |[[numbers_table]]         | -l   | lottery ticket wins
| 0FF5 | 0FFA |  47..0 |[[kinsta_color_table]]
| 0FFB | 0FFF |  39..0 |[[bombers_aikotoba_table]]
| 1000 | 1001 |  15..0 |[[spot_no]]
| 1002 | 1003 |  15..0 |[[horse_x]]
| 1004 | 1005 |  15..0 |[[horse_y]]
| 1006 | 1007 |  15..0 |[[horse_z]]
| 1008 | 1009 |  15..0 |[[horse_a]]
| 100A | 100B |  15..0 |[[check_sum]]
| 100C | 138D
| 138E | 138F |  15..0 |[[check_sum]] (old storage)
| 1390 | 1FFF |        | reserved
