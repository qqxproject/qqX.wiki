### The code 

has been refactored on several occasions to make readability easier on notebooks and smaller height screens. Release 1.5.02, even with its new added features and script, was more compact and around 500 lines shorter. And release 1.7.01 is even more so... :rocket:

### Editing

When making clones of the repo to your local machine, you can easily run any new version of qqX directly from the working folder.

By default, a local script will pick up the main settings file at `~/.qqX` and automatically locate all your installed VMs.

### Helper script 

Release 1.7 added a development script to qqX.system. Use 'qqX_copy_over' to easily update desktop installed versions of qqX with modified scripts and settings from your source folder. Edit the script to where your source is ...

This script is needed for working on mouse click desktop functions. If you copy this file onto your actual desktop, you can easily switch workspaces and run it when needed. You can also use it to optionally update your installed settings file.

1.8 adds a copy over for the builtins. If make changes to these, you will currently need to use the copy-over even if running the local development qqX. The same basically as the local version will still pick up the main settings. Work in progress ...

### Testing

qqX has several layers of backup and fail safe, however do backup critical VMs if tinkering with these systems.

Snapshot your VM's and check your work using varying flavours. Indispensable, of course.  It's what this whole project is about :rofl: 

### Roadmap 1.8  

Done: Some kind of 'community' release/pre-release of quickemu. :rocket: 

Take the huge stack of PR's that have been made, put them all together and bundle them up, using qqX as a packaging medium.

### Future

Conversion between gnome boxes and other libVirt based Qemu VM's and quickemu is currently on the the todo list for version 2 (?)

@HikariKnight has expressed interest in getting [quickpassthrough](https://github.com/HikariKnight/quickpassthrough) integrated