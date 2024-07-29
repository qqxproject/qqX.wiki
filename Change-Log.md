## Changes

Other than in the home page news or development/roadmap sections:

### 1.9.02

Moves the builtins up to 4.9.6 level and adds source code hotswaps

### 1.9.03 

Gives the ability to mount 'live boot' ISO's and to boot from them.

Settings file now has contents list

### 1.8.07 built-ins

HomeBird: based on Quickemu and Quickget code from May 2nd.

FreeBird: based on Quickemu from May 2nd but with end of May MacOS tweaks and Quickget from pre-release 4.9.5 main branch

FreeSpirit: has the newer 4.9.5 code for Quickemu as well as the FreeBird changes.

For the MacOS tweaks see [here](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777) and [here](https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687)

### 1.7.04

- Adds a few fixes and tweaks for workability with the pending new quickemu release

### 1.7.03

- added a handy distro rename function to take the errors and tedium from .conf edits when upgrading to new releases
- also added detection improvements for the Gnome 45 text editor and a few minor general tweaks

### 1.7.02

- fixed the Fedora 39 coreutils/tail error.

### 1.7.01

- Lots of new features: 
- 5 plus interface selection and UI tweaks
- more right mouse click functions
- install clicked iso etc -
- enhanced boot vars refresh function 
-  minor bug  fixes  and enhancements
-  fix for the quickemu number 4.9.2 glitch
-  improved module logic 
-  removal of legacy qwrap/qmod code

### 1.6.02 

Introduced custom boot parameters and the ability to run Arm64, Risc-V +

Also added some UI tweaks and a couple of minor bug fixes.

### 1.6.01 

Was functionally the same as 1.5 but separated the main script up into more workable sections

### 1.5.02 

Introduced several new features:

- Refactored code is now more small screen friendly.

- VM selector shows if the distro is live boot or installed.

- Quickget interface gives alphabetical zooming into list sections.

- GL graphics on/off toggle - Handy for basic distros.

- Qemu message suppression - Individual VM or Global.

- Use the Github **code/clone** button for the very latest tweaks & bug fixes (if needed).

- The program's built-in downloader will neatly place releases into their own special sub-folder.

### Older

There have been a few minor point releases to improve installation on non-standard systems.  

Handling of the new 3 dot quickemu release number has been sorted.

Running of quickget when a zsync live distro had been previously selected has been fixed.

Updates are now tidied into their own specific folders

Tune up auto guidance has been improved.

Qemu-img changing its disksize reporting has been sorted.

Creation of first time snapshots has now been fixed.  

Same with no-start new distros from the config wizard not adding 'G' to the ram= line.  

The way qqX picks up the settings file has been changed to make it easier for forks and branches to be tested and developed. :rocket:

New release 1.4.1 :christmas_tree: had lots of minor improvements plus introduced @zen0bit's URL checking. There was also a neat no-hang browser for opening for OS Home Pages and several under the hood changes in readiness for release 1.5 in the new year.

Release 1.4.5 was semi interim to 1.5.  As previously, it had yet more improvements but several small new features also made their way in, hence the number jump.

Of major importance were two hot fixes for QEMU issues.  One is 'hpet' deprecated code warning. The other is a fix for the recent and recurring 'smartcard problem' [#888](https://github.com/quickemu-project/quickemu/issues/888) and [#717](https://github.com/quickemu-project/quickemu/issues/717) that can affect some distros. Both of these fixes can be toggled from the main settings menu.

Minor pull requests are welcome, as are issues. If qqX is not working, then say so.
