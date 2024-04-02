### Command Line

qqX is intended to be mainly run via its menus. 

A specific distro maybe started directly from the terminal, or more generally by just typing "qqX" 

The command line API been limited to basic functions only.  Type "qqX --help" at the terminal prompt for more details.

### Mouse 

Various functions and routines may be started by mouse. Some will be present from the initial installation, some will need to be set up.

![right-click-iso](https://github.com/TuxVinyards/qqX/assets/3956806/9afe3d57-a92a-4a8c-8ea5-2e0ebe2a3d54)

Different file managers and distros will present things differently. In Mate, above, the right click options are clear, on first click. With Gnome 3 you will need to open the 'open with' sub-menu first.

![gnome-right-click](https://github.com/TuxVinyards/qqX/assets/3956806/3ccde83e-c344-4794-ba6c-538012c15920)

This function should auto-install, including the update from version 1.6 which will run the desktop reconfigure routine.

![gnome-right-click-2](https://github.com/TuxVinyards/qqX/assets/3956806/004aa2cf-107c-4bf6-b579-2ec670e96e49)

### ISO

Right clicking on a ISO file will allow the installation of a new Linux distribution

### Qcow2

Right clicking on Qemu disk drives will give a quick view of the content and of their health status.  This works for GnomeBoxes / VirtManager disks too, although they cannot be run or converted to Quickemu method.  Certainly, at present.

### .conf files

Left clicking / double clicking on Quickemu configuration files will bring up the launch menu to that particular distro, providing that the config has been edited to qqX from quickemu.

Right clicking requires manual associating. It should be recognised that the .conf files are coded as plain text.  If you associate .conf files to qqX this will also associate ordinary text files.

However, this association can be beneficial as it will allow non-modified standard quickemu configs to be opened. 

To mitigate further problems, qqX will detect if the file is simple text or a configuration.  In the case of plain text, quick handy text view will be offered.

To disassociate .conf files, the usual common procedure is to right click and go to properties where some kind of menu will be offered.





