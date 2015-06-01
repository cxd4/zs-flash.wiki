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

### Data Structure in each 4096-Byte Section ###
* `0x0000:0x0003` 31..0:  [[scene_no]]
* `0x0004:0x0004` 7..0:  currently worn mask (-m, [[player_mask]])
* `0x0005:0x0005` 7..0:  [[opening_flag]]
* `0x0006:0x0006`:  unknown
* `0x0007:0x0007` 7..0:  [[link_age]]
* `0x0014:0x0017` 31..0:  [[change_zelda_time]]
* `0x0018:0x001B` 31..0:  [[totalday]]
* `0x001C:0x001F` 31..0:  [[eventday]]
* `0x0020:0x0020` 7..0:  [[player_character]]
* `0x0021:0x0021` 7..0:  [[spring_flag]]
* `0x0022:0x0022` 7..0:  [[bell_flag]]
* `0x0023:0x0023`:  unknown
* `0x0024:0x0029` 47..0:  [[newf]]
* `0x002A:0x002B` 15..0:  [[savect]]
* `0x002C:0x0033` 63..0:  [[player_name]]
* `0x0034:0x0035` 15..0:  [[max_life]]
* `0x0036:0x0037` 15..0:  [[now_life]]
* `0x0038:0x0038` 7..0:  [[magic_max]]
* `0x0039:0x0039` 7..0:  [[magic_now]]
* `0x003A:0x003B` 15..0:  [[lupy_count]]
* `0x003C:0x003D` 15..0:  [[long_sword_hp]]
* `0x003E:0x003F` 15..0:  [[navi_timer]]
* `0x0040:0x0040` 7..0:  [[magic_mode]]
* `0x0041:0x0041` 7..0:  [[magic_ability]]
* `0x0042:0x0042` 7..0:  [[life_ability]]
* `0x0043:0x0043` 7..0:  [[ocarina_round]]
* `0x0044:0x0044` 7..0:  [[first_memory]]
* `0x0046:0x0047` 15..0:  [[memory_warp_point]]
* `0x0048:0x0048` 15..0:  [[last_warp_point]]
* `0x0049:0x0049`:  unknown
* `0x004A:0x004B` 15..0:  [[scene_data_ID]]
* `0x004C:0x005B` 127..0:  [[register_item]]
* `0x005C:0x006B` 127..0:  [[register_item_pt]]
* `0x0070:0x0087`:  [[item_register]] (inventory table, items)
* `0x0087:0x009F`:  [[item_register]] (inventory_table, masks)
* `0x00A0:0x00B7`:  [[item_count]]
* `0x00B8:0x00BB` 31..0:  [[non_equip_register]]
* `0x00BC:0x00BF` 31..0:  [[collect_register]]
* `0x00C0:0x00C9`:  [[key_compass_map]]
* `0x00CA:0x00D3`:  [[key_register]]
* `0x00D4:0x00DD`:  [[orange_fairy]]
* `0x00DE:0x00F5`:  [[degnuts_memory_name]]
* `0x0EF8:0x0F5B`:  [[week_event_reg]]
* `0x0F5C:0x0F5F` 31..0:  [[area_arrival]]
* `0x0F60:0x0F63` 31..0:  [[cloud_clear]]
* `0x0FEC:0x0FF4`:  [[numbers_table]]
* `0x0FF5:0x0FFA` 47..0:  [[kinsta_color_table]]
* `0x0FFB:0x0FFF` 39..0:  [[bombers_aikotoba_table]]
* `0x1000:0x1001` 15..0:  [[spot_no]]
* `0x1002:0x1003` 15..0:  [[horse_x]]
* `0x1004:0x1005` 15..0:  [[horse_y]]
* `0x1006:0x1007` 15..0:  [[horse_z]]
* `0x1008:0x1009` 15..0:  [[horse_a]]
* `0x100A:0x100B` 15..0:  [[check_sum]]
* `0x138E:0x138F` 15..0:  [[check_sum]] (old storage in Japanese releases)
* `0x1390:0x1FFF`:  reserved (no known breakpoints on read or write)
