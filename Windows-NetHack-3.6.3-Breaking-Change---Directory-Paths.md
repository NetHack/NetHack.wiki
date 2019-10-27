# Overview

With NetHack 3.6.3 we are introducing a Windows Store based release of NetHack.  Due to limitations placed on Windows Store applications, we needed to revisit how we managed where NetHack accesses its various files and we have had to make several changes.  These changes are described below.

## Environment Variables

There are several environment variable that are used to help determine the directory paths.

* NETHACKDIR - optionally defined by user
* HACKDIR - optionally defined by user and only used if NETHACKDIR is not defined
* USERNAME - set by the system, example "Bob"
* SYSTEMDRIVE - set by the system, typically "C:"
* USERPROFILE - %SYSTEMDRIVE%\Users\%USERNAME%, example "C:\User\Bob"
* ALLUSERPROFILE - %SYSTEMDRIVE%\ProgramData, example "C:\ProgramData"
* COMMONPROGRAMFILES - %SYSTEMDRIVE%\Program Files\Common Files, example "C:\Program Files\Common Files"

## Known Locations

There are several known locations that are used as part of determining the set of default directory paths NetHack will use.

* EXECUTABLE_PATH - the directory that holds the executable
* PROFILE_PATH - %USERPROFILE%\NetHack
* USER_DATA_PATH - %USERPROFILE%\AppData\Local\NetHack, example "C:\User\Bob\AppData\Local\NetHack"
* GLOBAL_DATA_PATH - %ALLUSERPROFILE%\NetHack, example "C:\ProgramData\NetHack"
* HACK_PATH - NETHACKDIR if defined otherwise HACKDIR if defined otherwise EXECUTABLE_PATH
* SYSCONF_PATH - COMMONPROGRAMFILES\NetHack if folder exists otherwise HACK_PATH

## Default directory paths

The following are the default values set for the various directory paths defined by the game.  These default values can be changed (please see the NetHack documentation for more details on how to override these default values).

* LEVELDIR - USER_DATA_PATH
* SAVEDIR - USER_DATA_PATH
* BONESDIR - GLOBAL_DATA_PATH
* DATADIR - EXECUTABLE_PATH
* SCOREDIR - GLOBAL_DATA_PATH
* LOCKDIR - GLOBAL_DATA_PATH
* CONFIGDIR - PROFILE_PATH 
* HACKDIR - HACK_PATH 
* TROUBLEDIR - HACK_PATH
* SYSCONFDIR - SYSCONF_PATH