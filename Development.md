### The code 

has been refactored on several occasions to make readability easier on notebooks and smaller height screens. Release 1.5.02, even with its new added features and script, was more compact and around 500 lines shorter. And release 1.7.01 is even more so... :rocket:

### Editing

When making clones of the repo to your local machine, you can easily run any new version of qqX directly from the working folder.

By default, a local script will pick up the main settings file at `~/.qqX` and automatically locate all your installed VMs.

It has recently been noticed that Gnome Text editor adds a lot of between line space. What used to be called 'leading'. `"editor.lineHeight": 1.6` should be now added to VS code configs to replicate more how general users might see code and to avoid too much empty space. This is not the case with all editors, for example 'Pluma' so greater that 1.6 max, to avoid giving over compacted views to others.

### Helper script 

Release 1.7 added a development script to qqX.system. Use 'qqX_copy_over' to easily update desktop installed versions of qqX with modified scripts and settings from your source folder. Edit the script to where your source is ...

This script is needed for working on mouse click desktop functions. If you copy this file onto your actual desktop, you can easily switch workspaces and run it when needed. You can also use it to optionally update your installed settings file.

1.8 adds a copy over for the builtins. If make changes to these, you will currently need to use the copy-over even if running the local development qqX. The same basically as the local version will still pick up the main settings. 

Work in progress ...  (now updated in 1.8.07) 

### Testing

qqX has several layers of backup and fail safe, however do backup critical VMs if tinkering with these systems.

Snapshot your VM's and check your work using varying flavours. Indispensable, of course.  It's what this whole project is about :rofl: 

### Roadmap 1.9

- In menu hot-swap of code base
- In menu select to boot from ISO
- Add Windows languages quickget options
- Add screen ratio WxH option
- Improve restart of partial downloads


### Future

Explore Windows WSL Hosting.  Mac Hosting may need too much work ... ??

Conversion between gnome boxes and other libVirt based Qemu VM's and quickemu is possibly on the the todo list

@HikariKnight has expressed interest in getting [quickpassthrough](https://github.com/HikariKnight/quickpassthrough) integrated