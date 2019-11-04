# Problem

When launching NetHack on windows, you see the error text "Some invalid directory locations were specified:" which is the followed by one or more of the following: leveldir, savedir, bonesdir, scoredir, lockdir.  This stops the game from launching.

# Cause

When the game is starting, it attempts to write into the directory paths that have been configured for the game.  If it fails to write into one or more of these directories, it will print out this message for the directories it was unable to write into.

# Solution

Make sure you are able to write into the directories that you have configured.

An install of NetHack will by default configure all the directories to be the same as the install folder.  If you are running into this message, then your install folder is likely not writable by the game.