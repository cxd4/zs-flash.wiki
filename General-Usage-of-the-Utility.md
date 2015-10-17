This game save data editor for _The Legend of Zelda:  Majora's Mask_ has always been a command-line application, ever since its first prototype back in March 2012.

##Example

Stopping time to a frozen state, _without using cheat codes_ (yes, just by editing the flash RAM) and renaming Link's file name, can be done with this single command for Microsoft Windows:
```batch
ZS.EXE "C:\Nemu64\Save\ZELDA MAJORA'S MASK.fla" -Z -3 -N 0x0103030701030307
```

Here, the syntax is self-explanatory.
* The file system locator (e.g., "C:\Program Files\...") for where the flash memory is stored is **always** the first parameter to `zs`.  Without a valid file path, nothing can work.
* Any number of optional flags may follow.  The `-Z 3` freezes time in Termina, as explained later.
* Another optional switch, `-N 0x0103030701030307`, changes Link's name to "13371337".

First, there are a number of helpful methods to simplify this command to the human mind.

### Option 1:  Drop the ".exe".

Ever since MS-DOS, even the non-Unix-based command shells by Microsoft have been sufficiently intelligent to recognize the process command without a necessary `.exe` or `.com` file extension.  Dropping this tidbit is shorter on text width, eases repeatability and helps migrate save-editing commands to other operating systems which do not share the concept of the EXE file extension.


Much shorter than the above command, is just to say this:
```batch
set SAVE_FILE="C:\Nemu64\Save\ZELDA MAJORA'S MASK.fla"
ZS.EXE %SAVE_FILE% -Z -3 -N 0x0103030701030307
```

This way, the command fits on the screen (and Notepad or whatever) more visibly.  This is especially helpful if the user has a preference to split the command into two, like this:
```batch
set SAVE_FILE="C:\Nemu64\Save\ZELDA MAJORA'S MASK.fla"
ZS.EXE %SAVE_FILE% -Z -3
ZS.EXE %SAVE_FILE% -N 0x0103030701030307
```
(Note that the second style is not quite recommended, however, for efficiency reasons.  In the short term, calling and re-allocating `zs.exe` only twice is not going to be noticeably slow, but it also multiplies the amount of access to the .FLA save file and may exponentiate the wear and tear of the computer's file system's lifespan.)