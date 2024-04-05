The code has been refactored on several occasions to make readability easier on notebooks and smaller height screens. Release 1.5.02, even with its new added features and script, is more compact and around 500 lines shorter. And release 1.7.01 is even more compact... :rocket:

When making clones of the repo to your local machine, you can easily run any new version of qqX directly from the working folder.

By default, a local script will pick up the main settings file at `~/.qqX` and automatically locate all your installed VMs.

Release 1.7 also added a development helper script to qqX.system. Use 'qqX_copy_over' to easily update desktop installed versions of qqX with modified scripts and settings from your source folder. 

This script is needed for working on mouse click desktop functions. If you copy this file onto your actual desktop, you can easily switch workspaces and run it when needed. You can also use it to optionally update your installed settings file.

qqX has several layers of backup and fail safe, however do backup critical VMs if tinkering with these systems. If making radical changes, test out your work inside a previously snap-shotted VM.  

VMs of varying flavours are indispensable for testing, of course ...