# qqX - Quickemu Virtual Machine Manager 

Normal standards compliant [Linux](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) is generally expected.  Users of "Non Filesystem Hierarchy Standard" OS's such as NixOS, should view the installer script & read issue [#1](https://github.com/TuxVinyards/qqX/issues/1)

Installation on Windows hardware has now been partly implemented via the WSL Linux Subsystem with support being hopefully in an upcoming release.

Running on physical MacOS Hosts is unfortunately not supported at present, due to BSD variances.


## How to Install

Start from scratch. Or safely test out the qqX difference on your existing VM's.

- From version 1.8 onwards, the installation of quickemu is not essential. However, the easiest route to installing all the necessary components and dependencies is to just follow the standard Quickemu setup, as in the instructions on the [quickemu-project pages](https://github.com/quickemu-project/quickemu/wiki/01-Installation)

- In the case of some host distros, such as **Fedora**, manual installation of quickemu to 'PATH' may now be omitted. 

  **Manjaro** (arch) users need only install 'qemu-desktop' and 'spice-gtk' then 'qqX' 

  Other **Arch** users should be able to do similar. '**Minimal**' based distro versions may require 'jq' and 'bc'.

  Solus currently won't run quickemu in UEFI mode, so no Windows 11 for now. See repo issue [here](https://github.com/getsolus/packages/issues/3487)

  qqX has been designed to work happily alongside quickgui or any quickemu shortcuts, if you already have them.

- Download qqX. The latest release is available [here](https://github.com/TuxVinyards/qqX/releases/latest). You can also make your first download via the **code/clone** button. The 'dev' branch may be newer and may have the very latest tweaks and bug fixes too ...

  No further software, support structures or dependencies should be needed.

### Now you are ready

- Extract the qqX files & run the installer, usually by right click, then run as program, or similar.

  Or in the folder > right click > open in terminal >  type "./qqX_setup_and_install"   (note prefix ./)

  Further notes are in the installer script itself.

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

