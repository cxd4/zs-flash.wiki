## Significance
`player_name` is the game code's identifier for Link's name as seen in the file select screen and when being referred to by another in-game character.

## Syntax
* `zs $filepath -N` -- Prints the current value from the file data.
* `zs $filepath -N (uint64_t)` -- Interprets the extra string parameter as an unsigned hexadecimal (with or without the case-insensitive `0x` prefix) and stores the resulting integer to the relevant bits, if said integer falls within the range of values representable by a zero-extended double-word in MIPS (0 <= x <= `FFFF FFFF FFFF FFFF`).

## Example Inputs
```
zs $filepath -N 0000000001030307 # changes Link's name to "00001337"
zs $filepath -N 0x01030307 # same as above, due to zero-extension
zs $filepath -N 0X1030307 # again, same as above
zs $filepath -N 010303073E3E3E3E # "1337" (Note:  3E differs on JAP ROMs.)
zs $filepath -N 151217143E3E3E3E # USA/EUR only:  "LINK"
zs $filepath -N B6B3B8B5DFDFDFDF # JAP only:  "LINK"
```

## Notes
Be very careful with this command.  The utility requires a hexadecimal, rather than simply writing a text string, because of multiple complications with offering automatic translation (e.g., ASCII versus Unicode versus UTF for Japanese kana character code points and differing code points for the Latin character set between the USA/EUR and JAP releases).  Also, note that `0x00` is the code point for the character `0` instead of a null byte or a space, so simply passing `0x01030307` will result in Link being named "00001337", not "1337".

Link's name can store a maximum of only 8 characters.  If fewer characters are desired, use spaces to "null-terminate" the name string, as there is no null byte in the character set outlined in the below table.

The only characters whose code points are universal to all releases of the game are decimal digit characters:  `0123456789`.  Anything else requires consideration of which version of the game is played.

| Hex | EUR | USA | JAP |
| ---:| --- | --- | --- |
|  00 | 0   | 0   | 0   |
|  01 | 1   | 1   | 1   |
|  02 | 2   | 2   | 2   |
|  03 | 3   | 3   | 3   |
|  04 | 4   | 4   | 4   |
|  05 | 5   | 5   | 5   |
|  06 | 6   | 6   | 6   |
|  07 | 7   | 7   | 7   |
|  08 | 8   | 8   | 8   |
|  09 | 9   | 9   | 9   |
|  0A | A   | A   | あ a
|  0B | B   | B   | い i
|  0C | C   | C   | う u
|  0D | D   | D   | え e
|  0E | E   | E   | お o
|  0F | F   | F   | か ka
|  10 | G   | G   | き ki
|  11 | H   | H   | く ku
|  12 | I   | I   | け ke
|  13 | J   | J   | こ ko
|  14 | K   | K   | さ sa
|  15 | L   | L   | し si
|  16 | M   | M   | す su
|  17 | N   | N   | せ se
|  18 | O   | O   | そ so
|  19 | P   | P   | た ta
|  1A | Q   | Q   | ち ti
|  1B | R   | R   | つ tu
|  1C | S   | S   | て te
|  1D | T   | T   | と to
|  1E | U   | U   | な na
|  1F | V   | V   | に ni
|  20 | W   | W   | ぬ nu
|  21 | X   | X   | ね ne
|  22 | Y   | Y   | の no
|  23 | Z   | Z   | は ha
|  24 | a   | a   | ひ hi
|  25 | b   | b   | ふ hu
|  26 | c   | c   | へ he
|  27 | d   | d   | ほ ho
|  28 | e   | e   | ま ma
|  29 | f   | f   | み mi
|  2A | g   | g   | む mu
|  2B | h   | h   | め me
|  2C | i   | i   | も mo
|  2D | j   | j   | や ya
|  2E | k   | k   | ゆ yu
|  2F | l   | l   | よ yo
|  30 | m   | m   | ら ra
|  31 | n   | n   | り ri
|  32 | o   | o   | る ru
|  33 | p   | p   | れ re
|  34 | q   | q   | ろ ro
|  35 | r   | r   | わ wa
|  36 | s   | s   | を wo
|  37 | t   | t   | ん n
|  38 | u   | u   | ぁ (small a)
|  39 | v   | v   | ぃ (small i)
|  3A | w   | w   | ぅ (small u)
|  3B | x   | x   | ぇ (small e)
|  3C | y   | y   | ぉ (small o)
|  3D | z   | z   | っ (small tu)
|  3E | SPC | SPC | ゃ (small ya)
|  3F | -   | -   | ゅ (small yu)
|  40 | .   | .   | ょ (small yo)
|  41 | :   | :   | ???
|  42 | À   |    |    |
|  43 | Á   |    |    |
|  44 | Â   |    |    |
|  45 | Ä   |    |    |
|  46 | Ç   |    |    |
|  47 | È   |    |    |
|  48 | É   |    |    |
|  49 | Ê   |    |    |
|  4A | Ë   |    |    |
|  4B | Ì   |    |    |
|  4C | Í   |    |    |
|  4D | Î   |    |    |
|  4E | Ï   |    |    |
|  4F | Ñ   |    |    |
|  50 | Ò   |    |    |
|  51 | Ó   |    |    |
|  52 | Ô   |    |    |
|  53 | Ö   |    |    |
|  54 | Ù   |    |    |
|  55 | Ú   |    |    |
|  56 | Û   |    |    |
|  57 | Ü   |    |    |
|  58 | ß   |    |    |
|  59 | à   |    |    |
|  5A | á   |    |    |
|  5B | â   |    |    |
|  5C | ä   |    |    |
|  5D | ç   |    |    |
|  5E | è   |    |    |
|  5F | é   |    |    |
|  60 | ê   |    |    |
|  61 | ë   |    |    |
|  62 | ì   |    |    |
|  63 | í   |    |    |
|  64 | î   |    |    |
|  65 | ï   |    |    |
|  66 | ñ   |    |    |
|  67 | ò   |    |    |
|  68 | ó   |    |    |
|  69 | ô   |    |    |
|  6A | ö   |    |    |
|  6B | ù   |    |    |
|  6C | ú   |    |    |
|  6D | û   |    |    |
|  6E | ü   |    |    |
|  6F | ¡   |    |    |
|  70 | ¿   |    |    |
|  71 | ª   |    |    |
|  72 |    |    |    |
|  73 |    |    |    |
|  74 |    |    |    |
|  75 |    |    |    |
|  76 |    |    |    |
|  77 |    |    |    |
|  78 |    |    |    |
|  79 |    |    |    |
|  7A |    |    |    |
|  7B |    |    |    |
|  7C |    |    |    |
|  7D |    |    |    |
|  7E |    |    |    |
|  7F |    |    |    |
|  80 |    |    |    |
|  81 |    |    |    |
|  82 |    |    |    |
|  83 |    |    |    |
|  84 |    |    |    |
|  85 |    |    |    |
|  86 |    |    |    |
|  87 |    |    |    |
|  88 |    |    |    |
|  89 |    |    |    |
|  8A |    |    |    |
|  8B |    |    |    |
|  8C |    |    |    |
|  8D |    |    |    |
|  8E |    |    |    |
|  8F |    |    |    |
|  90 |    |    |    |
|  91 |    |    |    |
|  92 |    |    |    |
|  93 |    |    |    |
|  94 |    |    |    |
|  95 |    |    |    |
|  96 |    |    |    |
|  97 |    |    |    |
|  98 |    |    |    |
|  99 |    |    |    |
|  9A |    |    |    |
|  9B |    |    |    |
|  9C |    |    |    |
|  9D |    |    |    |
|  9E |    |    |    |
|  9F |    |    |    |
|  A0 |    |    |    |
|  A1 |    |    |    |
|  A2 |    |    |    |
|  A3 |    |    |    |
|  A4 |    |    |    |
|  A5 |    |    |    |
|  A6 |    |    |    |
|  A7 |    |    |    |
|  A8 |    |    |    |
|  A9 |    |    |    |
|  AA |    |    |    |
|  AB |    |    | A   |
|  AC |    |    | B   |
|  AD |    |    | C   |
|  AE |    |    | D   |
|  AF |    |    | E   |
|  B0 |    |    | F   |
|  B1 |    |    | G   |
|  B2 |    |    | H   |
|  B3 |    |    | I   |
|  B4 |    |    | J   |
|  B5 |    |    | K   |
|  B6 |    |    | L   |
|  B7 |    |    | M   |
|  B8 |    |    | N   |
|  B9 |    |    | O   |
|  BA |    |    | P   |
|  BB |    |    | Q   |
|  BC |    |    | R   |
|  BD |    |    | S   |
|  BE |    |    | T   |
|  BF |    |    | U   |
|  C0 |    |    | V   |
|  C1 |    |    | W   |
|  C2 |    |    | X   |
|  C3 |    |    | Y   |
|  C4 |    |    | Z   |
|  C5 |    |    | a   |
|  C6 |    |    | b   |
|  C7 |    |    | c   |
|  C8 |    |    | d   |
|  C9 |    |    | e   |
|  CA |    |    | f   |
|  CB |    |    | g   |
|  CC |    |    | h   |
|  CD |    |    | i   |
|  CE |    |    | j   |
|  CF |    |    | k   |
|  D0 |    |    | l   |
|  D1 |    |    | m   |
|  D2 |    |    | n   |
|  D3 |    |    | o   |
|  D4 |    |    | p   |
|  D5 |    |    | q   |
|  D6 |    |    | r   |
|  D7 |    |    | s   |
|  D8 |    |    | t   |
|  D9 |    |    | u   |
|  DA |    |    | v   |
|  DB |    |    | w   |
|  DC |    |    | x   |
|  DD |    |    | y   |
|  DE |    |    | z   |
|  DF |    |    | SPC |

## Relevant Bits
file[0x002C:0x0033]63..0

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