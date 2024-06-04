## From 2024/04 thru 06, Quickemu has been undergoing major changes. 

- Although the release numbering may not indicate much change, the differences between Quickemu versions 4.9.2, 4.9.3, 4.9.4 and 4.9.5 are sizeable and significant. These include changes to the general commands, the API and the overall capabilities.

TO KEEP qqX STABLE, built-in releases were introduced from qqX version 1.8 onwards.
All of these are essentially identical to the official code and checked as working.

- qqX built-in code may be viewed here as [quickemu branches](https://github.com/TuxVinyards/quickemu/branches)

### 1.8.07 built-ins

HomeBird: based on Quickemu and Quickget code from May 2nd.

FreeBird: based on Quickemu from May 2nd but with end of May MacOS tweaks and Quickget from pre-release 4.9.5 main branch

FreeSpirit: has the newer 4.9.5 code for Quickemu as well as the FreeBird changes.

For the MacOS tweaks see [here](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777) and [here](https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687)

### Named versions are generally as follows: 

System     - The latest official quickemu release, as it is on the system. Use with caution, new releases may have problems.

Echo       - A recent official quickemu release, known to be generally STABLE and known to work with qqX.

HomeBird   - A recent FreeBird release, known to be generally STABLE and known to work with qqX.

FreeBird   - Based on HomeBird or Current official code. May be release or pre-release but known to be both stable & qqX stable. Probably with a sprinkling of cherry-picked official improvements along with a few qqX additions and tweaks ... 

FreeSpirit - An alternative A/B FreeBird variant, or as FreeBird but more spirited. Possibly based on official pre-release. May contain newer ideas and fixes if they are expected to be stable.

Custom/Dev - Your own customised or development version.  See the notes towards the end of the settings file.

'FreeBird' is default ...  'System' must be manually set.


The idea is to REMAIN CLOSELY CONNECTED TO THE QUICKEMU SOURCE but to protect qqX from any unexpected API or code changes, and to have the possibility, if needed or wished, of allowing in selected pre-release community contributions.

