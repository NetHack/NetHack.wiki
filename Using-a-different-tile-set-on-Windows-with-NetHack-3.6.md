The following steps can be used to specify a different tile set for NetHack 3.6 to use.

You will need to obtain a bitmap file of the tile set authored for NetHack 3.6.  This file can be anywhere on your computer.  Below, we will assume the file is placed at ```c:\Users\bart\NetHack\tiles.bmp```.

Locate your **.nethackrc** file that is being used by the game.  The folder path containing **.nethackrc** can be found in game by using the options command **O**.  Type in the options command and locate the entry for **configdir** which is found close to the end of the options list.  The **configdir** string is the path to the folder containing **.nethackrc**.

Edit the **.nethackrc** file and specify the full path to the tile bitmap file and the size of tiles.  To do so, add the following lines:
```
OPTIONS=tile_file:c:\Users\bart\NetHack\tiles.bmp
OPTiONS=tile_width:32,tile_height:32
```
