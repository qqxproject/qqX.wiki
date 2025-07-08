# From 2024/04 thru 06, Quickemu underwent major changes

- The differences between Quickemu versions 4.9.2 thru 4.9.5 are sizeable and significant.

The release numbering may not indicate much but thousands of lines have [changed](https://github.com/quickemu-project/quickemu/releases) as well as general commands, the API and the overall capabilities. 628 commits in total ....
![qe-4 92 94-changes-628](https://github.com/TuxVinyards/qqX/assets/3956806/0c0edb2d-0b9b-45b9-8c25-0371e062b7a6)

TO KEEP qqX STABLE, built-in releases were introduced from qqX version 1.8 onwards.
All of these are essentially identical to the official code and checked as working.

- qqX built-in code may be viewed here as in the qqX quickemu fork, as [branches](https://github.com/TuxVinyards/quickemu/branches)

## Builtins

From release 1.9.02, now selectable for Hot-Swap from all main menus:

Named versions are generally as follows:

- FreeSpirit - As FreeBird, or as FreeBird but more spirited, with newer ideas and fixes if they are EXPECTED TO BE STABLE.
    Probably includes some official pre-release, or qqX and Community pre-release, or both.

- FreeBird   - Based on time tested FreeSpirit or on official code. Generally tested as STABLE.
    Contains the usual qqX additions and tweaks. May contain a few official pre-release improvements.

- HomeBird   - An older FreeBird release.  Just in case of the unforeseen ....

- Echo       - An older official quickemu release. Should generally work with qqX.  May be useful?

- System     - The latest official quickemu release, as it is on the system. Use with caution. New releases can often have problems.

- Custom/Dev - Your own customised or development version.  See the notes towards the end of the settings file.

The idea is to REMAIN CLOSELY CONNECTED TO THE QUICKEMU SOURCE but to protect qqX from any unexpected API or code changes. Also to have the possibility of allowing in selected pre-release community contributions as and when needed or wanted.

Further reading on the MacOS tweaks see this [quickemu code commit](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777) and [this issue comment](https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687)

### Example of a qqX fix

![nested-vms-ubuntu-running-garuda-running-manjaro](https://github.com/user-attachments/assets/ebc3eb3a-ee2a-489d-a1fe-f18a5d6c10d7)

nested-vms-ubuntu-running-garuda-running-manjaro

The Quickemu problem, where telescoped/nested VM grind to a halt, doesn't happen when using the qqX builtins ....

## Exclusive Quickget fixes

@ Jan 2025 A new branch, quickget-distro-fixes-2025 contained exclusive fixes for multiple distro downloads. This was later merged and further development work was moved to qqX's [quickemu fork](https://github.com/TuxVinyards/quickemu/branches) as better way of tracking upstream. See the latest FreeSpirit branch for details.

@ July 2025 a new QuickGet overlay scripting method was introduced and opened up whole new dimensions.  See the Quickget Mods script located in the FreeSpirit builtin folder for the latest changes and for easy community code contributions.

The use of [floatversion](https://github.com/TuxVinyards/floatversion) also allows qqX to make easy adjustments to Quickget that are not possible with standard Quickemu.

```bash
# the latest is:
floatversion -M "$(curl -sLf  "https://cdimage.debian.org/cdimage/archive/" | grep 'src=')"
12.6.0

# the latest three are:
floatversion -M 3 "$(curl -sLf  "https://cdimage.debian.org/cdimage/archive/" | grep 'src=')"
12.6.0  12.5.0  12.4.0

# the oldest is:
floatversion --rev -M "$(curl -sLf  "https://cdimage.debian.org/cdimage/archive/" | grep 'src=')"
3.0
```

Hash Checker: [https://github.com/TuxVinyards/qqX/commit/9f08af90f3bec3e929d4aae08f2191e5c0dd958b#comments](https://github.com/TuxVinyards/qqX/commit/9f08af90f3bec3e929d4aae08f2191e5c0dd958b#comments)

Endeavour: [https://github.com/TuxVinyards/qqX/commit/e63a356cdefcd6023106768044d3e65bb534edf4](https://github.com/TuxVinyards/qqX/commit/e63a356cdefcd6023106768044d3e65bb534edf4)

Mint: [https://github.com/TuxVinyards/qqX/commit/ed78262e304e50585bb5e56ef546c6c7f7f60de9](https://github.com/TuxVinyards/qqX/commit/ed78262e304e50585bb5e56ef546c6c7f7f60de9)

Spiral: [https://github.com/TuxVinyards/qqX/commit/d35f882af090006903c2c8ce575b8c155a2e3939](https://github.com/TuxVinyards/qqX/commit/d35f882af090006903c2c8ce575b8c155a2e3939)

Bodhi: [https://github.com/TuxVinyards/qqX/commit/c6b46589866ac322e1063b236e5220e61ec2ab2d](https://github.com/TuxVinyards/qqX/commit/c6b46589866ac322e1063b236e5220e61ec2ab2d)

Lite: [https://github.com/TuxVinyards/qqX/commit/aa7d0203873cfeba5c2dc3c997fcb1d38ed34e63](https://github.com/TuxVinyards/qqX/commit/aa7d0203873cfeba5c2dc3c997fcb1d38ed34e63)

More fixes, and fixes to the fixes, were added in April 2025:

![qqX-downstream-fixes-at-apr25](https://github.com/user-attachments/assets/6d90e1bf-72b1-4e0e-ad0f-2bafe8c9b796)

## Creative Differences

qqX offers Quickemu users another option and should be seen as a complementary addition.

Users should be offered a choice and be allowed to decide.

![qqX-on-the-quickemu-wiki](https://github.com/user-attachments/assets/3c11249e-4898-4882-a82e-c460472e8099)

There was a qqx listing on the Quickemu [wiki pages](https://github.com/quickemu-project/quickemu/wiki/07-Alternative-frontends/a6e620c9a886334f4cd970bc8f433f97ac6004f7)

This should probably be reinstated on the basis that people keep their distance and stay away from each others issue pages.

But more independence can also mean that you get a faster moving program that is not being held back, so maybe not ??

And, given that you managed to find your way here to these pages, and that qqX will _support virtual machines_ created using QuickEmu or QuickGUI, it may be that everything will work out fine in the end ....

## Other QuickEmu issues and fixes

feat: [add an option for a 2nd disk](https://github.com/quickemu-project/quickemu/issues/726)

- fix: [https://github.com/TuxVinyards/qqX/commit/ccd727fde952e63c16c1f89f3716c9430d10d6bc#comments](https://github.com/TuxVinyards/qqX/commit/ccd727fde952e63c16c1f89f3716c9430d10d6bc#comments)

bug: [Floating point exception because of display settings](https://github.com/quickemu-project/quickemu/issues/1465)

- fix: [https://github.com/TuxVinyards/qqX/commit/e2e1d9655dcf285db75b48ad9a3577f652e472d6#comments](https://github.com/TuxVinyards/qqX/commit/e2e1d9655dcf285db75b48ad9a3577f652e472d6#comments)

triage: [distorted UI rendering on hyprland when fullscreened](https://github.com/quickemu-project/quickgui/issues/109)

bug: [moving focus away from quickgui on hyprland cause the app to stop functioning](https://github.com/quickemu-project/quickgui/issues/118)

- fix: [https://github.com/TuxVinyards/qqX/commit/d73e9633b30b2b43151e4aab186b797a27d3411d#comments](https://github.com/TuxVinyards/qqX/commit/d73e9633b30b2b43151e4aab186b797a27d3411d#comments)

bug: [Unable to change directory where machines are stored](https://github.com/quickemu-project/quickgui/issues/218)

- fix: [https://github.com/TuxVinyards/qqX/commit/86532e335f37cd2bb146c2a2bdff74a36c03b26c#comments](https://github.com/TuxVinyards/qqX/commit/86532e335f37cd2bb146c2a2bdff74a36c03b26c#comments)

issue: [windows 11 vm will not run](https://github.com/quickemu-project/quickgui/issues/225)

- fix: [https://github.com/TuxVinyards/qqX/commit/0c91f70d0e676960bf86be4d1a1efe1a116d44ba#comments](https://github.com/TuxVinyards/qqX/commit/0c91f70d0e676960bf86be4d1a1efe1a116d44ba#comments)

![freespirit-may14](https://github.com/user-attachments/assets/596be484-a744-40b7-8374-b86ff29b6824)

## More

See the [latest FreeSpirit branch](https://github.com/TuxVinyards/quickemu/branches) and the [qqX dev-next branch commits](https://github.com/TuxVinyards/qqX/commits/dev-next/) for full details.
