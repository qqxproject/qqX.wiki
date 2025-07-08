# Release Highlights

## Downstream fixes for Quickemu

Available via qqX's [freebird](https://github.com/TuxVinyards/qqX/wiki/FreeBird) or in the qqX code itself

- The July 2025 release features a huge new upgrade for QuickGet > fixes and sorts about 20 distros

- The use of [floatversion](https://github.com/TuxVinyards/floatversion) allows multiple distro downloads not available in Quickemu

Whilst July 2024

- Fixes problems causing Intel processors to run MacOS very slowly

- Fixes the problem where telescoped/nested VM grind to a halt

- Windows language fixes mean that [all](https://github.com/quickemu-project/quickemu/issues/1113)  the downloads work, not just English

And March 2025

- Fixes the Quickemu Windows Installer issue [#1475](https://github.com/quickemu-project/quickemu/issues/1475)

## Release Detail

[Notes on Latest Release](#latest) << here

### Release 1.11

@ Nov 27th - 1.11.0.2

- New feature [_mounting of qcow2 drives in a file manager_](https://github.com/TuxVinyards/qqX/wiki/Disks-and-Resizing#other-tools)

### Release 1.12

@ Feb 23 - 1.12.0

- Distro storage size analysis and size disparity checks

![new size-ui](https://github.com/user-attachments/assets/0df37ca8-b4c1-4af8-a883-82ef60744649)

- And extended **stop, start and resume** for downloads

![stop-start-resume](https://github.com/user-attachments/assets/d710f47f-a2b9-4bda-beda-5f5290dfad52)

@ March 14 - 1.12.01

- [Downstream fix for the Quickemu Windows Installer issue #1475](https://github.com/quickemu-project/quickemu/issues/1475)

- [Windows Installer walk-tru](https://github.com/TuxVinyards/qqX/wiki/Windows-OS) in the qqX wiki

@ March 28 - 1.12.02

- Distro finder for searching large distro collections

@ April 17 - 1.12.04

- Upgrades [floatversion](https://github.com/TuxVinyards/floatversion) to 1.4.01

And updates Quickget with _downstream_ distro fixes for:

- AntiX, Freedos, Garuda, Kolibri, Oracle, Parrot Sec, PC Linux

@ Apr 25 - 1.12.05

- Adds upstream fix for Bazzite

Plus downsteam fixes for :

- Fedora 42 KDE, VanillaOS, VX

@ May 2 - 1.12.06

- Adds fixes for QuickEmu and new Qemu version 10.0.0
- Improves UI for dependency checker

@ May 2 - 1.12.07

- Adds several downstream fixes: Solus, Parrot, Sparky
- Adds Nobara and a few UI improvents

## Latest

@ July 6 -1.13.01

- Huge new upgrade for QuickGet, adds [Mods overlay script](https://github.com/TuxVinyards/qqX/commit/f7d19b454fcabeff99aa9c5d5c3371e571e344c8) making for much easier downstream fixes
- and for easier community contributions.
- Fixes and sorts no less than 26 distros (see commits list from june 4th to july 6th for full details)

- In reverse commit order: AnduinOS, BlueStar, Fedora, NixOS, ClearLinux, Artix, ArcoLinux, EasyOS, Void, Slint, Sparky, Blend, ParrotSec, Bodhi, Athena, Guix, GnomeOS, Spiral, Mageia, Manjaro, openSUSE, Kolibri, HoloIso, KDE Neon, MxLinux, TrueNAS.

- Adds in a new listing filter feature to sort distros by type eg. server, gaming etc

![quickget-filter-lists](https://github.com/user-attachments/assets/1c69af95-d545-46d3-94c0-8eb5fa12ec4c)

- Shares love to new users and focused single-distro users by auto-opening to "their" distro, when only one distro has been installed

- Also adds fixes for qqX right click and Text Editor issues in Gnome

Full details in [releases](https://github.com/TuxVinyards/qqX/releases) and [commits](https://github.com/TuxVinyards/qqX/commits/main/)

## Relationship with Quickemu

During 2024, lack of upstream maintenance and creative differences managed to form [several growing rifts](https://github.com/orgs/quickemu-project/discussions/925) within the Quickemu project and in June a growing count of developers decided to walk away.

- An increasing number of fixes for Quickemu are now having to be added downstream

- See [FreeBird](https://github.com/TuxVinyards/qqX/wiki/FreeBird) wiki page for details on the built-ins

There needed to be an improvement in relationships, so that more people could benefit from the work being done here.

- Reinstating the [qqX listing](https://github.com/TuxVinyards/qqX/wiki/FreeBird#creative-differences) on the Quickemu wiki pages would have been a good move.

![qqX-on-the-quickemu-wiki](https://github.com/user-attachments/assets/3c11249e-4898-4882-a82e-c460472e8099)

### Competition

During 2025, the upstream stance hardened further.

Any [attempts to provide simple help or to address issues within the upstream code base](https://github.com/quickemu-project/quickemu/issues/1660) continued to be misconstrued as competitive attacks. Instead of rifts healing, recent pushes for improvements in relationships have failed abysmally.

qqX was always intended as an extra optional interface for Quickemu. It was never intended to be a competitive project .....

### However, on the brighter side

More independence means that you get a faster moving program that is not being held back by upstream neglect.

And, please _be reassured_ that qqX _will continue to support virtual machines_ that have been created via either command line QuickEmu or QuickGUI or vice versa, despite being forced into becoming a competitor.
