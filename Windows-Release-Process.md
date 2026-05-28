Here are the steps we use to build the Windows release package

1. Install Visual Studio 2026 Community Edition
2. Launch Visual Studio "**x64 Native Tools Command Prompt for VS 2026**", or "**arm64 Native Tools Command Prompt for VS 2026**" for Windows on an Arm processor.
3. In the command prompt run:
```
set ADD_CURSES=Y
cd sys\windows
nhsetup.bat
cd ..\..\src
nmake
```
