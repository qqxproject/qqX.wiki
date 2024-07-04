## From 2024/04 thru 06, Quickemu has been undergoing major changes. 

- The differences between Quickemu versions 4.9.2 thru 4.9.5 are sizeable and significant. 

The release numbering may not indicate much but thousands of lines have [changed](https://github.com/quickemu-project/quickemu/releases) as well as general commands, the API and the overall capabilities. 628 commits in total ....
![qe-4 92 94-changes-628](https://github.com/TuxVinyards/qqX/assets/3956806/0c0edb2d-0b9b-45b9-8c25-0371e062b7a6)

TO KEEP qqX STABLE, built-in releases were introduced from qqX version 1.8 onwards.
All of these are essentially identical to the official code and checked as working.

- qqX built-in code may be viewed here as [quickemu branches](https://github.com/TuxVinyards/quickemu/branches)

## OPTIONS

- System     - The latest official quickemu release, as it is on the system.

Use with caution, new releases may have problems so 'System' must be manually set and 'FreeBird' is default.

### Builtins: 

- Echo       - A recent official quickemu release, known to be generally STABLE and known to work with qqX.

- HomeBird   - A recent FreeBird release, known to be generally STABLE and known to work with qqX.

- FreeBird   - Based on HomeBird or Current official code. May be release or pre-release but known to be both stable & qqX stable. Probably with a sprinkling of cherry-picked official improvements along with a few qqX additions and tweaks ... 

- FreeSpirit - An alternative A/B FreeBird variant, or as FreeBird but more spirited. Possibly based on official pre-release. May contain newer ideas and fixes if they are expected to be stable.

- Custom/Dev - Your own customised or development version.  See the notes towards the end of the settings file.

The idea is to REMAIN CLOSELY CONNECTED TO THE QUICKEMU SOURCE but to protect qqX from any unexpected API or code changes. Also to have the possibility of allowing in selected pre-release community contributions as and when needed or wanted. 

### 1.9.01 built-ins

HomeBird: based on Quickemu and Quickget code from May 2nd.

FreeBird: based on Quickemu from May 2nd but with end of May MacOS tweaks and Quickget from pre-release 4.9.5 main branch

FreeSpirit: has the newer 4.9.5 code for Quickemu as well as the FreeBird changes. Quickget is 4.9.6 as at July 4.

For the MacOS tweaks see [here](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777) and [here](https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687)
