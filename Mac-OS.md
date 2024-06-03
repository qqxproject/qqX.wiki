## qqX 1.8.07

Adds new built-ins and consolidates the raft of tweaks and adjustments to handle all the new Quickemu code

MacOS is now much faster and much improved too. Both in qqX and in with Quickemu.

### Guest Installation 

The 14.5 release of Sonoma is causing problems. You are recommended to install Ventura and then upgrade. 

Follow up with the qqX re-namer which will auto configure your settings.

qqX built-ins will default to a Skylake Xeon Virtual CPU.  This is the only CPU that is officially supported by Apple.  

You should expect a few restarts and to re-initialize the Mac installer a couple of times but long hangs shouldn't now happen.

![sonoma-display](https://github.com/TuxVinyards/qqX/assets/3956806/e7b6c410-c0a7-4796-b116-0cb35ec4ce6e)

Improvements with Quickemu have been translated to qqX and the display is now much better.

### MacOS Host

The 4.9.5 quickemu code has been developed with MacOS host in mind. Decisions were made to use Haswell or 'host' pass-through. At the time of writing, this is still work in progress which may change.

It might be possible to get qqX running on a MacOS host but at this stage the work involved appears to be prohibitive. 

### CPU

You can choose between the traditional QuickEmu additive runtime or the new qqX subtractive one, which on Intel tests can be up to 7 times faster ...

See <https://github.com/quickemu-project/quickemu/issues/1114#issuecomment-2129370687>

### QuickEmu notes

See <https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines>