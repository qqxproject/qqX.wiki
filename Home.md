# qqX - Quickemu Virtual Machine Manager 

## How to Install

qqX will work happily alongside quickgui or any quickemu shortcuts. But these are not necessary. 

Start from scratch. Or safely test out the qqX difference on your existing quickgui VM's  

- If you don't already have a standard Quickemu setup, start by installing that, complete with all its components and all its dependencies, as in the instructions on the [quickemu-project pages](https://github.com/quickemu-project/quickemu) . 
  
  You should be able to type `quickemu` at a command prompt and get the quickemu usage screen but from version 1.8 this is not essential.

  Manual installation of Quickemu to 'PATH' as in the case of some Host distros such as Fedora may now be omitted. 

- Download qqX. The latest release is available [here](https://github.com/TuxVinyards/qqX/releases/latest). You can also make your first download via the **code/clone** button. The 'dev' branch may be newer and may have the very latest tweaks and bug fixes too ...

  No other software, support structures or dependencies are needed.

Installing qqX will give you new display modes, utilities, optimizers and tools that can be used on any setup that you have already created.

### Now you are ready

- Extract the files & run the installer, usually right click, then run as program, or similar.

  Further notes are in the installer script itself. Users of "Non Filesystem Hierarchy Standard" OS's such as NixOS, in particular, should read these & the notes to [#1](https://github.com/TuxVinyards/qqX/issues/1) raised by @flexiondotorg

The installer needs a default VM folder:

- If you have existing *quickemu* virtual machines, start qqX and edit the settings file to point to where they are.

  ![copy location](https://github.com/TuxVinyards/qqX/assets/3956806/13ca993f-34aa-477a-878c-b859e5725c97)

- 'VMQs' is the standard default, in your Home folder, next to Downloads & Videos.

-  Moving or renaming the default folder can be easily done using your file manager. Start qqX and edit the settings to point to it.

- If this is a new setup, installing a basic Linux distro, one that you are familiar with perhaps, will tell you if your setup is okay.

When you know that everything is working correctly, you can start exploring ...

- An auto-detector will tell you when new qqX releases are available.

- The qqX installer can be used to _update, reinstall, uninstall or reconfigure_.

### Installation Tips

You can also open a terminal in the release folder & type `./qqX_setup_and_install`  Note the front `./`  Also note the file should already have execution permissions set. If not, use the right click file properties dialog to set them.

If you have downloaded both named files from the release tab, you can check the download by opening a terminal in the release's download folder and typing `sha256sum -c qqX-` "tab-key" `.s` "tab-key".

All folders can be easily moved around, _but_ make sure that they have their .conf file next to them. And make sure the _config internals_ point correctly. From version 1.7 onwards, there is now a handy move and rename tool to make this even easier still.

Multiple folders can help organise your distros. You can edit which VMs to show first in the general settings.

If you you are finding the interface a bit cramped, re-run the installer making sure to run the desktop part, rather than skipping, will allow you to tweak the terminal size. Remember of course that terminal window sizing is also affected by the (monospaced) font size. For fonts you may need to see your host distro control panel.

Please report any unnoticed errors. Also any difficulties you may have encountered. By using this software you become a valued member of the community and can help make this software better for others.

