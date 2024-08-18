## Tweaking the QuickEmu or the FreeBird code

See the notes at the end of the qqX settings file.

## GPU passthrough

If you have a separate graphics card, passthrough is technically possible and theoretically should improve performance. The methods are fairly standard but commands vary greatly from machine to machine. Advanced users only. Recommended guide [here](https://wiki.gentoo.org/wiki/QEMU/Options). Custom qqX boot sequences will probably required be needed ...

## Tweaking the Qemu commands 

qqX breaks the complex command up for you, to make it easy to edit. 

- Run the VM in the boot mode required, eg sdl, spice etc. as normal. Using option [v] for verbose output is fine too. The VM doesn't actually have to boot at this stage.

- From version 1.9.03 there is now an easy create (and delete) function, option [cc] in the utilities menu. 

Alternatively, open the VM folder. Option [f] in qqX will do this for you. The 'ShortArgs' file should be renamed as "Qemu_ShortArgs_Custom.txt" as in the screenshot below.

![short args to custom](https://github.com/TuxVinyards/qqX/assets/3956806/48b07d88-acce-488a-81d4-070085a72995)

Go to the place in the file that you want to tweak. 

In this (no longer necessary) example we use MacOS video memory: 

![mac-vid-mem](https://github.com/TuxVinyards/qqX/assets/3956806/956644d4-f0d8-4ffe-9454-c40b166f7393)

![mac-vid-mem-zoom](https://github.com/TuxVinyards/qqX/assets/3956806/535b40cb-5c73-48fa-9d10-597fefb05e8a)

Not all distros can be edited identically and qqX will have recorded what quickemu has computed what your specific distro normally requires.

These edits to MacOS graphics have been _superseded_ in qqX release 1.8.07

Feel free to use comments and blank lines as qqX will neatly put the command back together ready for use.

Returning to qqX, new menu items will appear after the screen refreshes.

![custom menu std](https://github.com/TuxVinyards/qqX/assets/3956806/ec492537-e7c9-4152-bbb4-7da1c52f2623)

Use [qd] to take you to the qemu docs if you need to check on things.  Searching the 'Invocation' page using Crtl-f is a good way to start.

If you get things wrong and Qemu issues out errors, then qqX will highlight this for you and you can view these using the [ql] option. 

![ql-error-screen](https://github.com/TuxVinyards/qqX/assets/3956806/0c567c80-024e-4b4a-a073-79dfb7478756)

Added 'x' > `vgamem_mb=512x` 


