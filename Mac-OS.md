## qqX 1.8.07

Adds new built-ins and consolidates the raft of tweaks and adjustments to handle all the new Quickemu code

MacOS is now much faster and much improved too. Both in qqX and in with Quickemu.

### Guest Installation 

Sonoma 14.4 used to install directly. The 14.5 release at the end of May is causing problems. You are recommended to install Ventura and then upgrade. 

Follow up with the qqX re-namer which will auto configure your settings.

Only Ventura and Sonoma are supported by Homebrew.

qqX built-ins will default to a Skylake Xeon Virtual CPU.  This is [the only CPU](https://en.wikipedia.org/wiki/IMac_Pro#Technical_specifications) that is officially supported by Apple across the available versions.

You should expect a few restarts and to re-initialize the Mac installer a couple of times but long hangs shouldn't now happen.

![sonoma-display](https://github.com/TuxVinyards/qqX/assets/3956806/e7b6c410-c0a7-4796-b116-0cb35ec4ce6e)

Improvements with Quickemu have been translated to qqX and the display is now much better.

Whether, when, how [MacOS 15](https://www.reddit.com/r/hackintosh/comments/1d8eu8w/preparing_for_macos_15_or_doomsday) will be installable remains to be seen. Due to be announced by Apple on June 10th. 

### MacOS Host

The 4.9.5 quickemu code has been developed with MacOS host in mind. Decisions were made to use Haswell or 'host' pass-through. At the time of writing, this is still work in progress which may change.

It might be possible to get qqX running on a MacOS host but at this stage the work involved appears to be prohibitive. 

### CPU

You can choose between the traditional QuickEmu additive runtime or the new qqX subtractive one, which on Intel tests can be up to 7 times faster ...

See <https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687>

At the Mac terminal type 'bash' to change from 'zsh'. This test may be used for speed comparison:

```
time for i in {1..10000} ; do  bc <<< "scale=10; $i*22/7" ; done
```

### Graphics memory

An allocation of 256MB is made in the latest Quickemu code but MacOS reports a very low usage as only basic methods are possible, currently.

### QuickEmu notes

See <https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines>


