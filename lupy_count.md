## Significance
`lupy_count` is the game code's identifier for how many rupees Link has.

## Syntax
* `zs $filepath -r` -- Prints the current value from the file data.
* `zs $filepath -r (int16_t)` -- Interprets the extra string parameter as a whole number (any base) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a sign-extended halfword in MIPS (-32768 <= x <= +32767).

## Example Inputs
```
zs $filepath -r 0 # flat broke
zs $filepath -r 99 # enough to fill the Child's Wallet
zs $filepath -r 200 # enough to fill the Adult's Wallet
zs $filepath -r 500 # enough to fill the Giant's Wallet
zs $filepath -r 32767 # Who cares about wallets anyway?
```

## Notes

Cannot seem to remember what happens if a negative amount of rupees is specified.

## Relevant Bits
file[0x003A:0x003B]15..0

## Derived Cheat Codes

|   GameShark   |  ROM Version  |
| ------------- |:------------- |
| 811EF49A ???? | JAP (1.0)     |
|               | JAP (1.1)     |
|               | JAP (GC)      |
|               | USA (preview) |
| 811EF6AA ???? | USA           |
| 811ED86A ???? | USA (GC)      |
|               | EUR (1.0)     |
| 811E6F2A ???? | EUR (1.1)     |
|               | EUR (GC)      |
|               | EUR (debug)   |