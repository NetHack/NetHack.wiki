Here are the steps we use to build the Windows release package

1. Install Visual Studio 2019 Community Edition
2. Launch Visual Studio "x64_x86 Cross Tools Command Prompt for VS 2019"
3. ```set ADD_CURSES=Y```
4. ```set PDCURSES_TOP=..\..\pdcurses```
5. ```cd sys\winnt```
6. ```nhsetup.bat```
7. ```cd ..\..\src```
8. ```nmake install```

