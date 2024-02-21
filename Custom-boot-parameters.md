### Making the process of tweaking complex Qemu commands into something relatively simple: 

qqX breaks the complex command up for you, to make it easy to edit. Feel free to use comments and blank lines as qqX will neatly put the command back together ready for use.

Run the VM in the boot mode required, eg sdl, spice etc. as normal. Using option [v] for verbose output is fine too. The VM doesn't actually have to boot at this stage.

Now open the VM folder. Option [f] in qqX will do this for you. The 'ShortArgs' file should be renamed as "Qemu_ShortArgs_Custom.txt" as in the screenshot below.

![short args to custom](https://github.com/TuxVinyards/qqX/assets/3956806/48b07d88-acce-488a-81d4-070085a72995)

Go to the place in the file that you want to tweak, for example MacOS video memory: 

![mac-vid-mem](https://github.com/TuxVinyards/qqX/assets/3956806/956644d4-f0d8-4ffe-9454-c40b166f7393)

(click on screenshots to see more detail)

Not all distros can be edited identically. qqX will have recorded what quickemu has computed what your specific distro normally requires.  MacOS only normally may use as little as 7Mb of graphics memory, so allocating 64Mb is normally sufficient. However, you may have different needs. Or maybe you just want to see what happens if you push the button ...

