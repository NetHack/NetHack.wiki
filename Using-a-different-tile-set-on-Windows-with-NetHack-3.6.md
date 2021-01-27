# Using a different tile set on Windows with NetHack 3.6

Locate your **.nethackrc** file that is being used by the game.  The folder containing **.nethackrc** can be seen by using the options command, **O**, scrolling to the end and looking at the string for **leveldir**.

In the **.nethackrc** file, add the following lines specifying the full path to the tile bitmap file and the size of tiles:
```
OPTIONS=tile_file:c:\Users\bart\NetHack\tilefilename.bmp
OPTiONS=tile_width:32,tile_height:32
```
