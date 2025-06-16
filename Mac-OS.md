# Guest Installation

During 2024, using qqX's iMacPro 2017 (Skylake Xeon) virtual CPU formula, **the latest Sonoma 14.5 [release](https://developer.apple.com/documentation/macos-release-notes) ran and still continues to run without problems.**

At the beginning of 2025, new Quickget updates allowed direct installation of 15.3 Sequoia. However, since then and since the release of 15.4 there have been issues which now, @ 06/2025, make this a non-recommended installation. See [https://github.com/TuxVinyards/qqX/issues/9](https://github.com/TuxVinyards/qqX/issues/9)

Installation routines are not completely perfect and tests show a repeat download/setup to be needed on occasion to get the Sonoma boot to work, but it does function ...

See the [_full_ walk-thru](#installation-walk-through)

Ventura, Sonoma and Sequoia are all supported by [Homebrew](https://brew.sh) for added extras such as the latest version of Bash and Qemu.

You should expect a few restarts and to re-initialize the Mac installer a couple of times but long hangs shouldn't now happen.

Backup copy the _whole_ OS folder before starting as recovery images and other components will get changed during the process.

When installed, qqX will security update your Tiano/OVMF files on a regular basis.

[Trouble Shooting](#trouble-shooting) notes are at the end of the page.

![sonoma-display2](https://github.com/TuxVinyards/qqX/assets/3956806/6a8656e8-0a70-4fc1-9444-41fcf7eca2c7)

## MacOS Host

The 4.9.5 quickemu code has been developed with MacOS host in mind. Decisions were made to use Haswell or 'host' pass-through. At the time of writing, this is still work in progress which may change.

Running qqX on a MacOS host may be possible in the future. There are on-going developments with Quickemu running on Arm hosts.

## CPU

qqX's built-in [code](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777) will default to the iMac Pro 2017 Skylake Xeon Virtual CPU.  This is [the only baseline CPU](https://en.wikipedia.org/wiki/IMac_Pro#Technical_specifications) that exists in the Qemu virtual CPU options that is officially supported by Apple across the available versions.

The official QuickEmu runtime remains [selectable](https://github.com/TuxVinyards/qqX/wiki/FreeBird#options) for testing but the newer qqX one is recommended, particularly on Intel where it can be up to 7 times faster ...

See [https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687](https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687) and [code](https://github.com/TuxVinyards/quickemu/commit/174232ceb244dd883b27b811a4893bd1fe4cb777)

Tests are currently showing the Skylake version to be more consistent. VM's should be run using `cpu_cores=8 =16 or =32` in the .conf file, where cpu_cores is a value based on the number of CPU threads available, eg 4 physical cores x 2 threads per core = 8.  The more oddball Xeon values, such as 28, will not boot.

Theoretically, Cascade Lake [Mac Pro 2019](https://en.wikipedia.org/wiki/Mac_Pro#Specifications_3) can also be used and development work has [now](https://github.com/quickemu-project/quickemu/issues/1273#issuecomment-2182857762) taken place. There is very little difference between the two, despite the newer date. Advanced users may like to custom tweak qqX's builtins to use Cascade, if interested. See the notes towards the end of the settings file.

### Checking the capabilities

On the Mac VM, open a terminal, type `bash` and `enter` to switch to bash, type directly or open this wiki in Safari and use copy/paste:

Speed comparison:

```bash
time for i in {1..10000} ; do  bc <<< "scale=10; $i*22/7" ; done
```

Host CPU:

```bash
lscpu | grep -i flags | cut -d ':' -f 2- | tr ' ' '\n' | sort | cat -s | column
```

Guest (VM) CPU:

```bash
sysctl -a | grep machdep.cpu | grep features | tr ' ' '\n' | grep -v features | sort | column
```

## Graphics

Improvements with Quickemu have been translated to qqX and the display is now much better.

Settings > displays > advanced > show resolutions list > show all

Mac seems to be able to use 1280 and then take control of the outcome itself, once set up. Avoid selecting 'high res' or only part screens will display. Sequoia sizes need to be specified in the conf file:

The June 17 2024 adjustments allow for sizes to be added to the .conf file. A line `MacScreenRes="XxY"` may be used. Standard Stock sizes: 2560x1440  1920x1080  1280x720; Default is 1280x720.

The MacOS reportage of very little memory usage may be ignored. An allocation of 256MB is made in the latest Quickemu code.

Dynamic wallpapers may not be available.

![seq-screen-res](https://github.com/TuxVinyards/qqX/assets/3956806/a155cb95-6196-49bf-b8c9-602e68a4a623)

### GPU passthrough

If you have a separate graphics card, passthrough is technically possible and theoretically should improve performance. The methods are fairly standard but commands vary greatly from machine to machine. Advanced users only. [Recommended guide.](https://wiki.gentoo.org/wiki/QEMU/Options) Custom qqX [boot sequences](https://github.com/TuxVinyards/qqX/wiki/Custom-Qemu-boot-parameters) are probably required too.

### QuickEmu notes

See [https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines](https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines) in particular the notes on enabling `trim` in order to keep down the hard drive size.

### RAM

Ideally MacOS should have 8G plus and Quickemu will complain if it is not there.  However, it will run on less and specifying this in the .conf file will sort this out. Run the qqX 'tune-up wizard' or use the qqX .conf editor ...

## Hackintosh

Differently to Microsoft who even supply setups for developers to test and run as VM's, Apple don't make it easy for anyone setting up a 'Hackintosh' whether virtual or otherwise.

The whole running of MacOS is a bit of a legal grey area.  There's plenty of discussion on the web on the topic. The EULA says you shouldn't install MacOS on non-Apple hardware. But the EULA is not a legal document ...

Apple can see that you are running a virtual machine. But instead of being up-front about things, they seem to quietly leave obstacles that only developers can manage to circumvent as an attempt to promote general public hardware sales ....

## Installation walk-through

### The following screenshots are from the early May Sonoma 14.5 release, the one without the problems

The procedure is much the same for Ventura.

### Stage 1

![stage1](https://github.com/TuxVinyards/qqX/assets/3956806/34c20f99-f20e-462c-8699-131abd58fd0b)

![stage1b](https://github.com/TuxVinyards/qqX/assets/3956806/96179815-f333-4103-9060-e2951e8cccfd)

![stage1c](https://github.com/TuxVinyards/qqX/assets/3956806/a131706b-b608-4649-bc26-a3b65fdb9aa2)

![stage1d](https://github.com/TuxVinyards/qqX/assets/3956806/5d4162cc-1153-4c22-bb6a-192daa82a67e)

![stage1e](https://github.com/TuxVinyards/qqX/assets/3956806/79c7b8f9-b950-4b04-92a7-6d460a2a7c83)

![stage1f](https://github.com/TuxVinyards/qqX/assets/3956806/322fbaf0-80ce-45d1-a4b3-5cc28f4cb240)

![stage1g](https://github.com/TuxVinyards/qqX/assets/3956806/dc2e5aa1-55a0-4e3f-91bf-c11685e11cce)

![stage1h](https://github.com/TuxVinyards/qqX/assets/3956806/2c4ebc0d-edc7-40e7-8743-0eea2ee617b1)

The initial 2hr32m time will quickly drop after only a couple of minutes to 33m and then after a couple of minutes more down to 12.

![stage1i](https://github.com/TuxVinyards/qqX/assets/3956806/cf84ca8b-5e16-481d-80dd-8fbc2dc8ba87)

Times are from a typical mid-range 6 core series 11 Intel processor.

![stage1j](https://github.com/TuxVinyards/qqX/assets/3956806/0454c9ec-9446-4832-98b1-fcf03adcd892)

### Stage 2

![stage2](https://github.com/TuxVinyards/qqX/assets/3956806/59aa2d0b-21c8-4f5f-a53b-399325684491)

Reboots will present this screen a couple of times.  Select the installer again.

As previously, the '29mins' screen will reduce more quickly than reported.

![stage2b](https://github.com/TuxVinyards/qqX/assets/3956806/06adb7c3-2af4-47c2-8ada-0edee862c578)

On the next occasion you should see the option for the new drive.

### Stage 3

![stage3](https://github.com/TuxVinyards/qqX/assets/3956806/2493e5f2-0c6b-4b1a-a038-a130ee76629d)

Installation is nearing the end when the 'ramrod' screen appears.

![stage3-ramrod](https://github.com/TuxVinyards/qqX/assets/3956806/09e8952e-65f5-4a0e-a5f2-a2cdea5eea7d)

### Stages 4 to 7

![stage4-main](https://github.com/TuxVinyards/qqX/assets/3956806/e844290a-cf15-4dde-a5d4-6284d0782ff5)

![stage5](https://github.com/TuxVinyards/qqX/assets/3956806/e5c6bb2a-89ad-4d46-a681-18c4e749940c)

![stage5-setup-later](https://github.com/TuxVinyards/qqX/assets/3956806/4e8262f0-51aa-42f5-84a0-fa1b319548c9)

![stage6-setup-display-advanced](https://github.com/TuxVinyards/qqX/assets/3956806/c3f51734-40e0-4c74-8801-e06cf82bacb2)

![stage7-imac-pro](https://github.com/TuxVinyards/qqX/assets/3956806/afb8814b-5e84-4a5e-a685-83f0f68cbf00)

## MacOS 15 Sequoia

The following upgrade has currently been tested on Sonoma:

Boot the MacOS VM.  Open Safari, navigate to here in order to copy the link, then download the file; approximately 15 GiB.

```html
https://swcdn.apple.com/content/downloads/50/33/052-49060-A_SUZPTRSXUG/rshd6um52uzcxnr1u85utqhl124vmsph1c/InstallAssistant.pkg
```

Using Finder, go to Downloads click on the file. In the dialog choose location as Downloads, then run the application.

![sequ-upd-2](https://github.com/TuxVinyards/qqX/assets/3956806/167715b2-4e04-4f6d-b5a6-0064173b87fe)

It may be advisable to set your display to a default setting before starting. Or you may find that adjusting the .conf file, as described in [Graphics](#graphics) above may work.

![seq-upd-display](https://github.com/TuxVinyards/qqX/assets/3956806/dd54f291-c20b-4ebe-a6d6-23ed3fb4e224)

The usual repeated restarts, as for the Sonoma walk-thru, should be expected.

![seq-beta-okay](https://github.com/TuxVinyards/qqX/assets/3956806/3afb8f27-d4cd-48d2-83aa-05e1d4db87e3)

## Trouble Shooting

If you are only presented with DVD player type icons, this means that installer is not loading.  This can be due to the Qemu CPU configuration.  Different variations are included via the different qqX builtins. You can also export a builtin for use as 'Custom' and individually edit CPU setup as well. See the notes at the end of the qqX settings file.

Multiple configuration tests have failed to boot the end of May Sonoma download installer ...  As initially recommended, install Ventura and then upgrade. Follow up with the qqX re-namer which will auto configure your settings.

![mac-dvd-icon](https://github.com/TuxVinyards/qqX/assets/3956806/41f50f26-0054-4fa6-ab4f-e1dc2bd19392)

### Terminal settings

![sonoma-term-settings-at-top](https://github.com/TuxVinyards/qqX/assets/3956806/efad0545-ae67-4920-b2ca-16a96f471c58)

Controls for terminal fonts and appearance are on the top bar when the terminal is active.

### Further reading

Also see [https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines](https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines) in particular the notes on enabling `trim` in order to keep down the hard drive size.

### Apple Login and App Store

Like many other aspects of the MacOS ecosystem, things are not always straight forward. [Apple ID issues](https://github.com/quickemu-project/quickemu/issues/1547) have been noted after the introduction of Sequoia.

The QuickEmu based utility [qe_mac_apid](https://github.com/quickemu-project/qe_mac_apid) may help.

Also see the [hackintosh notes here](https://dortania.github.io/OpenCore-Post-Install/universal/update.html#updating-opencore) from where the foundation work of qe_mac_apid is derived.
