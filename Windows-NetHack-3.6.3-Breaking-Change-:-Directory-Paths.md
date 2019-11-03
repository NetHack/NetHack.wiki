# Overview

With the up coming release of NetHack 3.6.3 we are introducing a Windows Store based release of NetHack.  Due to limitations placed on Windows Store applications, we needed to revisit how we managed where NetHack accesses its various files and we have had to make several changes.  These changes are described below.

# Environment Variables

There are several environment variable that are used to help determine the directory paths.

* USERNAME - set by the system, example "Bob"
* SYSTEMDRIVE - set by the system, typically "C:"
* USERPROFILE - %SYSTEMDRIVE%\Users\%USERNAME%, example "C:\User\Bob"
* ALLUSERPROFILE - %SYSTEMDRIVE%\ProgramData, example "C:\ProgramData"

NOTE: Windows no longer will use the environment variables NETHACKDIR and HACKDIR.

# Known Locations

There are several known locations that are used as part of determining the set of default directory paths NetHack will use.

* EXECUTABLE_PATH - the directory that holds the executable
* PROFILE_PATH - %USERPROFILE%\NetHack, example "C:\User\Bob\NetHack"
* VERSIONED_PROFILE_PATH - %USERPROFILE%\NetHack, example "C:\User\Bob\NetHack\3.6"
* USER_DATA_PATH - %USERPROFILE%\AppData\Local\NetHack\3.6, example "C:\User\Bob\AppData\Local\NetHack\3.6"
* GLOBAL_DATA_PATH - %ALLUSERPROFILE%\NetHack\3.6, example "C:\ProgramData\NetHack\3.6"

# Default directory paths

The game uses many directory paths in order to work with various files during game play.  What follows are a description of these paths.

## SYSCONFDIR

The SYSCONFDIR directory path is used to find the "sysconf" file.  This path defaults to GLOBAL_DAT_PATH.

Upon game launch, the game will store the file "sysconf.template" in this directory.  This file is an example configuration file that the player can copy from.

Also upon launch, the game will write a default "sysconf" file to this directory if one does not exist.

## CONFIGDIR

The CONFIGDIR directory path is used to find the ".nethackrc" and "symbols" files.  This path defaults to PROFILE_PATH.

Upon game launch, the game will store the file ".nethackrc.template" and "symbols.template" in this directory.  These files are example files the player may copy from.

Also upon launch, the game will write a default ".nethackrc" and "symbols" file in this directory if they do not exist.

Also upon game launch, the game will replace the current "symbols" file with the latest "symbols.template" file if the template file is newer.  If the game replaces the "symbols" file, it will save a copy of the original "symbols" file to "symbols.save" in CONFIGDIR.

We expect the player to use the same configuration files across various versions of the game.

Proposed Changes:
* We currently are silent when performing the update to the symbols file.  We should at least tell the use that we replaced the symbols file and have saved off a copy of the original to "symbols.save".

## HACKDIR

The HACKDIR directory path is used to find the "symbols" file.  This path defaults to VERSIONED_PROFILE_PATH.  

Upon game launch, the game will copy the latest "Guidebook.txt", "opthelp" and "symbols.template" files to this directory for the player's use.

## SAVEDIR

The SAVEDIR directory path is where NetHack will store all saved game files.  This path defaults to USER_DATA_PATH.

## LEVELDIR

The LEVELDIR directory path is where NetHack will store the temporary level files during game play.  This path defaults to USER_DATA_PATH. 

## BONESDIR

The BONES directory path is where NetHack will store all bone files.  These files are by default shared among all the players on the machine.  This path defaults to GLOBAL_DATA_PATH.

## SCOREDIR

The SCOREDIR directory path is used by NetHack to stores files that are shared among all the players on the machine which record game results.  These files are named "record", "logfile" and "xlogfile".  This path defaults to GLOBAL_DATA_PATH.

## LOCKDIR

The LOCKDIR directory path is used internally by NetHack during game play to help manage game file access by multiple users playing on the same system.  This path defaults to GLOBAL_DATA_PATH.

## TROUBLEDIR

The TROUBLEDIR directory path is used by NetHack to write diagnostics to a file named "paniclog".  This file contains information about trouble the game was having during game play.  If the game crashes due to a "panic", the reason for the  panic will be saved to this file.  The TROUBLDIR path defaults to VERSIONED_PROFILE_PATH.

## DATADIR

The DATDIR directory path is used to find the various data files the game needs.  This path is set to EXECUTABLE_PATH and can not be changed.

# Environment variables

Upon game launch, NetHack will parse any options specified either by an environment variable.  This allows the player to override all the directory paths with the exception of SYSCONFDIR.

# Directory Overrides by .nethackrc

If the player has provided the .nethackrc configuration file, the player may override all directory paths except SYSCONFDIR.

Proposed changes to this behavior:
*  Do not allow the CONFIGDIR path to be changed.  Since we are parsing the config file, we should not allow changing its path.
* Do not allow the HACKDIR path to be changed.  Since we are parsing the config file which may require opening the symbols file, don't allow the HACKDIR path to be changed which is used to find the symbols file.
* Do not allow the TROUBLEDIR path to be changed.  Since we may encounter trouble during early game initialization, we should not be changing where we may store trouble diagnostics.


