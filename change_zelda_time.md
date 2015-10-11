## Significance
`change_zelda_time` is the game code's identifier for the vector (+/-) time rate acceleration in Termina.

## Syntax
* `zs $filepath -Z` -- Prints the current value from the file data.
* `zs $filepath -Z (int16_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a sign-extended halfword in MIPS (-32768 <= x <= +32767).

## Example Inputs
```
zs $filepath -Z +2 # original clock speed, before ever playing the Song of Time
zs $filepath -Z  0 # normal clock speed
zs $filepath -Z -2 # clock speed from the Inverted Song of Time to slow time
zs $filepath -Z -3 # Time is frozen:  You have infinite time.
zs $filepath -Z -4 # Time is receding backwards (i.e., in reverse) very slowly.
zs $filepath -Z -5 # Time is moving backwards even faster....
```

## Notes

Every time you play the Song of Time to save the game and go back to the Dawn of the First Day, this field is reset to what becomes normal clock speed.  For this reason, it's noticeable that the flow of time is highly and unusually fast when first starting out in the game before even recovering the Ocarina of Time.  Still, editing this part of the save file to have an unusual clock speed (such as no time movement at all:  -3) and then loading the save file through the game will prove to be successful, with or without the application of owl statues to save instead.

Note that if you set the time rate to something less than -3, time flows backwards.  This will not have the effect one might expect:  It will not move backwards from 12 PM noon of the Second Day, to 6 AM in the morning of the previous day; it will just advance forward to the next 1st/2nd/Final day/night cycle once the hour of time has rewound far enough.

## Relevant Bits
file[0x0014:0x0017]31..0 (zero- or sign-extended storage of the relevant 16-bit value)  
file[0x0016:0x0017]15..0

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